Ahmad Reihan Alavi
ID Pelamar : 287738

========================

Informasi RDBMS:
Server: Localhost via UNIX socket
Server type: MariaDB

========================

# Soal Nomor 1
Masih belum bisa disolved secara syntax. Belum ada SQL Statement yang sedang dikerjakan.

========================

# Soal Nomor 2
SELECT
	data_nasabah.IdNasabah,
    data_nasabah.KodeCabang,
    data_nasabah.NamaNasabah,
    data_nasabah.TanggalLahir,
    IF(STR_TO_DATE(data_nasabah.TanggalLahir, '%Y%m%d') IS NOT NULL, 'True', 'False') AS 'CekTanggal'
FROM data_nasabah

========================

# Soal Nomor 3
Masih belum bisa disolved secara syntax. SQL Statement saat ini:
SELECT
CASE
    WHEN age <= 14 THEN '1'
    WHEN age BETWEEN 15 and 19 THEN '2'
    WHEN age BETWEEN 20 and 24 THEN '3'
    WHEN age BETWEEN 25 and 29 THEN '4'
    WHEN age BETWEEN 30 and 34 THEN '5'
    WHEN age BETWEEN 35 and 39 THEN '6'
    WHEN age BETWEEN 40 and 44 THEN '7'
    WHEN age BETWEEN 45 and 49 THEN '8'
    WHEN age BETWEEN 50 and 54 THEN '9'
    WHEN age BETWEEN 55 and 59 THEN '10'
    WHEN age >= 60 THEN '11'
    WHEN age IS NULL THEN 'Tidak Valid'
END as 'KelompokUsia',
COUNT(*) AS 'Total'
FROM (SELECT TIMESTAMPDIFF(YEAR, data_nasabah.TanggalLahir, CURDATE()) AS age, data_nasabah.Pekerjaan as 'Pekerjaan' FROM data_nasabah) as derived

GROUP BY 'KelompokUsia'