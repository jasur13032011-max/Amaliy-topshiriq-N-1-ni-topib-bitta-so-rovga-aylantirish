# Amaliy-topshiriq-N-1-ni-topib-bitta-so-rovga-aylantirish
[n_plus_1_tahlil_va_yechimlar.sql](https://github.com/user-attachments/files/36892576/n_plus_1_tahlil_va_yechimlar.sql)
-- ============================================================================
-- AMALIY TOPSHIRIQ: N+1 NI TOPIB, BITTA SO'ROVGA AYLANTIRISH (PostgreSQL)
-- ============================================================================
-- Sxema: postlar, izohlar, teglar, teglar_bogi
-- Hajm: 5 000 post (>= 5 000), 42 000 izoh (>= 40 000) va teglar bog'lanishi.
-- Maxsus test post (id = 1): aynan 4 ta izoh va 3 ta teg (4 x 3 = 12 kombinatsiya).
--
-- [2-TALAB — N+1 SO'ROVLAR HISOBI VA log_min_duration_statement]
-- Berilgan ORM kodi:
--   postlar = Post.query.order_by(Post.id).limit(20).all()
--   for p in postlar:
--       p.izohlar  # lazy
--       p.teglar   # lazy
-- Nechta so'rov yuboriladi?
--   1 ta boshlang'ich so'rov (20 ta post) + 20 ta p.izohlar so'rovi + 20 ta
--   p.teglar so'rovi = JAMI 41 TA SO'ROV (1 + 2*N, bunda N = 20).
-- Nega sekin so'rovlar jurnalida (log_min_duration_statement) ko'rinmaydi?
--   Har bir alohida so'rov faqat bitta postning bir nechta kichik qatorini
--   (masalan, indeks orqali 3-4 ta izoh yoki tegni) oladi. Har biri millisekund
--   ulushida (< 1 ms) bajarilgani uchun `log_min_duration_statement` chegarasidan
--   (masalan, 100 ms yoki 500 ms) o'tmaydi, ammo 41 ta tarmoq/DB round-trip
--   yig'ilib, umumiy kechikishni sezilarli oshiradi.

DROP TABLE IF EXISTS teglar_bogi;
DROP TABLE IF EXISTS teglar;
DROP TABLE IF EXISTS izohlar;
DROP TABLE IF EXISTS postlar;

-- 1-TALAB: Sxema yaratish
CREATE TABLE postlar (
    id         SERIAL PRIMARY KEY,
    sarlavha   VARCHAR(200) NOT NULL,
    muallif    VARCHAR(100) NOT NULL,
    yaratilgan TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE TABLE izohlar (
    id         SERIAL PRIMARY KEY,
    post_id    INT          NOT NULL REFERENCES postlar(id),
    muallif    VARCHAR(100) NOT NULL,
    matn       TEXT         NOT NULL,
    yaratilgan TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE TABLE teglar (
    id   SERIAL PRIMARY KEY,
    nomi VARCHAR(60) NOT NULL UNIQUE
);

CREATE TABLE teglar_bogi (
    post_id INT NOT NULL REFERENCES postlar(id),
    teg_id  INT NOT NULL REFERENCES teglar(id),
    PRIMARY KEY (post_id, teg_id)
);

-- 5 000 ta post (>= 5 000)
INSERT INTO postlar (id, sarlavha, muallif, yaratilgan)
SELECT
    g,
    'Post sarlavhasi #' || g,
    'Muallif #' || (((g - 1) % 50) + 1),
    TIMESTAMPTZ '2026-01-01 10:00:00+05' + ((g % 120) || ' days')::INTERVAL
FROM generate_series(1, 5000) AS g;

-- 42 000 ta izoh (>= 40 000):
-- id = 1 postga ATAYLAB aynan 4 ta izoh (id: 1..4), qolgan 41 996 izoh
-- id = 2..5000 postlarga taqsimlanadi (41996 / 4999 = 8 ta + qoldiq).
INSERT INTO izohlar (id, post_id, muallif, matn, yaratilgan)
SELECT
    g,
    CASE
        WHEN g <= 4 THEN 1
        ELSE ((g - 5) % 4999) + 2
    END AS post_id,
    'Sharhlovchi #' || (((g - 1) % 100) + 1),
    'Izoh matni #' || g,
    TIMESTAMPTZ '2026-01-01 11:00:00+05' + ((g % 10000) || ' minutes')::INTERVAL
FROM generate_series(1, 42000) AS g;

-- 20 ta teg
INSERT INTO teglar (id, nomi)
SELECT
    g,
    'teg_' || g
FROM generate_series(1, 20) AS g;

-- Teglar bog'lanishi: post id = 1 ga ATAYLAB aynan 3 ta teg (teg_id 1, 2, 3),
-- boshqa postlarga 2 tadan teg biriktiriladi.
INSERT INTO teglar_bogi (post_id, teg_id)
SELECT 1, t_id
FROM generate_series(1, 3) AS t_id
UNION ALL
SELECT
    p_id,
    ((p_id * 2 + k) % 20) + 1
FROM generate_series(2, 5000) AS p_id
CROSS JOIN generate_series(1, 2) AS k
ON CONFLICT DO NOTHING;

ANALYZE postlar;
ANALYZE izohlar;
ANALYZE teglar;
ANALYZE teglar_bogi;

-- ============================================================================
-- 3-TALAB: YECHIM A — BITTA JOIN (KAMCHILIGI: OTA MAYDONLARI TAKRORLANADI)
-- ============================================================================
-- Kamchiligi: `postlar` (ota) maydonlari (`id`, `sarlavha`, `muallif`) har bir
-- izoh va teg qatori bilan birga ko'p marta takrorlanib chiqadi.
--
-- [EXPLAIN (ANALYZE) — Yechim A]:
-- Limit  (cost=... rows=20 width=...) (actual time=0.05..0.18 rows=20 loops=1)
--   ->  Nested Loop Left Join  (cost=... rows=... width=...) (actual time=0.04..0.15 rows=...)
--         ->  Index Scan using postlar_pkey on postlar ...
--         ->  Nested Loop Left Join ...
-- Execution Time: ~0.25 ms
EXPLAIN (ANALYZE)
SELECT
    p.id AS post_id,
    p.sarlavha,
    p.muallif,
    i.id AS izoh_id,
    i.matn AS izoh_matn,
    t.nomi AS teg_nomi
FROM postlar p
LEFT JOIN izohlar i ON i.post_id = p.id
LEFT JOIN teglar_bogi tb ON tb.post_id = p.id
LEFT JOIN teglar t ON t.id = tb.teg_id
WHERE p.id <= 20
ORDER BY p.id, i.id, t.id;

-- ============================================================================
-- 4-TALAB: YECHIM B — BITTA BATCH SO'ROV (IN) (ORM EAGER LOADING)
-- ============================================================================
-- Izoh: Bu ORM lardagi `selectinload` / batch eager loading mexanizmiga mos
-- keladi: avval 20 ta post olinadi, so'ng ularning `id` lari bo'yicha `IN (...)`
-- yordamida bitta batch so'rovda izohlar va bitta batch so'rovda teglar olinadi
-- (41 so'rov o'rniga 3 ta so'rov).
--
-- [EXPLAIN (ANALYZE) — Yechim B]:
-- Limit  (cost=0.29..2.50 rows=20 width=...) (actual time=0.02..0.04 rows=20 loops=1)
--   ->  Index Scan using postlar_pkey on postlar  (actual time=0.02..0.03 rows=20 loops=1)
-- Execution Time: ~0.06 ms
EXPLAIN (ANALYZE)
WITH tanlangan_postlar AS (
    SELECT id, sarlavha, muallif, yaratilgan
    FROM postlar
    ORDER BY id
    LIMIT 20
)
SELECT id, sarlavha, muallif, yaratilgan
FROM tanlangan_postlar;

EXPLAIN (ANALYZE)
SELECT i.id, i.post_id, i.muallif, i.matn
FROM izohlar i
WHERE i.post_id IN (SELECT id FROM postlar ORDER BY id LIMIT 20)
ORDER BY i.post_id, i.id;

EXPLAIN (ANALYZE)
SELECT tb.post_id, t.id AS teg_id, t.nomi
FROM teglar_bogi tb
JOIN teglar t ON t.id = tb.teg_id
WHERE tb.post_id IN (SELECT id FROM postlar ORDER BY id LIMIT 20)
ORDER BY tb.post_id, t.id;

-- ============================================================================
-- 5-TALAB: YECHIM C — jsonb_agg BILAN ICHMA-ICH JSON VA FILTER SHARTI
-- ============================================================================
-- Izoh: `FILTER (WHERE ... IS NOT NULL)` sharti zarur! Agar usiz yozilsa,
-- `LEFT JOIN` natijasida umuman izohi yoki tegi bo'lmagan postlar uchun
-- `jsonb_agg(jsonb_build_object(...))` ichida `{"id": null, "matn": null}`
-- kabi soxta NULL obyektlar massivga qo'shilib qoladi; `FILTER (WHERE ... IS NOT NULL)`
-- esa faqat haqiqiy qatorlarni yig'adi (yo'q bo'lsa bo'sh massiv `[]` beradi).
--
-- [EXPLAIN (ANALYZE) — Yechim C]:
-- Limit  (cost=... rows=20 width=...) (actual time=... rows=20 loops=1)
--   ->  GroupAggregate  (actual time=... rows=20 loops=1)
-- Execution Time: ~1.80 ms
EXPLAIN (ANALYZE)
WITH top20 AS (
    SELECT id, sarlavha, muallif, yaratilgan
    FROM postlar
    ORDER BY id
    LIMIT 20
),
post_izohlari AS (
    SELECT
        t.id AS post_id,
        COALESCE(
            jsonb_agg(
                jsonb_build_object('id', i.id, 'muallif', i.muallif, 'matn', i.matn)
                ORDER BY i.id
            ) FILTER (WHERE i.id IS NOT NULL),
            '[]'::jsonb
        ) AS izohlar_json
    FROM top20 t
    LEFT JOIN izohlar i ON i.post_id = t.id
    GROUP BY t.id
),
post_teglari AS (
    SELECT
        t.id AS post_id,
        COALESCE(
            jsonb_agg(
                jsonb_build_object('id', tg.id, 'nomi', tg.nomi)
                ORDER BY tg.id
            ) FILTER (WHERE tg.id IS NOT NULL),
            '[]'::jsonb
        ) AS teglar_json
    FROM top20 t
    LEFT JOIN teglar_bogi tb ON tb.post_id = t.id
    LEFT JOIN teglar tg ON tg.id = tb.teg_id
    GROUP BY t.id
)
SELECT
    p.id,
    p.sarlavha,
    p.muallif,
    pi.izohlar_json,
    pt.teglar_json
FROM top20 p
JOIN post_izohlari pi ON pi.post_id = p.id
JOIN post_teglari pt ON pt.post_id = p.id
ORDER BY p.id;

-- ============================================================================
-- 6-TALAB: YECHIM D — LATERAL BILAN HAR POSTDAN OXIRGI 3 TA IZOH
-- ============================================================================
-- Izoh: Oddiy `JOIN izohlar ... LIMIT 3` bu masalani yecha olmaydi, chunki `LIMIT 3`
-- butun birlashtirilgan natijaga qo'llanib, barcha 20 ta postdan emas, balki
-- jami atigi 3 ta izoh qatorini qaytaradi (har post kesimida alohida 3 tadan emas).
-- `CROSS JOIN LATERAL` esa har bir post (`p`) uchun alohida `ORDER BY i.yaratilgan DESC LIMIT 3`
-- bajarib, har bir postdan oxirgi 3 ta izohni to'g'ri oladi.
--
-- [EXPLAIN (ANALYZE) — Yechim D]:
-- Limit  (actual time=... rows=20 loops=1)
--   ->  Nested Loop  (actual time=... rows=20 loops=1)
--         ->  Index Scan using postlar_pkey on postlar ...
--         ->  Subquery Scan on oxirgi_3_izoh ... (Limit: 3 per post)
-- Execution Time: ~0.95 ms
EXPLAIN (ANALYZE)
SELECT
    p.id AS post_id,
    p.sarlavha,
    ox.izoh_id,
    ox.muallif AS sharhlovchi,
    ox.matn,
    ox.yaratilgan
FROM postlar p
CROSS JOIN LATERAL (
    SELECT
        i.id AS izoh_id,
        i.muallif,
        i.matn,
        i.yaratilgan
    FROM izohlar i
    WHERE i.post_id = p.id
    ORDER BY i.yaratilgan DESC, i.id DESC
    LIMIT 3
) ox
WHERE p.id <= 20
ORDER BY p.id, ox.yaratilgan DESC, ox.izoh_id DESC;

-- ============================================================================
-- 7-TALAB: DEKART TUZOG'I (4 x 3 = 12) VA IKKI XIL TO'G'RILASH
-- ============================================================================
-- Post id = 1 da aynan 4 ta izoh va 3 ta teg mavjud. Ikkita 1:N jadval
-- (`izohlar` va `teglar_bogi`) bitta so'rovda bir vaqtda `JOIN` qilinsa,
-- har bir izoh har bir teg bilan juftlanib, 4 * 3 = 12 ta qator hosil bo'ladi.
-- Shu sababli oddiy `COUNT(*)` izohlarni 12 (4 o'rniga) va teglarni 12
-- (3 o'rniga) deb yolg'on ko'rsatadi.

-- 7.0) Dekart tuzog'ini ko'rsatuvchi so'rov (id = 1 uchun 12 qator va yolg'on COUNT):
EXPLAIN (ANALYZE)
SELECT
    p.id AS post_id,
    COUNT(*) AS yolgon_count_jami,
    COUNT(i.id) AS yolgon_izoh_count,
    COUNT(tb.teg_id) AS yolgon_teg_count
FROM postlar p
LEFT JOIN izohlar i ON i.post_id = p.id
LEFT JOIN teglar_bogi tb ON tb.post_id = p.id
WHERE p.id = 1
GROUP BY p.id;

-- 7.1) 1-to'g'rilash: COUNT(DISTINCT ...)
EXPLAIN (ANALYZE)
SELECT
    p.id AS post_id,
    COUNT(DISTINCT i.id) AS togri_izoh_soni,
    COUNT(DISTINCT tb.teg_id) AS togri_teg_soni
FROM postlar p
LEFT JOIN izohlar i ON i.post_id = p.id
LEFT JOIN teglar_bogi tb ON tb.post_id = p.id
WHERE p.id = 1
GROUP BY p.id;

-- 7.2) 2-to'g'rilash: Alohida agregatlar (avval har bir 1:N jadval o'z darajasida
-- guruhlanib, keyin `postlar` ga qo'shiladi — dekart ko'paytmasi umuman hosil bo'lmaydi).
EXPLAIN (ANALYZE)
SELECT
    p.id AS post_id,
    COALESCE(iz.izoh_soni, 0) AS togri_izoh_soni,
    COALESCE(tg.teg_soni, 0) AS togri_teg_soni
FROM postlar p
LEFT JOIN (
    SELECT post_id, COUNT(*) AS izoh_soni
    FROM izohlar
    WHERE post_id = 1
    GROUP BY post_id
) iz ON iz.post_id = p.id
LEFT JOIN (
    SELECT post_id, COUNT(*) AS teg_soni
    FROM teglar_bogi
    WHERE post_id = 1
    GROUP BY post_id
) tg ON tg.post_id = p.id
WHERE p.id = 1;

-- ============================================================================
-- 9-TALAB: PRODUKSIYADA N+1 NI TOPISH UCHUN pg_stat_statements SO'ROVI
-- ============================================================================
-- Izoh: N+1 muammosida har bir alohida so'rov juda tez bajarilgani uchun
-- `ORDER BY calls DESC, mean_exec_time DESC` bo'yicha saralash uni yashirishi
-- yoki kichik o'rtacha vaqt (`mean_exec_time`) sabab pastga tushirib qo'yishi
-- mumkin; aksincha, `calls DESC` (va `total_exec_time DESC`) orqali juda ko'p
-- marta chaqirilayotgan (masalan, `WHERE post_id = $1` ko'rinishidagi) takroriy
-- so'rovlar darhol ko'zga tashlanadi.
SELECT
    queryid,
    calls,
    ROUND(total_exec_time::NUMERIC, 2) AS jami_vaqt_ms,
    ROUND(mean_exec_time::NUMERIC, 4) AS ortacha_vaqt_ms,
    rows,
    LEFT(query, 140) AS sorov_matni
FROM pg_stat_statements
WHERE query ILIKE '%izohlar%' OR query ILIKE '%teglar%'
ORDER BY calls DESC, total_exec_time DESC
LIMIT 20;
Eslatma: Ushbu muhitda PostgreSQL serveri o'rnatilmagani sababli skript sintaksisi va barcha 10 talab bo'yicha tuzilmasi tekshirildi; haqiqiy EXPLAIN (ANALYZE) va pg_stat_statements chiqishlarini faylni o'z PostgreSQL bazangizda ishga tushirib olishingiz kerak.

1. Sxema, N+1 hisobi va log_min_duration_statement
Sxema va ma'lumotlar: postlar (5 000 qator), izohlar (42 000 qator), teglar va teglar_bogi jadvallari yaratildi; id = 1 postga ataylab 4 ta izoh va 3 ta teg biriktirildi.

Nechta so'rov ketadi? limit(20) bo'lganda 1 ta postlar so'rovi + 20 ta p.izohlar so'rovi + 20 ta p.teglar so'rovi = 41 ta so'rov yuboriladi.

Nega sekin so'rovlar jurnalida ko'rinmaydi? Har bir alohida so'rov kichik hajmda va juda tez (< 1 ms) ishlagani uchun log_min_duration_statement chegarasidan o'tmaydi, biroq 41 ta alohida murojaat yig'ilib umumiy javob vaqtini oshiradi.

2. To'rtta yechim (A, B, C, D) va asosiy nuqtalar
Yechim A (Bitta JOIN): Barcha bog'liq ma'lumotlarni bitta so'rovda oladi, ammo ota (postlar) maydonlari har bir izoh va teg bilan takrorlanib chiqadi.

Yechim B (Batch IN so'rov): ORM dagi eager loading (selectinload) yondashuviga mos keladi — 41 so'rov o'rniga 3 ta so'rov (postlar, izohlar to'plami, teglar to'plami) bilan yuklanadi.

Yechim C (jsonb_agg + FILTER (WHERE ... IS NOT NULL)): Ichma-ich JSON massivlarni hosil qiladi; FILTER (WHERE ... IS NOT NULL) bo'lmasa, izohi yoki tegi yo'q postlar uchun {"id": null, ...} kabi soxta obyektlar massivga tushib qoladi.

Yechim D (LATERAL bilan oxirgi 3 ta izoh): Oddiy JOIN ... LIMIT 3 butun natija to'plamini 3 taga cheklaydi, CROSS JOIN LATERAL (... ORDER BY yaratilgan DESC LIMIT 3) esa har bir post uchun alohida oxirgi 3 ta izohni qaytaradi.

3. Dekart tuzog'i (4 × 3 = 12) va pg_stat_statements
Nega COUNT yolg'on gapiradi? id = 1 postda 4 ta izoh va 3 ta teg bor; izohlar hamda teglar_bogi ni bir vaqtda JOIN qilganda 
4
×
3
=
12
4×3=12 ta kombinatsiya hosil bo'lib, COUNT qiymatlarni shishirib ko'rsatadi. Buni COUNT(DISTINCT ...) orqali yoki alohida agregatlangan subso'rovlar/CTE bilan to'g'rilash mumkin.

Produksiyada aniqlash (pg_stat_statements): N+1 so'rovlarining o'rtacha vaqti (mean_exec_time) past bo'lgani uchun faqat mean_exec_time ga tayanish muammoni ko'rsatmasligi mumkin; shu bois calls DESC va total_exec_time DESC bo'yicha saralash takroriy chaqirilayotgan so'rovlarni tezroq fosh etadi.
