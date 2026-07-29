# Panduan dan Perhitungan Algoritma C4.5

Dokumen ini dibuat berdasarkan implementasi `App\Service\C45` dan dataset training aktif pada proyek ini.

## Konteks Data dan Model

- File dataset: `C:\laragon\www\c45\public\assets/DataTraining/2025.xlsx`
- Jumlah baris training: `20000`
- Kolom target: `Status`
- Fitur yang dipakai: `Level`, `Type`, `Quota`, `Absence`, `Discipline`, `Performance`
- Tipe fitur: `Level=categorical`, `Type=categorical`, `Quota=categorical`, `Absence=categorical`, `Discipline=categorical`, `Performance=categorical`
- Distribusi kelas awal: `dilepaskan=9423, dipertahankan=6545, dipertimbangkan=4032`
- Entropy dataset awal: `1.504705`
- Root split model final: `Performance`
- Kedalaman tree final: `6`
- Jumlah leaf final: `39`
- Akurasi training: `0.868300`

## Tahap Normalisasi Atribut

Sebelum data masuk ke perhitungan entropy dan gain, proyek ini melakukan dua lapisan normalisasi:

1. normalisasi umum saat membaca file training `2025.xlsx` pada `App\Service\C45`
2. normalisasi semantik per atribut saat aplikasi membentuk sampel data karyawan dari master data

### Normalisasi umum dataset

- Setiap nilai string di-`trim()`; string kosong diubah menjadi `null`.
- Baris dengan target `Status = null` dibuang dari training.
- Kolom `NIK` dan `Nama` dibaca, tetapi diabaikan sebagai fitur karena hanya dipakai sebagai identitas.
- Setiap baris training diberi bobot awal `w_i = 1.0`.
- Pada dataset aktif, seluruh fitur training tidak memiliki nilai kosong sehingga tidak ada pembobotan pecahan akibat missing value.

### Normalisasi per atribut

Bagian ini menjelaskan bagaimana masing-masing atribut dibentuk atau dinormalisasi di dalam proyek, sehingga nilai yang masuk ke C4.5 dapat dilacak dari data operasionalnya.

#### 1. Atribut `Level`

Sumber implementasi: `App\Service\LevelService`.

Lama bekerja dihitung terlebih dahulu:

$$YearsWorked_i = \frac{\text{selisih hari antara } hire\_date_i \text{ dan tanggal acuan}}{365}$$

Kemudian dinormalisasi menjadi kategori:

$$Level_i = \begin{cases} senior, & YearsWorked_i > 1 \\ junior, & YearsWorked_i \le 1 \end{cases}$$

Artinya, karyawan dengan masa kerja lebih dari 1 tahun masuk kategori `senior`, selain itu `junior`.

#### 2. Atribut `Type`

Sumber implementasi: `App\Service\TypeService`.

Normalisasi dilakukan dengan mengubah `status` karyawan menjadi huruf kecil:

$$Type_i = strtolower(status_i)$$

Contoh hasil: `Tetap \rightarrow tetap`, `Purna Waktu \rightarrow purna waktu`, `Harian Lepas \rightarrow harian lepas`.

#### 3. Atribut `Quota`

Sumber implementasi: `App\Service\QuotaService`.

Pertama dihitung jumlah karyawan per departemen:

$$DeptCount_d = |\{i \mid department_i = d\}|$$

Lalu jumlah tersebut dinormalisasi:

$$Quota_i = \begin{cases} banyak, & DeptCount_{dept(i)} > 20 \\ cukup, & 5 < DeptCount_{dept(i)} \le 20 \\ kurang, & DeptCount_{dept(i)} \le 5 \end{cases}$$

Catatan penting: service proyek mendukung tiga nilai (`kurang`, `cukup`, `banyak`), tetapi dataset training aktif hanya memuat dua nilai yang muncul, yaitu `kurang` dan `banyak`.

#### 4. Atribut `Absence`

Sumber implementasi: `App\Service\AbsenceService`.

Jumlah kehadiran tahunan terlebih dahulu dibatasi pada rentang hari kerja efektif:

$$Attendance_i = \min(\max(amount_i, 0), 264)$$

Lalu dinormalisasi menjadi label kategori:

$$Absence_i = \begin{cases} Baik, & Attendance_i \ge 240 \\ Cukup, & 230 \le Attendance_i < 240 \\ Kurang, & Attendance_i < 230 \end{cases}$$

Pada level aplikasi, jika seorang karyawan memiliki lebih dari satu catatan absensi dalam satu tahun, total `amount` per tahun dijumlahkan terlebih dahulu lalu baru dipetakan ke label di atas.

#### 5. Atribut `Discipline`

Sumber implementasi: `App\Service\DisciplineService`.

Nilai disiplin dinormalisasi dengan aturan:

$$Discipline_i = \begin{cases} \text{Tidak Ada}, & level_i = null \text{ atau } level_i = \"null\" \\ level_i, & \text{lainnya} \end{cases}$$

Jadi input kosong atau string literal `null` dipetakan menjadi `Tidak Ada`, sedangkan nilai seperti `Ringan`, `Sedang`, dan `Berat` dipertahankan.

#### 6. Atribut `Performance`

Sumber implementasi: `App\Service\PerformanceService`.

Aturannya paralel dengan `Discipline`:

$$Performance_i = \begin{cases} \text{Tidak Ada}, & level_i = null \text{ atau } level_i = \"null\" \\ level_i, & \text{lainnya} \end{cases}$$

Secara praktis, nilai `Rendah`, `Sedang`, dan `Tinggi` dipakai apa adanya; nilai kosong dipetakan ke `Tidak Ada`.

#### 7. Target `Status`

Pada dataset training, `Status` adalah label kelas akhir yang diprediksi C4.5. Di level loader `C45`, nilai ini hanya dinormalisasi secara umum: string di-`trim()`, string kosong menjadi `null`, lalu baris tanpa status dibuang.

Secara himpunan, domain label target pada dataset aktif adalah:

$$Status_i \in \{dilepaskan, dipertahankan, dipertimbangkan\}$$

### Ringkasan normalisasi atribut

| Atribut | Rumus/aturan normalisasi | Domain hasil pada proyek |
| --- | --- | --- |
| `Level` | `YearsWorked > 1 => senior`, selain itu `junior` | `junior`, `senior` |
| `Type` | `strtolower(status)` | `harian lepas`, `kontrak`, `magang`, `masa percobaan`, `paruh waktu`, `purna waktu`, `tetap` |
| `Quota` | `>20 => banyak`, `>5 => cukup`, selain itu `kurang` | service: `kurang`, `cukup`, `banyak`; dataset aktif: `kurang`, `banyak` |
| `Absence` | `>=240 => Baik`, `230-239 => Cukup`, `<230 => Kurang` | `Baik`, `Cukup`, `Kurang` |
| `Discipline` | `null/"null" => Tidak Ada`, selain itu nilai asli | `Tidak Ada`, `Ringan`, `Sedang`, `Berat` |
| `Performance` | `null/"null" => Tidak Ada`, selain itu nilai asli | `Tidak Ada`, `Rendah`, `Sedang`, `Tinggi` |
| `Status` | trim string; `null` dibuang dari training | `dilepaskan`, `dipertahankan`, `dipertimbangkan` |

### Nilai unik setiap atribut

| Atribut | Nilai unik |
| --- | --- |
| `Level` | junior, senior |
| `Type` | harian lepas, kontrak, magang, masa percobaan, paruh waktu, purna waktu, tetap |
| `Quota` | banyak, kurang |
| `Absence` | Baik, Cukup, Kurang |
| `Discipline` | Berat, Ringan, Sedang, Tidak Ada |
| `Performance` | Rendah, Sedang, Tinggi |
| `Status` | dilepaskan, dipertahankan, dipertimbangkan |

Semua atribut training pada dataset aktif tidak memiliki nilai kosong (`null=0`), sehingga seluruh baris memiliki bobot `w_i = 1` dan rumus gain yang dipakai pada dokumen ini menyederhana menjadi rumus C4.5 klasik tanpa penyesuaian missing value.

## Notasi Matematis

- `S_N`: himpunan data pada node `N`.
- `|S_N|`: jumlah data pada node `N`. Pada dataset ini nilainya sama dengan total bobot karena setiap baris memiliki `w_i = 1`.
- `C`: himpunan kelas target, yaitu `{dilepaskan, dipertahankan, dipertimbangkan}`.
- `n_{N,c}`: jumlah data pada node `N` yang berlabel kelas `c`.
- `p_{N,c} = n_{N,c} / |S_N|`: proporsi kelas `c` pada node `N`.
- `A`: satu atribut kandidat split.
- `V(A)`: himpunan nilai unik dari atribut `A`.
- `S_{N,v}`: subset data pada node `N` dengan nilai atribut `A = v`.
- `|S_{N,v}|`: jumlah data pada cabang `v`.
- `H(S_N)`: entropy node `N`.
- `H(A|S_N)`: entropy setelah node `N` dipecah oleh atribut `A` (weighted entropy).
- `Gain(S_N, A)`: information gain atribut `A` pada node `N`.
- `SplitInfo(S_N, A)`: split information atribut `A` pada node `N`.
- `GainRatio(S_N, A) = Gain(S_N, A) / SplitInfo(S_N, A)`: metrik utama pemilihan split pada implementasi C4.5 proyek ini.

## Rumus Matematis

### Entropy

$$H(S_N) = - \sum_{c \in C} p_{N,c} \log_2 p_{N,c}$$

dengan:

$$p_{N,c} = \frac{n_{N,c}}{|S_N|}$$

### Weighted Entropy per atribut

$$H(A|S_N) = \sum_{v \in V(A)} \frac{|S_{N,v}|}{|S_N|} H(S_{N,v})$$

### Information Gain

$$Gain(S_N, A) = H(S_N) - H(A|S_N)$$

### Split Information

$$SplitInfo(S_N, A) = -\sum_{v \in V(A)} \frac{|S_{N,v}|}{|S_N|} \log_2 \left(\frac{|S_{N,v}|}{|S_N|}\right)$$

### Gain Ratio

$$GainRatio(S_N, A) = \frac{Gain(S_N, A)}{SplitInfo(S_N, A)}$$

### Rumus implementasi proyek saat ada missing value

Service `C45` pada proyek ini memakai bentuk umum berikut ketika ada data kosong pada atribut tertentu:

$$Gain_{impl}(S_N, A) = \frac{W_{known}}{W_N} \left(H(S_{known}) - \sum_{v \in V(A)} \frac{W_v}{W_{known}} H(S_v)\right)$$

Pada dataset aktif, semua nilai atribut lengkap, sehingga `W_{known} = W_N = |S_N|` dan rumus tersebut tepat menyederhana menjadi rumus gain klasik di atas.

## Ringkasan Struktur Node

| Node | Tipe | Jalur | Jumlah data | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- | --- |
| N0 | decision | ROOT | 20000 | dilepaskan=9423, dipertahankan=6545, dipertimbangkan=4032 | 1.504705 |
| N1 | decision | Performance = Rendah | 6612 | dilepaskan=5140, dipertahankan=533, dipertimbangkan=939 | 0.975182 |
| N2 | decision | Performance = Rendah AND Discipline = Tidak Ada | 1618 | dilepaskan=633, dipertahankan=367, dipertimbangkan=618 | 1.545529 |
| N3 | leaf | Performance = Rendah AND Discipline = Tidak Ada AND Absence = Kurang | 543 | dilepaskan=543 | 0.000000 |
| N4 | leaf | Performance = Rendah AND Discipline = Tidak Ada AND Absence = Cukup | 560 | dilepaskan=35, dipertahankan=182, dipertimbangkan=343 | 1.210155 |
| N5 | leaf | Performance = Rendah AND Discipline = Tidak Ada AND Absence = Baik | 515 | dilepaskan=55, dipertahankan=185, dipertimbangkan=275 | 1.358556 |
| N6 | decision | Performance = Rendah AND Discipline = Ringan | 1650 | dilepaskan=1163, dipertahankan=166, dipertimbangkan=321 | 1.148488 |
| N7 | leaf | Performance = Rendah AND Discipline = Ringan AND Absence = Cukup | 576 | dilepaskan=576 | 0.000000 |
| N8 | leaf | Performance = Rendah AND Discipline = Ringan AND Absence = Kurang | 527 | dilepaskan=527 | 0.000000 |
| N9 | leaf | Performance = Rendah AND Discipline = Ringan AND Absence = Baik | 547 | dilepaskan=60, dipertahankan=166, dipertimbangkan=321 | 1.323087 |
| N10 | leaf | Performance = Rendah AND Discipline = Sedang | 1665 | dilepaskan=1665 | 0.000000 |
| N11 | leaf | Performance = Rendah AND Discipline = Berat | 1679 | dilepaskan=1679 | 0.000000 |
| N12 | decision | Performance = Sedang | 6666 | dilepaskan=2933, dipertahankan=2385, dipertimbangkan=1348 | 1.518005 |
| N13 | leaf | Performance = Sedang AND Discipline = Berat | 1629 | dilepaskan=1629 | 0.000000 |
| N14 | decision | Performance = Sedang AND Discipline = Sedang | 1625 | dilepaskan=623, dipertahankan=331, dipertimbangkan=671 | 1.524769 |
| N15 | leaf | Performance = Sedang AND Discipline = Sedang AND Absence = Cukup | 562 | dilepaskan=43, dipertahankan=161, dipertimbangkan=358 | 1.214830 |
| N16 | leaf | Performance = Sedang AND Discipline = Sedang AND Absence = Kurang | 530 | dilepaskan=530 | 0.000000 |
| N17 | leaf | Performance = Sedang AND Discipline = Sedang AND Absence = Baik | 533 | dilepaskan=50, dipertahankan=170, dipertimbangkan=313 | 1.297081 |
| N18 | decision | Performance = Sedang AND Discipline = Ringan | 1680 | dilepaskan=628, dipertahankan=714, dipertimbangkan=338 | 1.520744 |
| N19 | leaf | Performance = Sedang AND Discipline = Ringan AND Absence = Baik | 553 | dipertahankan=553 | 0.000000 |
| N20 | leaf | Performance = Sedang AND Discipline = Ringan AND Absence = Kurang | 573 | dilepaskan=573 | 0.000000 |
| N21 | leaf | Performance = Sedang AND Discipline = Ringan AND Absence = Cukup | 554 | dilepaskan=55, dipertahankan=161, dipertimbangkan=338 | 1.283869 |
| N22 | decision | Performance = Sedang AND Discipline = Tidak Ada | 1732 | dilepaskan=53, dipertahankan=1340, dipertimbangkan=339 | 0.900910 |
| N23 | leaf | Performance = Sedang AND Discipline = Tidak Ada AND Absence = Cukup | 584 | dipertahankan=584 | 0.000000 |
| N24 | leaf | Performance = Sedang AND Discipline = Tidak Ada AND Absence = Baik | 575 | dipertahankan=575 | 0.000000 |
| N25 | leaf | Performance = Sedang AND Discipline = Tidak Ada AND Absence = Kurang | 573 | dilepaskan=53, dipertahankan=181, dipertimbangkan=339 | 1.290847 |
| N26 | decision | Performance = Tinggi | 6722 | dilepaskan=1350, dipertahankan=3627, dipertimbangkan=1745 | 1.450481 |
| N27 | decision | Performance = Tinggi AND Absence = Kurang | 2229 | dilepaskan=1203, dipertahankan=332, dipertimbangkan=694 | 1.413506 |
| N28 | leaf | Performance = Tinggi AND Absence = Kurang AND Discipline = Tidak Ada | 591 | dilepaskan=57, dipertahankan=164, dipertimbangkan=370 | 1.261626 |
| N29 | leaf | Performance = Tinggi AND Absence = Kurang AND Discipline = Berat | 569 | dilepaskan=569 | 0.000000 |
| N30 | leaf | Performance = Tinggi AND Absence = Kurang AND Discipline = Ringan | 539 | dilepaskan=47, dipertahankan=168, dipertimbangkan=324 | 1.272497 |
| N31 | leaf | Performance = Tinggi AND Absence = Kurang AND Discipline = Sedang | 530 | dilepaskan=530 | 0.000000 |
| N32 | decision | Performance = Tinggi AND Absence = Cukup | 2253 | dilepaskan=98, dipertahankan=1470, dipertimbangkan=685 | 1.120913 |
| N33 | leaf | Performance = Tinggi AND Absence = Cukup AND Discipline = Ringan | 555 | dipertahankan=555 | 0.000000 |
| N34 | leaf | Performance = Tinggi AND Absence = Cukup AND Discipline = Sedang | 507 | dilepaskan=46, dipertahankan=142, dipertimbangkan=319 | 1.248953 |
| N35 | leaf | Performance = Tinggi AND Absence = Cukup AND Discipline = Berat | 589 | dilepaskan=52, dipertahankan=171, dipertimbangkan=366 | 1.253700 |
| N36 | leaf | Performance = Tinggi AND Absence = Cukup AND Discipline = Tidak Ada | 602 | dipertahankan=602 | 0.000000 |
| N37 | decision | Performance = Tinggi AND Absence = Baik | 2240 | dilepaskan=49, dipertahankan=1825, dipertimbangkan=366 | 0.788509 |
| N38 | decision | Performance = Tinggi AND Absence = Baik AND Discipline = Berat | 609 | dilepaskan=49, dipertahankan=194, dipertimbangkan=366 | 1.259740 |
| N39 | decision | Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang | 298 | dilepaskan=20, dipertahankan=110, dipertimbangkan=168 | 1.258439 |
| N40 | decision | Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = tetap | 125 | dilepaskan=9, dipertahankan=44, dipertimbangkan=72 | 1.261953 |
| N41 | leaf | Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = tetap AND Level = senior | 115 | dilepaskan=7, dipertahankan=39, dipertimbangkan=69 | 1.217052 |
| N42 | leaf | Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = tetap AND Level = junior | 10 | dilepaskan=2, dipertahankan=5, dipertimbangkan=3 | 1.485475 |
| N43 | decision | Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = purna waktu | 118 | dilepaskan=11, dipertahankan=43, dipertimbangkan=64 | 1.328549 |
| N44 | leaf | Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = purna waktu AND Level = senior | 101 | dilepaskan=10, dipertahankan=32, dipertimbangkan=59 | 1.308754 |
| N45 | leaf | Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = purna waktu AND Level = junior | 17 | dilepaskan=1, dipertahankan=11, dipertimbangkan=5 | 1.166087 |
| N46 | leaf | Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = magang | 2 | dipertimbangkan=2 | 0.000000 |
| N47 | leaf | Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = kontrak | 22 | dipertahankan=8, dipertimbangkan=14 | 0.945660 |
| N48 | leaf | Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = harian lepas | 17 | dipertahankan=7, dipertimbangkan=10 | 0.977418 |
| N49 | decision | Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = paruh waktu | 14 | dipertahankan=8, dipertimbangkan=6 | 0.985228 |
| N50 | leaf | Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = paruh waktu AND Level = junior | 9 | dipertahankan=3, dipertimbangkan=6 | 0.918296 |
| N51 | leaf | Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = paruh waktu AND Level = senior | 5 | dipertahankan=5 | 0.000000 |
| N52 | leaf | Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = banyak | 311 | dilepaskan=29, dipertahankan=84, dipertimbangkan=198 | 1.243958 |
| N53 | leaf | Performance = Tinggi AND Absence = Baik AND Discipline = Sedang | 500 | dipertahankan=500 | 0.000000 |
| N54 | leaf | Performance = Tinggi AND Absence = Baik AND Discipline = Tidak Ada | 614 | dipertahankan=614 | 0.000000 |
| N55 | leaf | Performance = Tinggi AND Absence = Baik AND Discipline = Ringan | 517 | dipertahankan=517 | 0.000000 |

## Node N0

- Tipe node: `decision`
- Jalur: `ROOT`
- Jumlah data: `20000`
- Distribusi kelas: `dilepaskan=9423, dipertahankan=6545, dipertimbangkan=4032`
- Entropy node: `H(S_N0) = -(9423/20000) log2(9423/20000) - (6545/20000) log2(6545/20000) - (4032/20000) log2(4032/20000) = 1.504705`
- Atribut tersedia: `Level`, `Type`, `Quota`, `Absence`, `Discipline`, `Performance`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 1.504642 | 0.000063 | 0.783720 | 0.000080 | Tidak |
| `Type` | 1.504236 | 0.000469 | 1.926081 | 0.000243 | Tidak |
| `Quota` | 1.504673 | 0.000032 | 0.999983 | 0.000032 | Tidak |
| `Absence` | 1.341402 | 0.163303 | 1.584950 | 0.103034 | Tidak |
| `Discipline` | 1.297875 | 0.206830 | 1.999540 | 0.103439 | Tidak |
| `Performance` | 1.315853 | 0.188853 | 1.584930 | 0.119155 | Ya |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 15334 | 0.766700 | dilepaskan=7263, dipertahankan=4988, dipertimbangkan=3083 | 1.502990 |
| `junior` | 4666 | 0.233300 | dilepaskan=2160, dipertahankan=1557, dipertimbangkan=949 | 1.510073 |

- Weighted entropy: `H(Level|S) = (15334/20000) × 1.502990 + (4666/20000) × 1.510073 = 1.504642`
- Gain: `Gain(S,Level) = 1.504705 - 1.504642 = 0.000063`
- Split info: `SplitInfo(S,Level) = -(15334/20000) log2(15334/20000) - (4666/20000) log2(4666/20000) = 0.783720`
- Gain ratio: `GainRatio(S,Level) = 0.000063 / 0.783720 = 0.000080`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `tetap` | 8005 | 0.400250 | dilepaskan=3798, dipertahankan=2628, dipertimbangkan=1579 | 1.499842 |
| `kontrak` | 1358 | 0.067900 | dilepaskan=622, dipertahankan=466, dipertimbangkan=270 | 1.508821 |
| `purna waktu` | 7852 | 0.392600 | dilepaskan=3710, dipertahankan=2553, dipertimbangkan=1589 | 1.504523 |
| `harian lepas` | 1172 | 0.058600 | dilepaskan=547, dipertahankan=362, dipertimbangkan=263 | 1.520386 |
| `paruh waktu` | 1309 | 0.065450 | dilepaskan=588, dipertahankan=450, dipertimbangkan=271 | 1.518595 |
| `magang` | 149 | 0.007450 | dilepaskan=77, dipertahankan=43, dipertimbangkan=29 | 1.469146 |
| `masa percobaan` | 155 | 0.007750 | dilepaskan=81, dipertahankan=43, dipertimbangkan=31 | 1.466851 |

- Weighted entropy: `H(Type|S) = (8005/20000) × 1.499842 + (1358/20000) × 1.508821 + (7852/20000) × 1.504523 + (1172/20000) × 1.520386 + (1309/20000) × 1.518595 + (149/20000) × 1.469146 + (155/20000) × 1.466851 = 1.504236`
- Gain: `Gain(S,Type) = 1.504705 - 1.504236 = 0.000469`
- Split info: `SplitInfo(S,Type) = -(8005/20000) log2(8005/20000) - (1358/20000) log2(1358/20000) - (7852/20000) log2(7852/20000) - (1172/20000) log2(1172/20000) - (1309/20000) log2(1309/20000) - (149/20000) log2(149/20000) - (155/20000) log2(155/20000) = 1.926081`
- Gain ratio: `GainRatio(S,Type) = 0.000469 / 1.926081 = 0.000243`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 10048 | 0.502400 | dilepaskan=4748, dipertahankan=3301, dipertimbangkan=1999 | 1.502091 |
| `banyak` | 9952 | 0.497600 | dilepaskan=4675, dipertahankan=3244, dipertimbangkan=2033 | 1.507280 |

- Weighted entropy: `H(Quota|S) = (10048/20000) × 1.502091 + (9952/20000) × 1.507280 = 1.504673`
- Gain: `Gain(S,Quota) = 1.504705 - 1.504673 = 0.000032`
- Split info: `SplitInfo(S,Quota) = -(10048/20000) log2(10048/20000) - (9952/20000) log2(9952/20000) = 0.999983`
- Gain ratio: `GainRatio(S,Quota) = 0.000032 / 0.999983 = 0.000032`

#### Atribut `Absence`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `Kurang` | 6651 | 0.332550 | dilepaskan=5105, dipertahankan=513, dipertimbangkan=1033 | 0.995353 |
| `Cukup` | 6706 | 0.335300 | dilepaskan=2424, dipertahankan=2558, dipertimbangkan=1724 | 1.564842 |
| `Baik` | 6643 | 0.332150 | dilepaskan=1894, dipertahankan=3474, dipertimbangkan=1275 | 1.462308 |

- Weighted entropy: `H(Absence|S) = (6651/20000) × 0.995353 + (6706/20000) × 1.564842 + (6643/20000) × 1.462308 = 1.341402`
- Gain: `Gain(S,Absence) = 1.504705 - 1.341402 = 0.163303`
- Split info: `SplitInfo(S,Absence) = -(6651/20000) log2(6651/20000) - (6706/20000) log2(6706/20000) - (6643/20000) log2(6643/20000) = 1.584950`
- Gain ratio: `GainRatio(S,Absence) = 0.163303 / 1.584950 = 0.103034`

#### Atribut `Discipline`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `Tidak Ada` | 5157 | 0.257850 | dilepaskan=743, dipertahankan=3087, dipertimbangkan=1327 | 1.349795 |
| `Ringan` | 4941 | 0.247050 | dilepaskan=1838, dipertahankan=2120, dipertimbangkan=983 | 1.517935 |
| `Berat` | 5075 | 0.253750 | dilepaskan=3978, dipertahankan=365, dipertimbangkan=732 | 0.951454 |
| `Sedang` | 4827 | 0.241350 | dilepaskan=2864, dipertahankan=973, dipertimbangkan=990 | 1.381368 |

- Weighted entropy: `H(Discipline|S) = (5157/20000) × 1.349795 + (4941/20000) × 1.517935 + (5075/20000) × 0.951454 + (4827/20000) × 1.381368 = 1.297875`
- Gain: `Gain(S,Discipline) = 1.504705 - 1.297875 = 0.206830`
- Split info: `SplitInfo(S,Discipline) = -(5157/20000) log2(5157/20000) - (4941/20000) log2(4941/20000) - (5075/20000) log2(5075/20000) - (4827/20000) log2(4827/20000) = 1.999540`
- Gain ratio: `GainRatio(S,Discipline) = 0.206830 / 1.999540 = 0.103439`

#### Atribut `Performance`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `Rendah` | 6612 | 0.330600 | dilepaskan=5140, dipertahankan=533, dipertimbangkan=939 | 0.975182 |
| `Sedang` | 6666 | 0.333300 | dilepaskan=2933, dipertahankan=2385, dipertimbangkan=1348 | 1.518005 |
| `Tinggi` | 6722 | 0.336100 | dilepaskan=1350, dipertahankan=3627, dipertimbangkan=1745 | 1.450481 |

- Weighted entropy: `H(Performance|S) = (6612/20000) × 0.975182 + (6666/20000) × 1.518005 + (6722/20000) × 1.450481 = 1.315853`
- Gain: `Gain(S,Performance) = 1.504705 - 1.315853 = 0.188853`
- Split info: `SplitInfo(S,Performance) = -(6612/20000) log2(6612/20000) - (6666/20000) log2(6666/20000) - (6722/20000) log2(6722/20000) = 1.584930`
- Gain ratio: `GainRatio(S,Performance) = 0.188853 / 1.584930 = 0.119155`

### Keputusan split

- Atribut terpilih: `Performance`
- Gain model final: `0.188853`
- Gain ratio model final: `0.119155`
- Split info model final: `1.584930`

## Node N1

- Tipe node: `decision`
- Jalur: `Performance = Rendah`
- Jumlah data: `6612`
- Distribusi kelas: `dilepaskan=5140, dipertahankan=533, dipertimbangkan=939`
- Entropy node: `H(S_N1) = -(5140/6612) log2(5140/6612) - (533/6612) log2(533/6612) - (939/6612) log2(939/6612) = 0.975182`
- Atribut tersedia: `Level`, `Type`, `Quota`, `Absence`, `Discipline`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 0.974857 | 0.000324 | 0.784607 | 0.000413 | Tidak |
| `Type` | 0.973978 | 0.001204 | 1.928472 | 0.000624 | Tidak |
| `Quota` | 0.975022 | 0.000159 | 0.999979 | 0.000159 | Tidak |
| `Absence` | 0.803513 | 0.171669 | 1.584955 | 0.108312 | Tidak |
| `Discipline` | 0.664802 | 0.310380 | 1.999864 | 0.155200 | Ya |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 5066 | 0.766183 | dilepaskan=3960, dipertahankan=407, dipertimbangkan=699 | 0.964294 |
| `junior` | 1546 | 0.233817 | dilepaskan=1180, dipertahankan=126, dipertimbangkan=240 | 1.009470 |

- Weighted entropy: `H(Level|S) = (5066/6612) × 0.964294 + (1546/6612) × 1.009470 = 0.974857`
- Gain: `Gain(S,Level) = 0.975182 - 0.974857 = 0.000324`
- Split info: `SplitInfo(S,Level) = -(5066/6612) log2(5066/6612) - (1546/6612) log2(1546/6612) = 0.784607`
- Gain ratio: `GainRatio(S,Level) = 0.000324 / 0.784607 = 0.000413`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `tetap` | 2669 | 0.403660 | dilepaskan=2079, dipertahankan=209, dipertimbangkan=381 | 0.969398 |
| `kontrak` | 418 | 0.063218 | dilepaskan=329, dipertahankan=34, dipertimbangkan=55 | 0.951311 |
| `purna waktu` | 2580 | 0.390200 | dilepaskan=2013, dipertahankan=220, dipertimbangkan=347 | 0.971489 |
| `paruh waktu` | 430 | 0.065033 | dilepaskan=318, dipertahankan=39, dipertimbangkan=73 | 1.070322 |
| `magang` | 58 | 0.008772 | dilepaskan=46, dipertahankan=3, dipertimbangkan=9 | 0.903359 |
| `harian lepas` | 404 | 0.061101 | dilepaskan=314, dipertahankan=26, dipertimbangkan=64 | 0.958404 |
| `masa percobaan` | 53 | 0.008016 | dilepaskan=41, dipertahankan=2, dipertimbangkan=10 | 0.918884 |

- Weighted entropy: `H(Type|S) = (2669/6612) × 0.969398 + (418/6612) × 0.951311 + (2580/6612) × 0.971489 + (430/6612) × 1.070322 + (58/6612) × 0.903359 + (404/6612) × 0.958404 + (53/6612) × 0.918884 = 0.973978`
- Gain: `Gain(S,Type) = 0.975182 - 0.973978 = 0.001204`
- Split info: `SplitInfo(S,Type) = -(2669/6612) log2(2669/6612) - (418/6612) log2(418/6612) - (2580/6612) log2(2580/6612) - (430/6612) log2(430/6612) - (58/6612) log2(58/6612) - (404/6612) log2(404/6612) - (53/6612) log2(53/6612) = 1.928472`
- Gain ratio: `GainRatio(S,Type) = 0.001204 / 1.928472 = 0.000624`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 3324 | 0.502722 | dilepaskan=2604, dipertahankan=263, dipertimbangkan=457 | 0.959044 |
| `banyak` | 3288 | 0.497278 | dilepaskan=2536, dipertahankan=270, dipertimbangkan=482 | 0.991176 |

- Weighted entropy: `H(Quota|S) = (3324/6612) × 0.959044 + (3288/6612) × 0.991176 = 0.975022`
- Gain: `Gain(S,Quota) = 0.975182 - 0.975022 = 0.000159`
- Split info: `SplitInfo(S,Quota) = -(3324/6612) log2(3324/6612) - (3288/6612) log2(3288/6612) = 0.999979`
- Gain ratio: `GainRatio(S,Quota) = 0.000159 / 0.999979 = 0.000159`

#### Atribut `Absence`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `Kurang` | 2194 | 0.331821 | dilepaskan=2194 | 0.000000 |
| `Cukup` | 2211 | 0.334392 | dilepaskan=1686, dipertahankan=182, dipertimbangkan=343 | 1.011851 |
| `Baik` | 2207 | 0.333787 | dilepaskan=1260, dipertahankan=351, dipertimbangkan=596 | 1.393577 |

- Weighted entropy: `H(Absence|S) = (2194/6612) × 0.000000 + (2211/6612) × 1.011851 + (2207/6612) × 1.393577 = 0.803513`
- Gain: `Gain(S,Absence) = 0.975182 - 0.803513 = 0.171669`
- Split info: `SplitInfo(S,Absence) = -(2194/6612) log2(2194/6612) - (2211/6612) log2(2211/6612) - (2207/6612) log2(2207/6612) = 1.584955`
- Gain ratio: `GainRatio(S,Absence) = 0.171669 / 1.584955 = 0.108312`

#### Atribut `Discipline`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `Tidak Ada` | 1618 | 0.244707 | dilepaskan=633, dipertahankan=367, dipertimbangkan=618 | 1.545529 |
| `Ringan` | 1650 | 0.249546 | dilepaskan=1163, dipertahankan=166, dipertimbangkan=321 | 1.148488 |
| `Sedang` | 1665 | 0.251815 | dilepaskan=1665 | 0.000000 |
| `Berat` | 1679 | 0.253932 | dilepaskan=1679 | 0.000000 |

- Weighted entropy: `H(Discipline|S) = (1618/6612) × 1.545529 + (1650/6612) × 1.148488 + (1665/6612) × 0.000000 + (1679/6612) × 0.000000 = 0.664802`
- Gain: `Gain(S,Discipline) = 0.975182 - 0.664802 = 0.310380`
- Split info: `SplitInfo(S,Discipline) = -(1618/6612) log2(1618/6612) - (1650/6612) log2(1650/6612) - (1665/6612) log2(1665/6612) - (1679/6612) log2(1679/6612) = 1.999864`
- Gain ratio: `GainRatio(S,Discipline) = 0.310380 / 1.999864 = 0.155200`

### Keputusan split

- Atribut terpilih: `Discipline`
- Gain model final: `0.310380`
- Gain ratio model final: `0.155200`
- Split info model final: `1.999864`

## Node N2

- Tipe node: `decision`
- Jalur: `Performance = Rendah AND Discipline = Tidak Ada`
- Jumlah data: `1618`
- Distribusi kelas: `dilepaskan=633, dipertahankan=367, dipertimbangkan=618`
- Entropy node: `H(S_N2) = -(633/1618) log2(633/1618) - (367/1618) log2(367/1618) - (618/1618) log2(618/1618) = 1.545529`
- Atribut tersedia: `Level`, `Type`, `Quota`, `Absence`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 1.544657 | 0.000872 | 0.791611 | 0.001102 | Tidak |
| `Type` | 1.540890 | 0.004639 | 1.954722 | 0.002373 | Tidak |
| `Quota` | 1.543470 | 0.002059 | 0.999784 | 0.002059 | Tidak |
| `Absence` | 0.851263 | 0.694266 | 1.584106 | 0.438270 | Ya |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 1233 | 0.762052 | dilepaskan=494, dipertahankan=276, dipertimbangkan=463 | 1.542693 |
| `junior` | 385 | 0.237948 | dilepaskan=139, dipertahankan=91, dipertimbangkan=155 | 1.550945 |

- Weighted entropy: `H(Level|S) = (1233/1618) × 1.542693 + (385/1618) × 1.550945 = 1.544657`
- Gain: `Gain(S,Level) = 1.545529 - 1.544657 = 0.000872`
- Split info: `SplitInfo(S,Level) = -(1233/1618) log2(1233/1618) - (385/1618) log2(385/1618) = 0.791611`
- Gain ratio: `GainRatio(S,Level) = 0.000872 / 0.791611 = 0.001102`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `tetap` | 663 | 0.409765 | dilepaskan=275, dipertahankan=137, dipertimbangkan=251 | 1.527176 |
| `kontrak` | 102 | 0.063041 | dilepaskan=40, dipertahankan=23, dipertimbangkan=39 | 1.544487 |
| `purna waktu` | 607 | 0.375155 | dilepaskan=226, dipertahankan=156, dipertimbangkan=225 | 1.565184 |
| `paruh waktu` | 120 | 0.074166 | dilepaskan=47, dipertahankan=27, dipertimbangkan=46 | 1.544128 |
| `harian lepas` | 96 | 0.059333 | dilepaskan=31, dipertahankan=20, dipertimbangkan=45 | 1.510462 |
| `magang` | 16 | 0.009889 | dilepaskan=7, dipertahankan=2, dipertimbangkan=7 | 1.418564 |
| `masa percobaan` | 14 | 0.008653 | dilepaskan=7, dipertahankan=2, dipertimbangkan=5 | 1.431560 |

- Weighted entropy: `H(Type|S) = (663/1618) × 1.527176 + (102/1618) × 1.544487 + (607/1618) × 1.565184 + (120/1618) × 1.544128 + (96/1618) × 1.510462 + (16/1618) × 1.418564 + (14/1618) × 1.431560 = 1.540890`
- Gain: `Gain(S,Type) = 1.545529 - 1.540890 = 0.004639`
- Split info: `SplitInfo(S,Type) = -(663/1618) log2(663/1618) - (102/1618) log2(102/1618) - (607/1618) log2(607/1618) - (120/1618) log2(120/1618) - (96/1618) log2(96/1618) - (16/1618) log2(16/1618) - (14/1618) log2(14/1618) = 1.954722`
- Gain ratio: `GainRatio(S,Type) = 0.004639 / 1.954722 = 0.002373`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 795 | 0.491347 | dilepaskan=327, dipertahankan=185, dipertimbangkan=283 | 1.547109 |
| `banyak` | 823 | 0.508653 | dilepaskan=306, dipertahankan=182, dipertimbangkan=335 | 1.539955 |

- Weighted entropy: `H(Quota|S) = (795/1618) × 1.547109 + (823/1618) × 1.539955 = 1.543470`
- Gain: `Gain(S,Quota) = 1.545529 - 1.543470 = 0.002059`
- Split info: `SplitInfo(S,Quota) = -(795/1618) log2(795/1618) - (823/1618) log2(823/1618) = 0.999784`
- Gain ratio: `GainRatio(S,Quota) = 0.002059 / 0.999784 = 0.002059`

#### Atribut `Absence`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `Kurang` | 543 | 0.335600 | dilepaskan=543 | 0.000000 |
| `Cukup` | 560 | 0.346106 | dilepaskan=35, dipertahankan=182, dipertimbangkan=343 | 1.210155 |
| `Baik` | 515 | 0.318294 | dilepaskan=55, dipertahankan=185, dipertimbangkan=275 | 1.358556 |

- Weighted entropy: `H(Absence|S) = (543/1618) × 0.000000 + (560/1618) × 1.210155 + (515/1618) × 1.358556 = 0.851263`
- Gain: `Gain(S,Absence) = 1.545529 - 0.851263 = 0.694266`
- Split info: `SplitInfo(S,Absence) = -(543/1618) log2(543/1618) - (560/1618) log2(560/1618) - (515/1618) log2(515/1618) = 1.584106`
- Gain ratio: `GainRatio(S,Absence) = 0.694266 / 1.584106 = 0.438270`

### Keputusan split

- Atribut terpilih: `Absence`
- Gain model final: `0.694266`
- Gain ratio model final: `0.438270`
- Split info model final: `1.584106`

## Node N3

- Tipe node: `leaf`
- Jalur: `Performance = Rendah AND Discipline = Tidak Ada AND Absence = Kurang`
- Jumlah data: `543`
- Distribusi kelas: `dilepaskan=543`
- Entropy node: `H(S_N3) = -(543/543) log2(543/543) = 0.000000`
- Atribut tersedia: `Level`, `Type`, `Quota`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 0.000000 | 0.000000 | 0.758618 | 0.000000 | Tidak |
| `Type` | 0.000000 | 0.000000 | 1.946115 | 0.000000 | Tidak |
| `Quota` | 0.000000 | 0.000000 | 0.999293 | 0.000000 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 424 | 0.780847 | dilepaskan=424 | 0.000000 |
| `junior` | 119 | 0.219153 | dilepaskan=119 | 0.000000 |

- Weighted entropy: `H(Level|S) = (424/543) × 0.000000 + (119/543) × 0.000000 = 0.000000`
- Gain: `Gain(S,Level) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Level) = -(424/543) log2(424/543) - (119/543) log2(119/543) = 0.758618`
- Gain ratio: `GainRatio(S,Level) = 0.000000 / 0.758618 = 0.000000`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `tetap` | 234 | 0.430939 | dilepaskan=234 | 0.000000 |
| `purna waktu` | 196 | 0.360958 | dilepaskan=196 | 0.000000 |
| `paruh waktu` | 34 | 0.062615 | dilepaskan=34 | 0.000000 |
| `harian lepas` | 28 | 0.051565 | dilepaskan=28 | 0.000000 |
| `kontrak` | 38 | 0.069982 | dilepaskan=38 | 0.000000 |
| `magang` | 7 | 0.012891 | dilepaskan=7 | 0.000000 |
| `masa percobaan` | 6 | 0.011050 | dilepaskan=6 | 0.000000 |

- Weighted entropy: `H(Type|S) = (234/543) × 0.000000 + (196/543) × 0.000000 + (34/543) × 0.000000 + (28/543) × 0.000000 + (38/543) × 0.000000 + (7/543) × 0.000000 + (6/543) × 0.000000 = 0.000000`
- Gain: `Gain(S,Type) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Type) = -(234/543) log2(234/543) - (196/543) log2(196/543) - (34/543) log2(34/543) - (28/543) log2(28/543) - (38/543) log2(38/543) - (7/543) log2(7/543) - (6/543) log2(6/543) = 1.946115`
- Gain ratio: `GainRatio(S,Type) = 0.000000 / 1.946115 = 0.000000`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 280 | 0.515654 | dilepaskan=280 | 0.000000 |
| `banyak` | 263 | 0.484346 | dilepaskan=263 | 0.000000 |

- Weighted entropy: `H(Quota|S) = (280/543) × 0.000000 + (263/543) × 0.000000 = 0.000000`
- Gain: `Gain(S,Quota) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Quota) = -(280/543) log2(280/543) - (263/543) log2(263/543) = 0.999293`
- Gain ratio: `GainRatio(S,Quota) = 0.000000 / 0.999293 = 0.000000`

### Status akhir node

- Label daun: `dilepaskan`
- Alasan berhenti: `pure_node`
- Catatan: node sudah murni, sehingga entropy = 0 dan tidak perlu split lanjutan.

## Node N4

- Tipe node: `leaf`
- Jalur: `Performance = Rendah AND Discipline = Tidak Ada AND Absence = Cukup`
- Jumlah data: `560`
- Distribusi kelas: `dilepaskan=35, dipertahankan=182, dipertimbangkan=343`
- Entropy node: `H(S_N4) = -(35/560) log2(35/560) - (182/560) log2(182/560) - (343/560) log2(343/560) = 1.210155`
- Atribut tersedia: `Level`, `Type`, `Quota`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 1.209320 | 0.000835 | 0.822404 | 0.001015 | Tidak |
| `Type` | 1.195708 | 0.014447 | 1.974467 | 0.007317 | Tidak |
| `Quota` | 1.208522 | 0.001633 | 0.993771 | 0.001643 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `junior` | 144 | 0.257143 | dilepaskan=11, dipertahankan=47, dipertimbangkan=86 | 1.254799 |
| `senior` | 416 | 0.742857 | dilepaskan=24, dipertahankan=135, dipertimbangkan=257 | 1.193577 |

- Weighted entropy: `H(Level|S) = (144/560) × 1.254799 + (416/560) × 1.193577 = 1.209320`
- Gain: `Gain(S,Level) = 1.210155 - 1.209320 = 0.000835`
- Split info: `SplitInfo(S,Level) = -(144/560) log2(144/560) - (416/560) log2(416/560) = 0.822404`
- Gain ratio: `GainRatio(S,Level) = 0.000835 / 0.822404 = 0.001015`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kontrak` | 37 | 0.066071 | dilepaskan=1, dipertahankan=13, dipertimbangkan=23 | 1.097355 |
| `paruh waktu` | 53 | 0.094643 | dilepaskan=6, dipertahankan=17, dipertimbangkan=30 | 1.346725 |
| `purna waktu` | 202 | 0.360714 | dilepaskan=9, dipertahankan=72, dipertimbangkan=121 | 1.173328 |
| `tetap` | 228 | 0.407143 | dilepaskan=17, dipertahankan=72, dipertimbangkan=139 | 1.239669 |
| `harian lepas` | 32 | 0.057143 | dilepaskan=2, dipertahankan=6, dipertimbangkan=24 | 1.014098 |
| `masa percobaan` | 2 | 0.003571 | dipertimbangkan=2 | 0.000000 |
| `magang` | 6 | 0.010714 | dipertahankan=2, dipertimbangkan=4 | 0.918296 |

- Weighted entropy: `H(Type|S) = (37/560) × 1.097355 + (53/560) × 1.346725 + (202/560) × 1.173328 + (228/560) × 1.239669 + (32/560) × 1.014098 + (2/560) × 0.000000 + (6/560) × 0.918296 = 1.195708`
- Gain: `Gain(S,Type) = 1.210155 - 1.195708 = 0.014447`
- Split info: `SplitInfo(S,Type) = -(37/560) log2(37/560) - (53/560) log2(53/560) - (202/560) log2(202/560) - (228/560) log2(228/560) - (32/560) log2(32/560) - (2/560) log2(2/560) - (6/560) log2(6/560) = 1.974467`
- Gain ratio: `GainRatio(S,Type) = 0.014447 / 1.974467 = 0.007317`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 254 | 0.453571 | dilepaskan=19, dipertahankan=80, dipertimbangkan=155 | 1.239613 |
| `banyak` | 306 | 0.546429 | dilepaskan=16, dipertahankan=102, dipertimbangkan=188 | 1.182714 |

- Weighted entropy: `H(Quota|S) = (254/560) × 1.239613 + (306/560) × 1.182714 = 1.208522`
- Gain: `Gain(S,Quota) = 1.210155 - 1.208522 = 0.001633`
- Split info: `SplitInfo(S,Quota) = -(254/560) log2(254/560) - (306/560) log2(306/560) = 0.993771`
- Gain ratio: `GainRatio(S,Quota) = 0.001633 / 0.993771 = 0.001643`

### Status akhir node

- Label daun: `dipertimbangkan`
- Alasan berhenti: `pruned_to_leaf`
- Catatan: subset ini masih memiliki kandidat split, tetapi subtree diganti menjadi daun saat tahap pruning karena model akhir yang dipakai aplikasi lebih baik dalam estimasi error.

## Node N5

- Tipe node: `leaf`
- Jalur: `Performance = Rendah AND Discipline = Tidak Ada AND Absence = Baik`
- Jumlah data: `515`
- Distribusi kelas: `dilepaskan=55, dipertahankan=185, dipertimbangkan=275`
- Entropy node: `H(S_N5) = -(55/515) log2(55/515) - (185/515) log2(185/515) - (275/515) log2(275/515) = 1.358556`
- Atribut tersedia: `Level`, `Type`, `Quota`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 1.355657 | 0.002899 | 0.789836 | 0.003670 | Tidak |
| `Type` | 1.337536 | 0.021020 | 1.921189 | 0.010941 | Tidak |
| `Quota` | 1.352077 | 0.006479 | 0.999867 | 0.006480 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 393 | 0.763107 | dilepaskan=46, dipertahankan=141, dipertimbangkan=206 | 1.381287 |
| `junior` | 122 | 0.236893 | dilepaskan=9, dipertahankan=44, dipertimbangkan=69 | 1.273094 |

- Weighted entropy: `H(Level|S) = (393/515) × 1.381287 + (122/515) × 1.273094 = 1.355657`
- Gain: `Gain(S,Level) = 1.358556 - 1.355657 = 0.002899`
- Split info: `SplitInfo(S,Level) = -(393/515) log2(393/515) - (122/515) log2(122/515) = 0.789836`
- Gain ratio: `GainRatio(S,Level) = 0.002899 / 0.789836 = 0.003670`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `purna waktu` | 209 | 0.405825 | dilepaskan=21, dipertahankan=84, dipertimbangkan=104 | 1.362675 |
| `tetap` | 201 | 0.390291 | dilepaskan=24, dipertahankan=65, dipertimbangkan=112 | 1.362909 |
| `harian lepas` | 36 | 0.069903 | dilepaskan=1, dipertahankan=14, dipertimbangkan=21 | 1.127102 |
| `kontrak` | 27 | 0.052427 | dilepaskan=1, dipertahankan=10, dipertimbangkan=16 | 1.154173 |
| `paruh waktu` | 33 | 0.064078 | dilepaskan=7, dipertahankan=10, dipertimbangkan=16 | 1.502856 |
| `masa percobaan` | 6 | 0.011650 | dilepaskan=1, dipertahankan=2, dipertimbangkan=3 | 1.459148 |
| `magang` | 3 | 0.005825 | dipertimbangkan=3 | 0.000000 |

- Weighted entropy: `H(Type|S) = (209/515) × 1.362675 + (201/515) × 1.362909 + (36/515) × 1.127102 + (27/515) × 1.154173 + (33/515) × 1.502856 + (6/515) × 1.459148 + (3/515) × 0.000000 = 1.337536`
- Gain: `Gain(S,Type) = 1.358556 - 1.337536 = 0.021020`
- Split info: `SplitInfo(S,Type) = -(209/515) log2(209/515) - (201/515) log2(201/515) - (36/515) log2(36/515) - (27/515) log2(27/515) - (33/515) log2(33/515) - (6/515) log2(6/515) - (3/515) log2(3/515) = 1.921189`
- Gain ratio: `GainRatio(S,Type) = 0.021020 / 1.921189 = 0.010941`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 261 | 0.506796 | dilepaskan=28, dipertahankan=105, dipertimbangkan=128 | 1.378091 |
| `banyak` | 254 | 0.493204 | dilepaskan=27, dipertahankan=80, dipertimbangkan=147 | 1.325346 |

- Weighted entropy: `H(Quota|S) = (261/515) × 1.378091 + (254/515) × 1.325346 = 1.352077`
- Gain: `Gain(S,Quota) = 1.358556 - 1.352077 = 0.006479`
- Split info: `SplitInfo(S,Quota) = -(261/515) log2(261/515) - (254/515) log2(254/515) = 0.999867`
- Gain ratio: `GainRatio(S,Quota) = 0.006479 / 0.999867 = 0.006480`

### Status akhir node

- Label daun: `dipertimbangkan`
- Alasan berhenti: `pruned_to_leaf`
- Catatan: subset ini masih memiliki kandidat split, tetapi subtree diganti menjadi daun saat tahap pruning karena model akhir yang dipakai aplikasi lebih baik dalam estimasi error.

## Node N6

- Tipe node: `decision`
- Jalur: `Performance = Rendah AND Discipline = Ringan`
- Jumlah data: `1650`
- Distribusi kelas: `dilepaskan=1163, dipertahankan=166, dipertimbangkan=321`
- Entropy node: `H(S_N6) = -(1163/1650) log2(1163/1650) - (166/1650) log2(166/1650) - (321/1650) log2(321/1650) = 1.148488`
- Atribut tersedia: `Level`, `Type`, `Quota`, `Absence`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 1.147612 | 0.000875 | 0.792004 | 0.001105 | Tidak |
| `Type` | 1.142633 | 0.005855 | 1.938552 | 0.003020 | Tidak |
| `Quota` | 1.147469 | 0.001019 | 0.999487 | 0.001019 | Tidak |
| `Absence` | 0.438623 | 0.709864 | 1.584000 | 0.448147 | Ya |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 1257 | 0.761818 | dilepaskan=890, dipertahankan=131, dipertimbangkan=236 | 1.145728 |
| `junior` | 393 | 0.238182 | dilepaskan=273, dipertahankan=35, dipertimbangkan=85 | 1.153638 |

- Weighted entropy: `H(Level|S) = (1257/1650) × 1.145728 + (393/1650) × 1.153638 = 1.147612`
- Gain: `Gain(S,Level) = 1.148488 - 1.147612 = 0.000875`
- Split info: `SplitInfo(S,Level) = -(1257/1650) log2(1257/1650) - (393/1650) log2(393/1650) = 0.792004`
- Gain ratio: `GainRatio(S,Level) = 0.000875 / 0.792004 = 0.001105`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `purna waktu` | 646 | 0.391515 | dilepaskan=460, dipertahankan=64, dipertimbangkan=122 | 1.133416 |
| `magang` | 18 | 0.010909 | dilepaskan=15, dipertahankan=1, dipertimbangkan=2 | 0.803072 |
| `tetap` | 661 | 0.400606 | dilepaskan=459, dipertahankan=72, dipertimbangkan=130 | 1.175191 |
| `paruh waktu` | 106 | 0.064242 | dilepaskan=67, dipertahankan=12, dipertimbangkan=27 | 1.276699 |
| `harian lepas` | 102 | 0.061818 | dilepaskan=77, dipertahankan=6, dipertimbangkan=19 | 0.998279 |
| `kontrak` | 104 | 0.063030 | dilepaskan=77, dipertahankan=11, dipertimbangkan=16 | 1.079321 |
| `masa percobaan` | 13 | 0.007879 | dilepaskan=8, dipertimbangkan=5 | 0.961237 |

- Weighted entropy: `H(Type|S) = (646/1650) × 1.133416 + (18/1650) × 0.803072 + (661/1650) × 1.175191 + (106/1650) × 1.276699 + (102/1650) × 0.998279 + (104/1650) × 1.079321 + (13/1650) × 0.961237 = 1.142633`
- Gain: `Gain(S,Type) = 1.148488 - 1.142633 = 0.005855`
- Split info: `SplitInfo(S,Type) = -(646/1650) log2(646/1650) - (18/1650) log2(18/1650) - (661/1650) log2(661/1650) - (106/1650) log2(106/1650) - (102/1650) log2(102/1650) - (104/1650) log2(104/1650) - (13/1650) log2(13/1650) = 1.938552`
- Gain ratio: `GainRatio(S,Type) = 0.005855 / 1.938552 = 0.003020`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `banyak` | 803 | 0.486667 | dilepaskan=568, dipertahankan=88, dipertimbangkan=147 | 1.151326 |
| `kurang` | 847 | 0.513333 | dilepaskan=595, dipertahankan=78, dipertimbangkan=174 | 1.143813 |

- Weighted entropy: `H(Quota|S) = (803/1650) × 1.151326 + (847/1650) × 1.143813 = 1.147469`
- Gain: `Gain(S,Quota) = 1.148488 - 1.147469 = 0.001019`
- Split info: `SplitInfo(S,Quota) = -(803/1650) log2(803/1650) - (847/1650) log2(847/1650) = 0.999487`
- Gain ratio: `GainRatio(S,Quota) = 0.001019 / 0.999487 = 0.001019`

#### Atribut `Absence`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `Cukup` | 576 | 0.349091 | dilepaskan=576 | 0.000000 |
| `Kurang` | 527 | 0.319394 | dilepaskan=527 | 0.000000 |
| `Baik` | 547 | 0.331515 | dilepaskan=60, dipertahankan=166, dipertimbangkan=321 | 1.323087 |

- Weighted entropy: `H(Absence|S) = (576/1650) × 0.000000 + (527/1650) × 0.000000 + (547/1650) × 1.323087 = 0.438623`
- Gain: `Gain(S,Absence) = 1.148488 - 0.438623 = 0.709864`
- Split info: `SplitInfo(S,Absence) = -(576/1650) log2(576/1650) - (527/1650) log2(527/1650) - (547/1650) log2(547/1650) = 1.584000`
- Gain ratio: `GainRatio(S,Absence) = 0.709864 / 1.584000 = 0.448147`

### Keputusan split

- Atribut terpilih: `Absence`
- Gain model final: `0.709864`
- Gain ratio model final: `0.448147`
- Split info model final: `1.584000`

## Node N7

- Tipe node: `leaf`
- Jalur: `Performance = Rendah AND Discipline = Ringan AND Absence = Cukup`
- Jumlah data: `576`
- Distribusi kelas: `dilepaskan=576`
- Entropy node: `H(S_N7) = -(576/576) log2(576/576) = 0.000000`
- Atribut tersedia: `Level`, `Type`, `Quota`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 0.000000 | 0.000000 | 0.819429 | 0.000000 | Tidak |
| `Type` | 0.000000 | 0.000000 | 1.965070 | 0.000000 | Tidak |
| `Quota` | 0.000000 | 0.000000 | 0.999783 | 0.000000 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 429 | 0.744792 | dilepaskan=429 | 0.000000 |
| `junior` | 147 | 0.255208 | dilepaskan=147 | 0.000000 |

- Weighted entropy: `H(Level|S) = (429/576) × 0.000000 + (147/576) × 0.000000 = 0.000000`
- Gain: `Gain(S,Level) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Level) = -(429/576) log2(429/576) - (147/576) log2(147/576) = 0.819429`
- Gain ratio: `GainRatio(S,Level) = 0.000000 / 0.819429 = 0.000000`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `purna waktu` | 224 | 0.388889 | dilepaskan=224 | 0.000000 |
| `magang` | 7 | 0.012153 | dilepaskan=7 | 0.000000 |
| `tetap` | 226 | 0.392361 | dilepaskan=226 | 0.000000 |
| `kontrak` | 41 | 0.071181 | dilepaskan=41 | 0.000000 |
| `paruh waktu` | 42 | 0.072917 | dilepaskan=42 | 0.000000 |
| `harian lepas` | 32 | 0.055556 | dilepaskan=32 | 0.000000 |
| `masa percobaan` | 4 | 0.006944 | dilepaskan=4 | 0.000000 |

- Weighted entropy: `H(Type|S) = (224/576) × 0.000000 + (7/576) × 0.000000 + (226/576) × 0.000000 + (41/576) × 0.000000 + (42/576) × 0.000000 + (32/576) × 0.000000 + (4/576) × 0.000000 = 0.000000`
- Gain: `Gain(S,Type) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Type) = -(224/576) log2(224/576) - (7/576) log2(7/576) - (226/576) log2(226/576) - (41/576) log2(41/576) - (42/576) log2(42/576) - (32/576) log2(32/576) - (4/576) log2(4/576) = 1.965070`
- Gain ratio: `GainRatio(S,Type) = 0.000000 / 1.965070 = 0.000000`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `banyak` | 283 | 0.491319 | dilepaskan=283 | 0.000000 |
| `kurang` | 293 | 0.508681 | dilepaskan=293 | 0.000000 |

- Weighted entropy: `H(Quota|S) = (283/576) × 0.000000 + (293/576) × 0.000000 = 0.000000`
- Gain: `Gain(S,Quota) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Quota) = -(283/576) log2(283/576) - (293/576) log2(293/576) = 0.999783`
- Gain ratio: `GainRatio(S,Quota) = 0.000000 / 0.999783 = 0.000000`

### Status akhir node

- Label daun: `dilepaskan`
- Alasan berhenti: `pure_node`
- Catatan: node sudah murni, sehingga entropy = 0 dan tidak perlu split lanjutan.

## Node N8

- Tipe node: `leaf`
- Jalur: `Performance = Rendah AND Discipline = Ringan AND Absence = Kurang`
- Jumlah data: `527`
- Distribusi kelas: `dilepaskan=527`
- Entropy node: `H(S_N8) = -(527/527) log2(527/527) = 0.000000`
- Atribut tersedia: `Level`, `Type`, `Quota`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 0.000000 | 0.000000 | 0.763823 | 0.000000 | Tidak |
| `Type` | 0.000000 | 0.000000 | 1.926358 | 0.000000 | Tidak |
| `Quota` | 0.000000 | 0.000000 | 0.999935 | 0.000000 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 410 | 0.777989 | dilepaskan=410 | 0.000000 |
| `junior` | 117 | 0.222011 | dilepaskan=117 | 0.000000 |

- Weighted entropy: `H(Level|S) = (410/527) × 0.000000 + (117/527) × 0.000000 = 0.000000`
- Gain: `Gain(S,Level) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Level) = -(410/527) log2(410/527) - (117/527) log2(117/527) = 0.763823`
- Gain ratio: `GainRatio(S,Level) = 0.000000 / 0.763823 = 0.000000`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `purna waktu` | 213 | 0.404175 | dilepaskan=213 | 0.000000 |
| `tetap` | 206 | 0.390892 | dilepaskan=206 | 0.000000 |
| `paruh waktu` | 24 | 0.045541 | dilepaskan=24 | 0.000000 |
| `harian lepas` | 42 | 0.079696 | dilepaskan=42 | 0.000000 |
| `kontrak` | 31 | 0.058824 | dilepaskan=31 | 0.000000 |
| `magang` | 8 | 0.015180 | dilepaskan=8 | 0.000000 |
| `masa percobaan` | 3 | 0.005693 | dilepaskan=3 | 0.000000 |

- Weighted entropy: `H(Type|S) = (213/527) × 0.000000 + (206/527) × 0.000000 + (24/527) × 0.000000 + (42/527) × 0.000000 + (31/527) × 0.000000 + (8/527) × 0.000000 + (3/527) × 0.000000 = 0.000000`
- Gain: `Gain(S,Type) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Type) = -(213/527) log2(213/527) - (206/527) log2(206/527) - (24/527) log2(24/527) - (42/527) log2(42/527) - (31/527) log2(31/527) - (8/527) log2(8/527) - (3/527) log2(3/527) = 1.926358`
- Gain ratio: `GainRatio(S,Type) = 0.000000 / 1.926358 = 0.000000`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 266 | 0.504744 | dilepaskan=266 | 0.000000 |
| `banyak` | 261 | 0.495256 | dilepaskan=261 | 0.000000 |

- Weighted entropy: `H(Quota|S) = (266/527) × 0.000000 + (261/527) × 0.000000 = 0.000000`
- Gain: `Gain(S,Quota) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Quota) = -(266/527) log2(266/527) - (261/527) log2(261/527) = 0.999935`
- Gain ratio: `GainRatio(S,Quota) = 0.000000 / 0.999935 = 0.000000`

### Status akhir node

- Label daun: `dilepaskan`
- Alasan berhenti: `pure_node`
- Catatan: node sudah murni, sehingga entropy = 0 dan tidak perlu split lanjutan.

## Node N9

- Tipe node: `leaf`
- Jalur: `Performance = Rendah AND Discipline = Ringan AND Absence = Baik`
- Jumlah data: `547`
- Distribusi kelas: `dilepaskan=60, dipertahankan=166, dipertimbangkan=321`
- Entropy node: `H(S_N9) = -(60/547) log2(60/547) - (166/547) log2(166/547) - (321/547) log2(321/547) = 1.323087`
- Atribut tersedia: `Level`, `Type`, `Quota`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 1.316812 | 0.006275 | 0.788040 | 0.007962 | Tidak |
| `Type` | 1.307125 | 0.015962 | 1.903873 | 0.008384 | Tidak |
| `Quota` | 1.318135 | 0.004951 | 0.997972 | 0.004961 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `junior` | 129 | 0.235832 | dilepaskan=9, dipertahankan=35, dipertimbangkan=85 | 1.175162 |
| `senior` | 418 | 0.764168 | dilepaskan=51, dipertahankan=131, dipertimbangkan=236 | 1.360527 |

- Weighted entropy: `H(Level|S) = (129/547) × 1.175162 + (418/547) × 1.360527 = 1.316812`
- Gain: `Gain(S,Level) = 1.323087 - 1.316812 = 0.006275`
- Split info: `SplitInfo(S,Level) = -(129/547) log2(129/547) - (418/547) log2(418/547) = 0.788040`
- Gain ratio: `GainRatio(S,Level) = 0.006275 / 0.788040 = 0.007962`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `paruh waktu` | 40 | 0.073126 | dilepaskan=1, dipertahankan=12, dipertimbangkan=27 | 1.036890 |
| `tetap` | 229 | 0.418647 | dilepaskan=27, dipertahankan=72, dipertimbangkan=130 | 1.352198 |
| `purna waktu` | 209 | 0.382084 | dilepaskan=23, dipertahankan=64, dipertimbangkan=122 | 1.326537 |
| `kontrak` | 32 | 0.058501 | dilepaskan=5, dipertahankan=11, dipertimbangkan=16 | 1.448019 |
| `harian lepas` | 28 | 0.051188 | dilepaskan=3, dipertahankan=6, dipertimbangkan=19 | 1.201095 |
| `masa percobaan` | 6 | 0.010969 | dilepaskan=1, dipertimbangkan=5 | 0.650022 |
| `magang` | 3 | 0.005484 | dipertahankan=1, dipertimbangkan=2 | 0.918296 |

- Weighted entropy: `H(Type|S) = (40/547) × 1.036890 + (229/547) × 1.352198 + (209/547) × 1.326537 + (32/547) × 1.448019 + (28/547) × 1.201095 + (6/547) × 0.650022 + (3/547) × 0.918296 = 1.307125`
- Gain: `Gain(S,Type) = 1.323087 - 1.307125 = 0.015962`
- Split info: `SplitInfo(S,Type) = -(40/547) log2(40/547) - (229/547) log2(229/547) - (209/547) log2(209/547) - (32/547) log2(32/547) - (28/547) log2(28/547) - (6/547) log2(6/547) - (3/547) log2(3/547) = 1.903873`
- Gain ratio: `GainRatio(S,Type) = 0.015962 / 1.903873 = 0.008384`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 288 | 0.526508 | dilepaskan=36, dipertahankan=78, dipertimbangkan=174 | 1.324610 |
| `banyak` | 259 | 0.473492 | dilepaskan=24, dipertahankan=88, dipertimbangkan=147 | 1.310936 |

- Weighted entropy: `H(Quota|S) = (288/547) × 1.324610 + (259/547) × 1.310936 = 1.318135`
- Gain: `Gain(S,Quota) = 1.323087 - 1.318135 = 0.004951`
- Split info: `SplitInfo(S,Quota) = -(288/547) log2(288/547) - (259/547) log2(259/547) = 0.997972`
- Gain ratio: `GainRatio(S,Quota) = 0.004951 / 0.997972 = 0.004961`

### Status akhir node

- Label daun: `dipertimbangkan`
- Alasan berhenti: `pruned_to_leaf`
- Catatan: subset ini masih memiliki kandidat split, tetapi subtree diganti menjadi daun saat tahap pruning karena model akhir yang dipakai aplikasi lebih baik dalam estimasi error.

## Node N10

- Tipe node: `leaf`
- Jalur: `Performance = Rendah AND Discipline = Sedang`
- Jumlah data: `1665`
- Distribusi kelas: `dilepaskan=1665`
- Entropy node: `H(S_N10) = -(1665/1665) log2(1665/1665) = 0.000000`
- Atribut tersedia: `Level`, `Type`, `Quota`, `Absence`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 0.000000 | 0.000000 | 0.773853 | 0.000000 | Tidak |
| `Type` | 0.000000 | 0.000000 | 1.870043 | 0.000000 | Tidak |
| `Quota` | 0.000000 | 0.000000 | 0.999837 | 0.000000 | Tidak |
| `Absence` | 0.000000 | 0.000000 | 1.583866 | 0.000000 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 1286 | 0.772372 | dilepaskan=1286 | 0.000000 |
| `junior` | 379 | 0.227628 | dilepaskan=379 | 0.000000 |

- Weighted entropy: `H(Level|S) = (1286/1665) × 0.000000 + (379/1665) × 0.000000 = 0.000000`
- Gain: `Gain(S,Level) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Level) = -(1286/1665) log2(1286/1665) - (379/1665) log2(379/1665) = 0.773853`
- Gain ratio: `GainRatio(S,Level) = 0.000000 / 0.773853 = 0.000000`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `tetap` | 687 | 0.412613 | dilepaskan=687 | 0.000000 |
| `kontrak` | 92 | 0.055255 | dilepaskan=92 | 0.000000 |
| `purna waktu` | 669 | 0.401802 | dilepaskan=669 | 0.000000 |
| `paruh waktu` | 96 | 0.057658 | dilepaskan=96 | 0.000000 |
| `harian lepas` | 94 | 0.056456 | dilepaskan=94 | 0.000000 |
| `magang` | 11 | 0.006607 | dilepaskan=11 | 0.000000 |
| `masa percobaan` | 16 | 0.009610 | dilepaskan=16 | 0.000000 |

- Weighted entropy: `H(Type|S) = (687/1665) × 0.000000 + (92/1665) × 0.000000 + (669/1665) × 0.000000 + (96/1665) × 0.000000 + (94/1665) × 0.000000 + (11/1665) × 0.000000 + (16/1665) × 0.000000 = 0.000000`
- Gain: `Gain(S,Type) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Type) = -(687/1665) log2(687/1665) - (92/1665) log2(92/1665) - (669/1665) log2(669/1665) - (96/1665) log2(96/1665) - (94/1665) log2(94/1665) - (11/1665) log2(11/1665) - (16/1665) log2(16/1665) = 1.870043`
- Gain ratio: `GainRatio(S,Type) = 0.000000 / 1.870043 = 0.000000`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 820 | 0.492492 | dilepaskan=820 | 0.000000 |
| `banyak` | 845 | 0.507508 | dilepaskan=845 | 0.000000 |

- Weighted entropy: `H(Quota|S) = (820/1665) × 0.000000 + (845/1665) × 0.000000 = 0.000000`
- Gain: `Gain(S,Quota) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Quota) = -(820/1665) log2(820/1665) - (845/1665) log2(845/1665) = 0.999837`
- Gain ratio: `GainRatio(S,Quota) = 0.000000 / 0.999837 = 0.000000`

#### Atribut `Absence`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `Kurang` | 554 | 0.332733 | dilepaskan=554 | 0.000000 |
| `Baik` | 582 | 0.349550 | dilepaskan=582 | 0.000000 |
| `Cukup` | 529 | 0.317718 | dilepaskan=529 | 0.000000 |

- Weighted entropy: `H(Absence|S) = (554/1665) × 0.000000 + (582/1665) × 0.000000 + (529/1665) × 0.000000 = 0.000000`
- Gain: `Gain(S,Absence) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Absence) = -(554/1665) log2(554/1665) - (582/1665) log2(582/1665) - (529/1665) log2(529/1665) = 1.583866`
- Gain ratio: `GainRatio(S,Absence) = 0.000000 / 1.583866 = 0.000000`

### Status akhir node

- Label daun: `dilepaskan`
- Alasan berhenti: `pure_node`
- Catatan: node sudah murni, sehingga entropy = 0 dan tidak perlu split lanjutan.

## Node N11

- Tipe node: `leaf`
- Jalur: `Performance = Rendah AND Discipline = Berat`
- Jumlah data: `1679`
- Distribusi kelas: `dilepaskan=1679`
- Entropy node: `H(S_N11) = -(1679/1679) log2(1679/1679) = 0.000000`
- Atribut tersedia: `Level`, `Type`, `Quota`, `Absence`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 0.000000 | 0.000000 | 0.780938 | 0.000000 | Tidak |
| `Type` | 0.000000 | 0.000000 | 1.944821 | 0.000000 | Tidak |
| `Quota` | 0.000000 | 0.000000 | 0.999482 | 0.000000 | Tidak |
| `Absence` | 0.000000 | 0.000000 | 1.584728 | 0.000000 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 1290 | 0.768314 | dilepaskan=1290 | 0.000000 |
| `junior` | 389 | 0.231686 | dilepaskan=389 | 0.000000 |

- Weighted entropy: `H(Level|S) = (1290/1679) × 0.000000 + (389/1679) × 0.000000 = 0.000000`
- Gain: `Gain(S,Level) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Level) = -(1290/1679) log2(1290/1679) - (389/1679) log2(389/1679) = 0.780938`
- Gain ratio: `GainRatio(S,Level) = 0.000000 / 0.780938 = 0.000000`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `purna waktu` | 658 | 0.391900 | dilepaskan=658 | 0.000000 |
| `tetap` | 658 | 0.391900 | dilepaskan=658 | 0.000000 |
| `kontrak` | 120 | 0.071471 | dilepaskan=120 | 0.000000 |
| `harian lepas` | 112 | 0.066706 | dilepaskan=112 | 0.000000 |
| `paruh waktu` | 108 | 0.064324 | dilepaskan=108 | 0.000000 |
| `magang` | 13 | 0.007743 | dilepaskan=13 | 0.000000 |
| `masa percobaan` | 10 | 0.005956 | dilepaskan=10 | 0.000000 |

- Weighted entropy: `H(Type|S) = (658/1679) × 0.000000 + (658/1679) × 0.000000 + (120/1679) × 0.000000 + (112/1679) × 0.000000 + (108/1679) × 0.000000 + (13/1679) × 0.000000 + (10/1679) × 0.000000 = 0.000000`
- Gain: `Gain(S,Type) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Type) = -(658/1679) log2(658/1679) - (658/1679) log2(658/1679) - (120/1679) log2(120/1679) - (112/1679) log2(112/1679) - (108/1679) log2(108/1679) - (13/1679) log2(13/1679) - (10/1679) log2(10/1679) = 1.944821`
- Gain ratio: `GainRatio(S,Type) = 0.000000 / 1.944821 = 0.000000`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 862 | 0.513401 | dilepaskan=862 | 0.000000 |
| `banyak` | 817 | 0.486599 | dilepaskan=817 | 0.000000 |

- Weighted entropy: `H(Quota|S) = (862/1679) × 0.000000 + (817/1679) × 0.000000 = 0.000000`
- Gain: `Gain(S,Quota) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Quota) = -(862/1679) log2(862/1679) - (817/1679) log2(817/1679) = 0.999482`
- Gain ratio: `GainRatio(S,Quota) = 0.000000 / 0.999482 = 0.000000`

#### Atribut `Absence`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `Cukup` | 546 | 0.325194 | dilepaskan=546 | 0.000000 |
| `Baik` | 563 | 0.335319 | dilepaskan=563 | 0.000000 |
| `Kurang` | 570 | 0.339488 | dilepaskan=570 | 0.000000 |

- Weighted entropy: `H(Absence|S) = (546/1679) × 0.000000 + (563/1679) × 0.000000 + (570/1679) × 0.000000 = 0.000000`
- Gain: `Gain(S,Absence) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Absence) = -(546/1679) log2(546/1679) - (563/1679) log2(563/1679) - (570/1679) log2(570/1679) = 1.584728`
- Gain ratio: `GainRatio(S,Absence) = 0.000000 / 1.584728 = 0.000000`

### Status akhir node

- Label daun: `dilepaskan`
- Alasan berhenti: `pure_node`
- Catatan: node sudah murni, sehingga entropy = 0 dan tidak perlu split lanjutan.

## Node N12

- Tipe node: `decision`
- Jalur: `Performance = Sedang`
- Jumlah data: `6666`
- Distribusi kelas: `dilepaskan=2933, dipertahankan=2385, dipertimbangkan=1348`
- Entropy node: `H(S_N12) = -(2933/6666) log2(2933/6666) - (2385/6666) log2(2385/6666) - (1348/6666) log2(1348/6666) = 1.518005`
- Atribut tersedia: `Level`, `Type`, `Quota`, `Absence`, `Discipline`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 1.517849 | 0.000156 | 0.777441 | 0.000200 | Tidak |
| `Type` | 1.516524 | 0.001481 | 1.914786 | 0.000773 | Tidak |
| `Quota` | 1.517752 | 0.000253 | 0.999938 | 0.000253 | Tidak |
| `Absence` | 1.309409 | 0.208596 | 1.584908 | 0.131614 | Tidak |
| `Discipline` | 0.989045 | 0.528959 | 1.999508 | 0.264545 | Ya |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 5135 | 0.770327 | dilepaskan=2261, dipertahankan=1851, dipertimbangkan=1023 | 1.515394 |
| `junior` | 1531 | 0.229673 | dilepaskan=672, dipertahankan=534, dipertimbangkan=325 | 1.526081 |

- Weighted entropy: `H(Level|S) = (5135/6666) × 1.515394 + (1531/6666) × 1.526081 = 1.517849`
- Gain: `Gain(S,Level) = 1.518005 - 1.517849 = 0.000156`
- Split info: `SplitInfo(S,Level) = -(5135/6666) log2(5135/6666) - (1531/6666) log2(1531/6666) = 0.777441`
- Gain ratio: `GainRatio(S,Level) = 0.000156 / 0.777441 = 0.000200`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `purna waktu` | 2685 | 0.402790 | dilepaskan=1196, dipertahankan=952, dipertimbangkan=537 | 1.514466 |
| `tetap` | 2618 | 0.392739 | dilepaskan=1162, dipertahankan=946, dipertimbangkan=510 | 1.510502 |
| `paruh waktu` | 436 | 0.065407 | dilepaskan=182, dipertahankan=164, dipertimbangkan=90 | 1.526616 |
| `harian lepas` | 379 | 0.056856 | dilepaskan=154, dipertahankan=126, dipertimbangkan=99 | 1.562021 |
| `kontrak` | 455 | 0.068257 | dilepaskan=198, dipertahankan=168, dipertimbangkan=89 | 1.513542 |
| `masa percobaan` | 47 | 0.007051 | dilepaskan=24, dipertahankan=12, dipertimbangkan=11 | 1.488368 |
| `magang` | 46 | 0.006901 | dilepaskan=17, dipertahankan=17, dipertimbangkan=12 | 1.567186 |

- Weighted entropy: `H(Type|S) = (2685/6666) × 1.514466 + (2618/6666) × 1.510502 + (436/6666) × 1.526616 + (379/6666) × 1.562021 + (455/6666) × 1.513542 + (47/6666) × 1.488368 + (46/6666) × 1.567186 = 1.516524`
- Gain: `Gain(S,Type) = 1.518005 - 1.516524 = 0.001481`
- Split info: `SplitInfo(S,Type) = -(2685/6666) log2(2685/6666) - (2618/6666) log2(2618/6666) - (436/6666) log2(436/6666) - (379/6666) log2(379/6666) - (455/6666) log2(455/6666) - (47/6666) log2(47/6666) - (46/6666) log2(46/6666) = 1.914786`
- Gain ratio: `GainRatio(S,Type) = 0.001481 / 1.914786 = 0.000773`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 3364 | 0.504650 | dilepaskan=1450, dipertahankan=1228, dipertimbangkan=686 | 1.521832 |
| `banyak` | 3302 | 0.495350 | dilepaskan=1483, dipertahankan=1157, dipertimbangkan=662 | 1.513595 |

- Weighted entropy: `H(Quota|S) = (3364/6666) × 1.521832 + (3302/6666) × 1.513595 = 1.517752`
- Gain: `Gain(S,Quota) = 1.518005 - 1.517752 = 0.000253`
- Split info: `SplitInfo(S,Quota) = -(3364/6666) log2(3364/6666) - (3302/6666) log2(3302/6666) = 0.999938`
- Gain ratio: `GainRatio(S,Quota) = 0.000253 / 0.999938 = 0.000253`

#### Atribut `Absence`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `Cukup` | 2242 | 0.336334 | dilepaskan=640, dipertahankan=906, dipertimbangkan=696 | 1.568441 |
| `Kurang` | 2228 | 0.334233 | dilepaskan=1708, dipertahankan=181, dipertimbangkan=339 | 1.001481 |
| `Baik` | 2196 | 0.329433 | dilepaskan=585, dipertahankan=1298, dipertimbangkan=313 | 1.357365 |

- Weighted entropy: `H(Absence|S) = (2242/6666) × 1.568441 + (2228/6666) × 1.001481 + (2196/6666) × 1.357365 = 1.309409`
- Gain: `Gain(S,Absence) = 1.518005 - 1.309409 = 0.208596`
- Split info: `SplitInfo(S,Absence) = -(2242/6666) log2(2242/6666) - (2228/6666) log2(2228/6666) - (2196/6666) log2(2196/6666) = 1.584908`
- Gain ratio: `GainRatio(S,Absence) = 0.208596 / 1.584908 = 0.131614`

#### Atribut `Discipline`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `Berat` | 1629 | 0.244374 | dilepaskan=1629 | 0.000000 |
| `Sedang` | 1625 | 0.243774 | dilepaskan=623, dipertahankan=331, dipertimbangkan=671 | 1.524769 |
| `Ringan` | 1680 | 0.252025 | dilepaskan=628, dipertahankan=714, dipertimbangkan=338 | 1.520744 |
| `Tidak Ada` | 1732 | 0.259826 | dilepaskan=53, dipertahankan=1340, dipertimbangkan=339 | 0.900910 |

- Weighted entropy: `H(Discipline|S) = (1629/6666) × 0.000000 + (1625/6666) × 1.524769 + (1680/6666) × 1.520744 + (1732/6666) × 0.900910 = 0.989045`
- Gain: `Gain(S,Discipline) = 1.518005 - 0.989045 = 0.528959`
- Split info: `SplitInfo(S,Discipline) = -(1629/6666) log2(1629/6666) - (1625/6666) log2(1625/6666) - (1680/6666) log2(1680/6666) - (1732/6666) log2(1732/6666) = 1.999508`
- Gain ratio: `GainRatio(S,Discipline) = 0.528959 / 1.999508 = 0.264545`

### Keputusan split

- Atribut terpilih: `Discipline`
- Gain model final: `0.528959`
- Gain ratio model final: `0.264545`
- Split info model final: `1.999508`

## Node N13

- Tipe node: `leaf`
- Jalur: `Performance = Sedang AND Discipline = Berat`
- Jumlah data: `1629`
- Distribusi kelas: `dilepaskan=1629`
- Entropy node: `H(S_N13) = -(1629/1629) log2(1629/1629) = 0.000000`
- Atribut tersedia: `Level`, `Type`, `Quota`, `Absence`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 0.000000 | 0.000000 | 0.796100 | 0.000000 | Tidak |
| `Type` | 0.000000 | 0.000000 | 1.892689 | 0.000000 | Tidak |
| `Quota` | 0.000000 | 0.000000 | 0.999704 | 0.000000 | Tidak |
| `Absence` | 0.000000 | 0.000000 | 1.584844 | 0.000000 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 1237 | 0.759362 | dilepaskan=1237 | 0.000000 |
| `junior` | 392 | 0.240638 | dilepaskan=392 | 0.000000 |

- Weighted entropy: `H(Level|S) = (1237/1629) × 0.000000 + (392/1629) × 0.000000 = 0.000000`
- Gain: `Gain(S,Level) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Level) = -(1237/1629) log2(1237/1629) - (392/1629) log2(392/1629) = 0.796100`
- Gain ratio: `GainRatio(S,Level) = 0.000000 / 0.796100 = 0.000000`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `purna waktu` | 660 | 0.405157 | dilepaskan=660 | 0.000000 |
| `tetap` | 648 | 0.397790 | dilepaskan=648 | 0.000000 |
| `kontrak` | 109 | 0.066912 | dilepaskan=109 | 0.000000 |
| `paruh waktu` | 104 | 0.063843 | dilepaskan=104 | 0.000000 |
| `harian lepas` | 86 | 0.052793 | dilepaskan=86 | 0.000000 |
| `magang` | 9 | 0.005525 | dilepaskan=9 | 0.000000 |
| `masa percobaan` | 13 | 0.007980 | dilepaskan=13 | 0.000000 |

- Weighted entropy: `H(Type|S) = (660/1629) × 0.000000 + (648/1629) × 0.000000 + (109/1629) × 0.000000 + (104/1629) × 0.000000 + (86/1629) × 0.000000 + (9/1629) × 0.000000 + (13/1629) × 0.000000 = 0.000000`
- Gain: `Gain(S,Type) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Type) = -(660/1629) log2(660/1629) - (648/1629) log2(648/1629) - (109/1629) log2(109/1629) - (104/1629) log2(104/1629) - (86/1629) log2(86/1629) - (9/1629) log2(9/1629) - (13/1629) log2(13/1629) = 1.892689`
- Gain ratio: `GainRatio(S,Type) = 0.000000 / 1.892689 = 0.000000`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 798 | 0.489871 | dilepaskan=798 | 0.000000 |
| `banyak` | 831 | 0.510129 | dilepaskan=831 | 0.000000 |

- Weighted entropy: `H(Quota|S) = (798/1629) × 0.000000 + (831/1629) × 0.000000 = 0.000000`
- Gain: `Gain(S,Quota) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Quota) = -(798/1629) log2(798/1629) - (831/1629) log2(831/1629) = 0.999704`
- Gain ratio: `GainRatio(S,Quota) = 0.000000 / 0.999704 = 0.000000`

#### Atribut `Absence`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `Cukup` | 542 | 0.332719 | dilepaskan=542 | 0.000000 |
| `Kurang` | 552 | 0.338858 | dilepaskan=552 | 0.000000 |
| `Baik` | 535 | 0.328422 | dilepaskan=535 | 0.000000 |

- Weighted entropy: `H(Absence|S) = (542/1629) × 0.000000 + (552/1629) × 0.000000 + (535/1629) × 0.000000 = 0.000000`
- Gain: `Gain(S,Absence) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Absence) = -(542/1629) log2(542/1629) - (552/1629) log2(552/1629) - (535/1629) log2(535/1629) = 1.584844`
- Gain ratio: `GainRatio(S,Absence) = 0.000000 / 1.584844 = 0.000000`

### Status akhir node

- Label daun: `dilepaskan`
- Alasan berhenti: `pure_node`
- Catatan: node sudah murni, sehingga entropy = 0 dan tidak perlu split lanjutan.

## Node N14

- Tipe node: `decision`
- Jalur: `Performance = Sedang AND Discipline = Sedang`
- Jumlah data: `1625`
- Distribusi kelas: `dilepaskan=623, dipertahankan=331, dipertimbangkan=671`
- Entropy node: `H(S_N14) = -(623/1625) log2(623/1625) - (331/1625) log2(331/1625) - (671/1625) log2(671/1625) = 1.524769`
- Atribut tersedia: `Level`, `Type`, `Quota`, `Absence`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 1.524679 | 0.000090 | 0.785708 | 0.000114 | Tidak |
| `Type` | 1.515413 | 0.009356 | 1.904273 | 0.004913 | Tidak |
| `Quota` | 1.524613 | 0.000156 | 0.999737 | 0.000156 | Tidak |
| `Absence` | 0.845587 | 0.679182 | 1.584454 | 0.428654 | Ya |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 1244 | 0.765538 | dilepaskan=480, dipertahankan=254, dipertimbangkan=510 | 1.525503 |
| `junior` | 381 | 0.234462 | dilepaskan=143, dipertahankan=77, dipertimbangkan=161 | 1.521989 |

- Weighted entropy: `H(Level|S) = (1244/1625) × 1.525503 + (381/1625) × 1.521989 = 1.524679`
- Gain: `Gain(S,Level) = 1.524769 - 1.524679 = 0.000090`
- Split info: `SplitInfo(S,Level) = -(1244/1625) log2(1244/1625) - (381/1625) log2(381/1625) = 0.785708`
- Gain ratio: `GainRatio(S,Level) = 0.000090 / 0.785708 = 0.000114`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `purna waktu` | 671 | 0.412923 | dilepaskan=258, dipertahankan=133, dipertimbangkan=280 | 1.519158 |
| `tetap` | 631 | 0.388308 | dilepaskan=246, dipertahankan=136, dipertimbangkan=249 | 1.536371 |
| `harian lepas` | 99 | 0.060923 | dilepaskan=39, dipertahankan=10, dipertimbangkan=50 | 1.361248 |
| `paruh waktu` | 99 | 0.060923 | dilepaskan=31, dipertahankan=26, dipertimbangkan=42 | 1.555934 |
| `kontrak` | 100 | 0.061538 | dilepaskan=37, dipertahankan=24, dipertimbangkan=39 | 1.554661 |
| `masa percobaan` | 12 | 0.007385 | dilepaskan=8, dipertimbangkan=4 | 0.918296 |
| `magang` | 13 | 0.008000 | dilepaskan=4, dipertahankan=2, dipertimbangkan=7 | 1.419556 |

- Weighted entropy: `H(Type|S) = (671/1625) × 1.519158 + (631/1625) × 1.536371 + (99/1625) × 1.361248 + (99/1625) × 1.555934 + (100/1625) × 1.554661 + (12/1625) × 0.918296 + (13/1625) × 1.419556 = 1.515413`
- Gain: `Gain(S,Type) = 1.524769 - 1.515413 = 0.009356`
- Split info: `SplitInfo(S,Type) = -(671/1625) log2(671/1625) - (631/1625) log2(631/1625) - (99/1625) log2(99/1625) - (99/1625) log2(99/1625) - (100/1625) log2(100/1625) - (12/1625) log2(12/1625) - (13/1625) log2(13/1625) = 1.904273`
- Gain ratio: `GainRatio(S,Type) = 0.009356 / 1.904273 = 0.004913`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 797 | 0.490462 | dilepaskan=311, dipertahankan=159, dipertimbangkan=327 | 1.521062 |
| `banyak` | 828 | 0.509538 | dilepaskan=312, dipertahankan=172, dipertimbangkan=344 | 1.528030 |

- Weighted entropy: `H(Quota|S) = (797/1625) × 1.521062 + (828/1625) × 1.528030 = 1.524613`
- Gain: `Gain(S,Quota) = 1.524769 - 1.524613 = 0.000156`
- Split info: `SplitInfo(S,Quota) = -(797/1625) log2(797/1625) - (828/1625) log2(828/1625) = 0.999737`
- Gain ratio: `GainRatio(S,Quota) = 0.000156 / 0.999737 = 0.000156`

#### Atribut `Absence`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `Cukup` | 562 | 0.345846 | dilepaskan=43, dipertahankan=161, dipertimbangkan=358 | 1.214830 |
| `Kurang` | 530 | 0.326154 | dilepaskan=530 | 0.000000 |
| `Baik` | 533 | 0.328000 | dilepaskan=50, dipertahankan=170, dipertimbangkan=313 | 1.297081 |

- Weighted entropy: `H(Absence|S) = (562/1625) × 1.214830 + (530/1625) × 0.000000 + (533/1625) × 1.297081 = 0.845587`
- Gain: `Gain(S,Absence) = 1.524769 - 0.845587 = 0.679182`
- Split info: `SplitInfo(S,Absence) = -(562/1625) log2(562/1625) - (530/1625) log2(530/1625) - (533/1625) log2(533/1625) = 1.584454`
- Gain ratio: `GainRatio(S,Absence) = 0.679182 / 1.584454 = 0.428654`

### Keputusan split

- Atribut terpilih: `Absence`
- Gain model final: `0.679182`
- Gain ratio model final: `0.428654`
- Split info model final: `1.584454`

## Node N15

- Tipe node: `leaf`
- Jalur: `Performance = Sedang AND Discipline = Sedang AND Absence = Cukup`
- Jumlah data: `562`
- Distribusi kelas: `dilepaskan=43, dipertahankan=161, dipertimbangkan=358`
- Entropy node: `H(S_N15) = -(43/562) log2(43/562) - (161/562) log2(161/562) - (358/562) log2(358/562) = 1.214830`
- Atribut tersedia: `Level`, `Type`, `Quota`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 1.213272 | 0.001558 | 0.774082 | 0.002013 | Tidak |
| `Type` | 1.181759 | 0.033071 | 1.876982 | 0.017619 | Tidak |
| `Quota` | 1.214111 | 0.000719 | 0.999772 | 0.000719 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 434 | 0.772242 | dilepaskan=36, dipertahankan=124, dipertimbangkan=274 | 1.233214 |
| `junior` | 128 | 0.227758 | dilepaskan=7, dipertahankan=37, dipertimbangkan=84 | 1.145657 |

- Weighted entropy: `H(Level|S) = (434/562) × 1.233214 + (128/562) × 1.145657 = 1.213272`
- Gain: `Gain(S,Level) = 1.214830 - 1.213272 = 0.001558`
- Split info: `SplitInfo(S,Level) = -(434/562) log2(434/562) - (128/562) log2(128/562) = 0.774082`
- Gain ratio: `GainRatio(S,Level) = 0.001558 / 0.774082 = 0.002013`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `purna waktu` | 241 | 0.428826 | dilepaskan=21, dipertahankan=62, dipertimbangkan=158 | 1.210001 |
| `harian lepas` | 29 | 0.051601 | dilepaskan=2, dipertahankan=3, dipertimbangkan=24 | 0.830602 |
| `tetap` | 212 | 0.377224 | dilepaskan=20, dipertahankan=67, dipertimbangkan=125 | 1.295894 |
| `masa percobaan` | 2 | 0.003559 | dipertimbangkan=2 | 0.000000 |
| `kontrak` | 36 | 0.064057 | dipertahankan=14, dipertimbangkan=22 | 0.964079 |
| `paruh waktu` | 37 | 0.065836 | dipertahankan=14, dipertimbangkan=23 | 0.956889 |
| `magang` | 5 | 0.008897 | dipertahankan=1, dipertimbangkan=4 | 0.721928 |

- Weighted entropy: `H(Type|S) = (241/562) × 1.210001 + (29/562) × 0.830602 + (212/562) × 1.295894 + (2/562) × 0.000000 + (36/562) × 0.964079 + (37/562) × 0.956889 + (5/562) × 0.721928 = 1.181759`
- Gain: `Gain(S,Type) = 1.214830 - 1.181759 = 0.033071`
- Split info: `SplitInfo(S,Type) = -(241/562) log2(241/562) - (29/562) log2(29/562) - (212/562) log2(212/562) - (2/562) log2(2/562) - (36/562) log2(36/562) - (37/562) log2(37/562) - (5/562) log2(5/562) = 1.876982`
- Gain ratio: `GainRatio(S,Type) = 0.033071 / 1.876982 = 0.017619`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 276 | 0.491103 | dilepaskan=19, dipertahankan=78, dipertimbangkan=179 | 1.186151 |
| `banyak` | 286 | 0.508897 | dilepaskan=24, dipertahankan=83, dipertimbangkan=179 | 1.241094 |

- Weighted entropy: `H(Quota|S) = (276/562) × 1.186151 + (286/562) × 1.241094 = 1.214111`
- Gain: `Gain(S,Quota) = 1.214830 - 1.214111 = 0.000719`
- Split info: `SplitInfo(S,Quota) = -(276/562) log2(276/562) - (286/562) log2(286/562) = 0.999772`
- Gain ratio: `GainRatio(S,Quota) = 0.000719 / 0.999772 = 0.000719`

### Status akhir node

- Label daun: `dipertimbangkan`
- Alasan berhenti: `pruned_to_leaf`
- Catatan: subset ini masih memiliki kandidat split, tetapi subtree diganti menjadi daun saat tahap pruning karena model akhir yang dipakai aplikasi lebih baik dalam estimasi error.

## Node N16

- Tipe node: `leaf`
- Jalur: `Performance = Sedang AND Discipline = Sedang AND Absence = Kurang`
- Jumlah data: `530`
- Distribusi kelas: `dilepaskan=530`
- Entropy node: `H(S_N16) = -(530/530) log2(530/530) = 0.000000`
- Atribut tersedia: `Level`, `Type`, `Quota`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 0.000000 | 0.000000 | 0.778340 | 0.000000 | Tidak |
| `Type` | 0.000000 | 0.000000 | 1.907702 | 0.000000 | Tidak |
| `Quota` | 0.000000 | 0.000000 | 0.999959 | 0.000000 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 408 | 0.769811 | dilepaskan=408 | 0.000000 |
| `junior` | 122 | 0.230189 | dilepaskan=122 | 0.000000 |

- Weighted entropy: `H(Level|S) = (408/530) × 0.000000 + (122/530) × 0.000000 = 0.000000`
- Gain: `Gain(S,Level) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Level) = -(408/530) log2(408/530) - (122/530) log2(122/530) = 0.778340`
- Gain ratio: `GainRatio(S,Level) = 0.000000 / 0.778340 = 0.000000`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `purna waktu` | 223 | 0.420755 | dilepaskan=223 | 0.000000 |
| `tetap` | 204 | 0.384906 | dilepaskan=204 | 0.000000 |
| `masa percobaan` | 8 | 0.015094 | dilepaskan=8 | 0.000000 |
| `harian lepas` | 34 | 0.064151 | dilepaskan=34 | 0.000000 |
| `kontrak` | 30 | 0.056604 | dilepaskan=30 | 0.000000 |
| `paruh waktu` | 27 | 0.050943 | dilepaskan=27 | 0.000000 |
| `magang` | 4 | 0.007547 | dilepaskan=4 | 0.000000 |

- Weighted entropy: `H(Type|S) = (223/530) × 0.000000 + (204/530) × 0.000000 + (8/530) × 0.000000 + (34/530) × 0.000000 + (30/530) × 0.000000 + (27/530) × 0.000000 + (4/530) × 0.000000 = 0.000000`
- Gain: `Gain(S,Type) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Type) = -(223/530) log2(223/530) - (204/530) log2(204/530) - (8/530) log2(8/530) - (34/530) log2(34/530) - (30/530) log2(30/530) - (27/530) log2(27/530) - (4/530) log2(4/530) = 1.907702`
- Gain ratio: `GainRatio(S,Type) = 0.000000 / 1.907702 = 0.000000`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 263 | 0.496226 | dilepaskan=263 | 0.000000 |
| `banyak` | 267 | 0.503774 | dilepaskan=267 | 0.000000 |

- Weighted entropy: `H(Quota|S) = (263/530) × 0.000000 + (267/530) × 0.000000 = 0.000000`
- Gain: `Gain(S,Quota) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Quota) = -(263/530) log2(263/530) - (267/530) log2(267/530) = 0.999959`
- Gain ratio: `GainRatio(S,Quota) = 0.000000 / 0.999959 = 0.000000`

### Status akhir node

- Label daun: `dilepaskan`
- Alasan berhenti: `pure_node`
- Catatan: node sudah murni, sehingga entropy = 0 dan tidak perlu split lanjutan.

## Node N17

- Tipe node: `leaf`
- Jalur: `Performance = Sedang AND Discipline = Sedang AND Absence = Baik`
- Jumlah data: `533`
- Distribusi kelas: `dilepaskan=50, dipertahankan=170, dipertimbangkan=313`
- Entropy node: `H(S_N17) = -(50/533) log2(50/533) - (170/533) log2(170/533) - (313/533) log2(313/533) = 1.297081`
- Atribut tersedia: `Level`, `Type`, `Quota`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 1.296528 | 0.000553 | 0.804519 | 0.000687 | Tidak |
| `Type` | 1.279864 | 0.017217 | 1.915348 | 0.008989 | Tidak |
| `Quota` | 1.294316 | 0.002766 | 0.999266 | 0.002768 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 402 | 0.754221 | dilepaskan=36, dipertahankan=130, dipertimbangkan=236 | 1.289537 |
| `junior` | 131 | 0.245779 | dilepaskan=14, dipertahankan=40, dipertimbangkan=77 | 1.317983 |

- Weighted entropy: `H(Level|S) = (402/533) × 1.289537 + (131/533) × 1.317983 = 1.296528`
- Gain: `Gain(S,Level) = 1.297081 - 1.296528 = 0.000553`
- Split info: `SplitInfo(S,Level) = -(402/533) log2(402/533) - (131/533) log2(131/533) = 0.804519`
- Gain ratio: `GainRatio(S,Level) = 0.000553 / 0.804519 = 0.000687`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `tetap` | 215 | 0.403377 | dilepaskan=22, dipertahankan=69, dipertimbangkan=124 | 1.320676 |
| `paruh waktu` | 35 | 0.065666 | dilepaskan=4, dipertahankan=12, dipertimbangkan=19 | 1.365564 |
| `purna waktu` | 207 | 0.388368 | dilepaskan=14, dipertahankan=71, dipertimbangkan=122 | 1.241869 |
| `kontrak` | 34 | 0.063790 | dilepaskan=7, dipertahankan=10, dipertimbangkan=17 | 1.488709 |
| `harian lepas` | 36 | 0.067542 | dilepaskan=3, dipertahankan=7, dipertimbangkan=26 | 1.097208 |
| `magang` | 4 | 0.007505 | dipertahankan=1, dipertimbangkan=3 | 0.811278 |
| `masa percobaan` | 2 | 0.003752 | dipertimbangkan=2 | 0.000000 |

- Weighted entropy: `H(Type|S) = (215/533) × 1.320676 + (35/533) × 1.365564 + (207/533) × 1.241869 + (34/533) × 1.488709 + (36/533) × 1.097208 + (4/533) × 0.811278 + (2/533) × 0.000000 = 1.279864`
- Gain: `Gain(S,Type) = 1.297081 - 1.279864 = 0.017217`
- Split info: `SplitInfo(S,Type) = -(215/533) log2(215/533) - (35/533) log2(35/533) - (207/533) log2(207/533) - (34/533) log2(34/533) - (36/533) log2(36/533) - (4/533) log2(4/533) - (2/533) log2(2/533) = 1.915348`
- Gain ratio: `GainRatio(S,Type) = 0.017217 / 1.915348 = 0.008989`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `banyak` | 275 | 0.515947 | dilepaskan=21, dipertahankan=89, dipertimbangkan=165 | 1.252298 |
| `kurang` | 258 | 0.484053 | dilepaskan=29, dipertahankan=81, dipertimbangkan=148 | 1.339102 |

- Weighted entropy: `H(Quota|S) = (275/533) × 1.252298 + (258/533) × 1.339102 = 1.294316`
- Gain: `Gain(S,Quota) = 1.297081 - 1.294316 = 0.002766`
- Split info: `SplitInfo(S,Quota) = -(275/533) log2(275/533) - (258/533) log2(258/533) = 0.999266`
- Gain ratio: `GainRatio(S,Quota) = 0.002766 / 0.999266 = 0.002768`

### Status akhir node

- Label daun: `dipertimbangkan`
- Alasan berhenti: `pruned_to_leaf`
- Catatan: subset ini masih memiliki kandidat split, tetapi subtree diganti menjadi daun saat tahap pruning karena model akhir yang dipakai aplikasi lebih baik dalam estimasi error.

## Node N18

- Tipe node: `decision`
- Jalur: `Performance = Sedang AND Discipline = Ringan`
- Jumlah data: `1680`
- Distribusi kelas: `dilepaskan=628, dipertahankan=714, dipertimbangkan=338`
- Entropy node: `H(S_N18) = -(628/1680) log2(628/1680) - (714/1680) log2(714/1680) - (338/1680) log2(338/1680) = 1.520744`
- Atribut tersedia: `Level`, `Type`, `Quota`, `Absence`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 1.518827 | 0.001917 | 0.773418 | 0.002479 | Tidak |
| `Type` | 1.515147 | 0.005597 | 1.932370 | 0.002897 | Tidak |
| `Quota` | 1.520104 | 0.000640 | 0.999459 | 0.000641 | Tidak |
| `Absence` | 0.423371 | 1.097373 | 1.584768 | 0.692450 | Ya |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `junior` | 382 | 0.227381 | dilepaskan=126, dipertahankan=170, dipertimbangkan=86 | 1.531899 |
| `senior` | 1298 | 0.772619 | dilepaskan=502, dipertahankan=544, dipertimbangkan=252 | 1.514980 |

- Weighted entropy: `H(Level|S) = (382/1680) × 1.531899 + (1298/1680) × 1.514980 = 1.518827`
- Gain: `Gain(S,Level) = 1.520744 - 1.518827 = 0.001917`
- Split info: `SplitInfo(S,Level) = -(382/1680) log2(382/1680) - (1298/1680) log2(1298/1680) = 0.773418`
- Gain ratio: `GainRatio(S,Level) = 0.001917 / 0.773418 = 0.002479`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `paruh waktu` | 115 | 0.068452 | dilepaskan=43, dipertahankan=45, dipertimbangkan=27 | 1.551188 |
| `purna waktu` | 667 | 0.397024 | dilepaskan=259, dipertahankan=291, dipertimbangkan=117 | 1.492510 |
| `tetap` | 653 | 0.388690 | dilepaskan=247, dipertahankan=270, dipertimbangkan=136 | 1.528762 |
| `harian lepas` | 91 | 0.054167 | dilepaskan=23, dipertahankan=44, dipertimbangkan=24 | 1.515531 |
| `kontrak` | 133 | 0.079167 | dilepaskan=49, dipertahankan=57, dipertimbangkan=27 | 1.521617 |
| `magang` | 13 | 0.007738 | dilepaskan=4, dipertahankan=4, dipertimbangkan=5 | 1.576621 |
| `masa percobaan` | 8 | 0.004762 | dilepaskan=3, dipertahankan=3, dipertimbangkan=2 | 1.561278 |

- Weighted entropy: `H(Type|S) = (115/1680) × 1.551188 + (667/1680) × 1.492510 + (653/1680) × 1.528762 + (91/1680) × 1.515531 + (133/1680) × 1.521617 + (13/1680) × 1.576621 + (8/1680) × 1.561278 = 1.515147`
- Gain: `Gain(S,Type) = 1.520744 - 1.515147 = 0.005597`
- Split info: `SplitInfo(S,Type) = -(115/1680) log2(115/1680) - (667/1680) log2(667/1680) - (653/1680) log2(653/1680) - (91/1680) log2(91/1680) - (133/1680) log2(133/1680) - (13/1680) log2(13/1680) - (8/1680) log2(8/1680) = 1.932370`
- Gain ratio: `GainRatio(S,Type) = 0.005597 / 1.932370 = 0.002897`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `banyak` | 817 | 0.486310 | dilepaskan=317, dipertahankan=342, dipertimbangkan=158 | 1.514282 |
| `kurang` | 863 | 0.513690 | dilepaskan=311, dipertahankan=372, dipertimbangkan=180 | 1.525615 |

- Weighted entropy: `H(Quota|S) = (817/1680) × 1.514282 + (863/1680) × 1.525615 = 1.520104`
- Gain: `Gain(S,Quota) = 1.520744 - 1.520104 = 0.000640`
- Split info: `SplitInfo(S,Quota) = -(817/1680) log2(817/1680) - (863/1680) log2(863/1680) = 0.999459`
- Gain ratio: `GainRatio(S,Quota) = 0.000640 / 0.999459 = 0.000641`

#### Atribut `Absence`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `Baik` | 553 | 0.329167 | dipertahankan=553 | 0.000000 |
| `Kurang` | 573 | 0.341071 | dilepaskan=573 | 0.000000 |
| `Cukup` | 554 | 0.329762 | dilepaskan=55, dipertahankan=161, dipertimbangkan=338 | 1.283869 |

- Weighted entropy: `H(Absence|S) = (553/1680) × 0.000000 + (573/1680) × 0.000000 + (554/1680) × 1.283869 = 0.423371`
- Gain: `Gain(S,Absence) = 1.520744 - 0.423371 = 1.097373`
- Split info: `SplitInfo(S,Absence) = -(553/1680) log2(553/1680) - (573/1680) log2(573/1680) - (554/1680) log2(554/1680) = 1.584768`
- Gain ratio: `GainRatio(S,Absence) = 1.097373 / 1.584768 = 0.692450`

### Keputusan split

- Atribut terpilih: `Absence`
- Gain model final: `1.097373`
- Gain ratio model final: `0.692450`
- Split info model final: `1.584768`

## Node N19

- Tipe node: `leaf`
- Jalur: `Performance = Sedang AND Discipline = Ringan AND Absence = Baik`
- Jumlah data: `553`
- Distribusi kelas: `dipertahankan=553`
- Entropy node: `H(S_N19) = -(553/553) log2(553/553) = 0.000000`
- Atribut tersedia: `Level`, `Type`, `Quota`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 0.000000 | 0.000000 | 0.792868 | 0.000000 | Tidak |
| `Type` | 0.000000 | 0.000000 | 1.920636 | 0.000000 | Tidak |
| `Quota` | 0.000000 | 0.000000 | 0.998960 | 0.000000 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `junior` | 132 | 0.238698 | dipertahankan=132 | 0.000000 |
| `senior` | 421 | 0.761302 | dipertahankan=421 | 0.000000 |

- Weighted entropy: `H(Level|S) = (132/553) × 0.000000 + (421/553) × 0.000000 = 0.000000`
- Gain: `Gain(S,Level) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Level) = -(132/553) log2(132/553) - (421/553) log2(421/553) = 0.792868`
- Gain ratio: `GainRatio(S,Level) = 0.000000 / 0.792868 = 0.000000`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `paruh waktu` | 39 | 0.070524 | dipertahankan=39 | 0.000000 |
| `purna waktu` | 226 | 0.408680 | dipertahankan=226 | 0.000000 |
| `tetap` | 207 | 0.374322 | dipertahankan=207 | 0.000000 |
| `harian lepas` | 34 | 0.061483 | dipertahankan=34 | 0.000000 |
| `kontrak` | 43 | 0.077758 | dipertahankan=43 | 0.000000 |
| `magang` | 2 | 0.003617 | dipertahankan=2 | 0.000000 |
| `masa percobaan` | 2 | 0.003617 | dipertahankan=2 | 0.000000 |

- Weighted entropy: `H(Type|S) = (39/553) × 0.000000 + (226/553) × 0.000000 + (207/553) × 0.000000 + (34/553) × 0.000000 + (43/553) × 0.000000 + (2/553) × 0.000000 + (2/553) × 0.000000 = 0.000000`
- Gain: `Gain(S,Type) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Type) = -(39/553) log2(39/553) - (226/553) log2(226/553) - (207/553) log2(207/553) - (34/553) log2(34/553) - (43/553) log2(43/553) - (2/553) log2(2/553) - (2/553) log2(2/553) = 1.920636`
- Gain ratio: `GainRatio(S,Type) = 0.000000 / 1.920636 = 0.000000`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `banyak` | 266 | 0.481013 | dipertahankan=266 | 0.000000 |
| `kurang` | 287 | 0.518987 | dipertahankan=287 | 0.000000 |

- Weighted entropy: `H(Quota|S) = (266/553) × 0.000000 + (287/553) × 0.000000 = 0.000000`
- Gain: `Gain(S,Quota) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Quota) = -(266/553) log2(266/553) - (287/553) log2(287/553) = 0.998960`
- Gain ratio: `GainRatio(S,Quota) = 0.000000 / 0.998960 = 0.000000`

### Status akhir node

- Label daun: `dipertahankan`
- Alasan berhenti: `pure_node`
- Catatan: node sudah murni, sehingga entropy = 0 dan tidak perlu split lanjutan.

## Node N20

- Tipe node: `leaf`
- Jalur: `Performance = Sedang AND Discipline = Ringan AND Absence = Kurang`
- Jumlah data: `573`
- Distribusi kelas: `dilepaskan=573`
- Entropy node: `H(S_N20) = -(573/573) log2(573/573) = 0.000000`
- Atribut tersedia: `Level`, `Type`, `Quota`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 0.000000 | 0.000000 | 0.723322 | 0.000000 | Tidak |
| `Type` | 0.000000 | 0.000000 | 1.861218 | 0.000000 | Tidak |
| `Quota` | 0.000000 | 0.000000 | 0.999945 | 0.000000 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 458 | 0.799302 | dilepaskan=458 | 0.000000 |
| `junior` | 115 | 0.200698 | dilepaskan=115 | 0.000000 |

- Weighted entropy: `H(Level|S) = (458/573) × 0.000000 + (115/573) × 0.000000 = 0.000000`
- Gain: `Gain(S,Level) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Level) = -(458/573) log2(458/573) - (115/573) log2(115/573) = 0.723322`
- Gain ratio: `GainRatio(S,Level) = 0.000000 / 0.723322 = 0.000000`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `purna waktu` | 234 | 0.408377 | dilepaskan=234 | 0.000000 |
| `tetap` | 229 | 0.399651 | dilepaskan=229 | 0.000000 |
| `kontrak` | 45 | 0.078534 | dilepaskan=45 | 0.000000 |
| `masa percobaan` | 3 | 0.005236 | dilepaskan=3 | 0.000000 |
| `paruh waktu` | 39 | 0.068063 | dilepaskan=39 | 0.000000 |
| `harian lepas` | 19 | 0.033159 | dilepaskan=19 | 0.000000 |
| `magang` | 4 | 0.006981 | dilepaskan=4 | 0.000000 |

- Weighted entropy: `H(Type|S) = (234/573) × 0.000000 + (229/573) × 0.000000 + (45/573) × 0.000000 + (3/573) × 0.000000 + (39/573) × 0.000000 + (19/573) × 0.000000 + (4/573) × 0.000000 = 0.000000`
- Gain: `Gain(S,Type) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Type) = -(234/573) log2(234/573) - (229/573) log2(229/573) - (45/573) log2(45/573) - (3/573) log2(3/573) - (39/573) log2(39/573) - (19/573) log2(19/573) - (4/573) log2(4/573) = 1.861218`
- Gain ratio: `GainRatio(S,Type) = 0.000000 / 1.861218 = 0.000000`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 284 | 0.495637 | dilepaskan=284 | 0.000000 |
| `banyak` | 289 | 0.504363 | dilepaskan=289 | 0.000000 |

- Weighted entropy: `H(Quota|S) = (284/573) × 0.000000 + (289/573) × 0.000000 = 0.000000`
- Gain: `Gain(S,Quota) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Quota) = -(284/573) log2(284/573) - (289/573) log2(289/573) = 0.999945`
- Gain ratio: `GainRatio(S,Quota) = 0.000000 / 0.999945 = 0.000000`

### Status akhir node

- Label daun: `dilepaskan`
- Alasan berhenti: `pure_node`
- Catatan: node sudah murni, sehingga entropy = 0 dan tidak perlu split lanjutan.

## Node N21

- Tipe node: `leaf`
- Jalur: `Performance = Sedang AND Discipline = Ringan AND Absence = Cukup`
- Jumlah data: `554`
- Distribusi kelas: `dilepaskan=55, dipertahankan=161, dipertimbangkan=338`
- Entropy node: `H(S_N21) = -(55/554) log2(55/554) - (161/554) log2(161/554) - (338/554) log2(338/554) = 1.283869`
- Atribut tersedia: `Level`, `Type`, `Quota`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 1.282753 | 0.001116 | 0.801110 | 0.001393 | Tidak |
| `Type` | 1.272869 | 0.011000 | 2.000892 | 0.005498 | Tidak |
| `Quota` | 1.283441 | 0.000429 | 0.997884 | 0.000430 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 419 | 0.756318 | dilepaskan=44, dipertahankan=123, dipertimbangkan=252 | 1.301692 |
| `junior` | 135 | 0.243682 | dilepaskan=11, dipertahankan=38, dipertimbangkan=86 | 1.223973 |

- Weighted entropy: `H(Level|S) = (419/554) × 1.301692 + (135/554) × 1.223973 = 1.282753`
- Gain: `Gain(S,Level) = 1.283869 - 1.282753 = 0.001116`
- Split info: `SplitInfo(S,Level) = -(419/554) log2(419/554) - (135/554) log2(135/554) = 0.801110`
- Gain ratio: `GainRatio(S,Level) = 0.001116 / 0.801110 = 0.001393`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `paruh waktu` | 37 | 0.066787 | dilepaskan=4, dipertahankan=6, dipertimbangkan=27 | 1.104271 |
| `purna waktu` | 207 | 0.373646 | dilepaskan=25, dipertahankan=65, dipertimbangkan=117 | 1.358303 |
| `tetap` | 217 | 0.391697 | dilepaskan=18, dipertahankan=63, dipertimbangkan=136 | 1.238407 |
| `magang` | 7 | 0.012635 | dipertahankan=2, dipertimbangkan=5 | 0.863121 |
| `kontrak` | 45 | 0.081227 | dilepaskan=4, dipertahankan=14, dipertimbangkan=27 | 1.276632 |
| `masa percobaan` | 3 | 0.005415 | dipertahankan=1, dipertimbangkan=2 | 0.918296 |
| `harian lepas` | 38 | 0.068592 | dilepaskan=4, dipertahankan=10, dipertimbangkan=24 | 1.267444 |

- Weighted entropy: `H(Type|S) = (37/554) × 1.104271 + (207/554) × 1.358303 + (217/554) × 1.238407 + (7/554) × 0.863121 + (45/554) × 1.276632 + (3/554) × 0.918296 + (38/554) × 1.267444 = 1.272869`
- Gain: `Gain(S,Type) = 1.283869 - 1.272869 = 0.011000`
- Split info: `SplitInfo(S,Type) = -(37/554) log2(37/554) - (207/554) log2(207/554) - (217/554) log2(217/554) - (7/554) log2(7/554) - (45/554) log2(45/554) - (3/554) log2(3/554) - (38/554) log2(38/554) = 2.000892`
- Gain ratio: `GainRatio(S,Type) = 0.011000 / 2.000892 = 0.005498`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `banyak` | 262 | 0.472924 | dilepaskan=28, dipertahankan=76, dipertimbangkan=158 | 1.302714 |
| `kurang` | 292 | 0.527076 | dilepaskan=27, dipertahankan=85, dipertimbangkan=180 | 1.266147 |

- Weighted entropy: `H(Quota|S) = (262/554) × 1.302714 + (292/554) × 1.266147 = 1.283441`
- Gain: `Gain(S,Quota) = 1.283869 - 1.283441 = 0.000429`
- Split info: `SplitInfo(S,Quota) = -(262/554) log2(262/554) - (292/554) log2(292/554) = 0.997884`
- Gain ratio: `GainRatio(S,Quota) = 0.000429 / 0.997884 = 0.000430`

### Status akhir node

- Label daun: `dipertimbangkan`
- Alasan berhenti: `pruned_to_leaf`
- Catatan: subset ini masih memiliki kandidat split, tetapi subtree diganti menjadi daun saat tahap pruning karena model akhir yang dipakai aplikasi lebih baik dalam estimasi error.

## Node N22

- Tipe node: `decision`
- Jalur: `Performance = Sedang AND Discipline = Tidak Ada`
- Jumlah data: `1732`
- Distribusi kelas: `dilepaskan=53, dipertahankan=1340, dipertimbangkan=339`
- Entropy node: `H(S_N22) = -(53/1732) log2(53/1732) - (1340/1732) log2(1340/1732) - (339/1732) log2(339/1732) = 0.900910`
- Atribut tersedia: `Level`, `Type`, `Quota`, `Absence`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 0.900732 | 0.000178 | 0.754818 | 0.000236 | Tidak |
| `Type` | 0.895149 | 0.005762 | 1.924022 | 0.002995 | Tidak |
| `Quota` | 0.900713 | 0.000197 | 0.998460 | 0.000197 | Tidak |
| `Absence` | 0.427053 | 0.473858 | 1.584913 | 0.298980 | Ya |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 1356 | 0.782910 | dilepaskan=42, dipertahankan=1053, dipertimbangkan=261 | 0.896155 |
| `junior` | 376 | 0.217090 | dilepaskan=11, dipertahankan=287, dipertimbangkan=78 | 0.917239 |

- Weighted entropy: `H(Level|S) = (1356/1732) × 0.896155 + (376/1732) × 0.917239 = 0.900732`
- Gain: `Gain(S,Level) = 0.900910 - 0.900732 = 0.000178`
- Split info: `SplitInfo(S,Level) = -(1356/1732) log2(1356/1732) - (376/1732) log2(376/1732) = 0.754818`
- Gain ratio: `GainRatio(S,Level) = 0.000178 / 0.754818 = 0.000236`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `tetap` | 686 | 0.396074 | dilepaskan=21, dipertahankan=540, dipertimbangkan=125 | 0.873315 |
| `purna waktu` | 687 | 0.396651 | dilepaskan=19, dipertahankan=528, dipertimbangkan=140 | 0.902696 |
| `paruh waktu` | 118 | 0.068129 | dilepaskan=4, dipertahankan=93, dipertimbangkan=21 | 0.879419 |
| `kontrak` | 113 | 0.065242 | dilepaskan=3, dipertahankan=87, dipertimbangkan=23 | 0.896879 |
| `masa percobaan` | 14 | 0.008083 | dipertahankan=9, dipertimbangkan=5 | 0.940286 |
| `harian lepas` | 103 | 0.059469 | dilepaskan=6, dipertahankan=72, dipertimbangkan=25 | 1.095813 |
| `magang` | 11 | 0.006351 | dipertahankan=11 | 0.000000 |

- Weighted entropy: `H(Type|S) = (686/1732) × 0.873315 + (687/1732) × 0.902696 + (118/1732) × 0.879419 + (113/1732) × 0.896879 + (14/1732) × 0.940286 + (103/1732) × 1.095813 + (11/1732) × 0.000000 = 0.895149`
- Gain: `Gain(S,Type) = 0.900910 - 0.895149 = 0.005762`
- Split info: `SplitInfo(S,Type) = -(686/1732) log2(686/1732) - (687/1732) log2(687/1732) - (118/1732) log2(118/1732) - (113/1732) log2(113/1732) - (14/1732) log2(14/1732) - (103/1732) log2(103/1732) - (11/1732) log2(11/1732) = 1.924022`
- Gain ratio: `GainRatio(S,Type) = 0.005762 / 1.924022 = 0.002995`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 906 | 0.523095 | dilepaskan=30, dipertahankan=697, dipertimbangkan=179 | 0.916099 |
| `banyak` | 826 | 0.476905 | dilepaskan=23, dipertahankan=643, dipertimbangkan=160 | 0.883838 |

- Weighted entropy: `H(Quota|S) = (906/1732) × 0.916099 + (826/1732) × 0.883838 = 0.900713`
- Gain: `Gain(S,Quota) = 0.900910 - 0.900713 = 0.000197`
- Split info: `SplitInfo(S,Quota) = -(906/1732) log2(906/1732) - (826/1732) log2(826/1732) = 0.998460`
- Gain ratio: `GainRatio(S,Quota) = 0.000197 / 0.998460 = 0.000197`

#### Atribut `Absence`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `Cukup` | 584 | 0.337182 | dipertahankan=584 | 0.000000 |
| `Baik` | 575 | 0.331986 | dipertahankan=575 | 0.000000 |
| `Kurang` | 573 | 0.330831 | dilepaskan=53, dipertahankan=181, dipertimbangkan=339 | 1.290847 |

- Weighted entropy: `H(Absence|S) = (584/1732) × 0.000000 + (575/1732) × 0.000000 + (573/1732) × 1.290847 = 0.427053`
- Gain: `Gain(S,Absence) = 0.900910 - 0.427053 = 0.473858`
- Split info: `SplitInfo(S,Absence) = -(584/1732) log2(584/1732) - (575/1732) log2(575/1732) - (573/1732) log2(573/1732) = 1.584913`
- Gain ratio: `GainRatio(S,Absence) = 0.473858 / 1.584913 = 0.298980`

### Keputusan split

- Atribut terpilih: `Absence`
- Gain model final: `0.473858`
- Gain ratio model final: `0.298980`
- Split info model final: `1.584913`

## Node N23

- Tipe node: `leaf`
- Jalur: `Performance = Sedang AND Discipline = Tidak Ada AND Absence = Cukup`
- Jumlah data: `584`
- Distribusi kelas: `dipertahankan=584`
- Entropy node: `H(S_N23) = -(584/584) log2(584/584) = 0.000000`
- Atribut tersedia: `Level`, `Type`, `Quota`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 0.000000 | 0.000000 | 0.755513 | 0.000000 | Tidak |
| `Type` | 0.000000 | 0.000000 | 1.852397 | 0.000000 | Tidak |
| `Quota` | 0.000000 | 0.000000 | 0.993357 | 0.000000 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 457 | 0.782534 | dipertahankan=457 | 0.000000 |
| `junior` | 127 | 0.217466 | dipertahankan=127 | 0.000000 |

- Weighted entropy: `H(Level|S) = (457/584) × 0.000000 + (127/584) × 0.000000 = 0.000000`
- Gain: `Gain(S,Level) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Level) = -(457/584) log2(457/584) - (127/584) log2(127/584) = 0.755513`
- Gain ratio: `GainRatio(S,Level) = 0.000000 / 0.755513 = 0.000000`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `tetap` | 248 | 0.424658 | dipertahankan=248 | 0.000000 |
| `purna waktu` | 225 | 0.385274 | dipertahankan=225 | 0.000000 |
| `paruh waktu` | 44 | 0.075342 | dipertahankan=44 | 0.000000 |
| `kontrak` | 33 | 0.056507 | dipertahankan=33 | 0.000000 |
| `harian lepas` | 29 | 0.049658 | dipertahankan=29 | 0.000000 |
| `masa percobaan` | 3 | 0.005137 | dipertahankan=3 | 0.000000 |
| `magang` | 2 | 0.003425 | dipertahankan=2 | 0.000000 |

- Weighted entropy: `H(Type|S) = (248/584) × 0.000000 + (225/584) × 0.000000 + (44/584) × 0.000000 + (33/584) × 0.000000 + (29/584) × 0.000000 + (3/584) × 0.000000 + (2/584) × 0.000000 = 0.000000`
- Gain: `Gain(S,Type) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Type) = -(248/584) log2(248/584) - (225/584) log2(225/584) - (44/584) log2(44/584) - (33/584) log2(33/584) - (29/584) log2(29/584) - (3/584) log2(3/584) - (2/584) log2(2/584) = 1.852397`
- Gain ratio: `GainRatio(S,Type) = 0.000000 / 1.852397 = 0.000000`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 320 | 0.547945 | dipertahankan=320 | 0.000000 |
| `banyak` | 264 | 0.452055 | dipertahankan=264 | 0.000000 |

- Weighted entropy: `H(Quota|S) = (320/584) × 0.000000 + (264/584) × 0.000000 = 0.000000`
- Gain: `Gain(S,Quota) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Quota) = -(320/584) log2(320/584) - (264/584) log2(264/584) = 0.993357`
- Gain ratio: `GainRatio(S,Quota) = 0.000000 / 0.993357 = 0.000000`

### Status akhir node

- Label daun: `dipertahankan`
- Alasan berhenti: `pure_node`
- Catatan: node sudah murni, sehingga entropy = 0 dan tidak perlu split lanjutan.

## Node N24

- Tipe node: `leaf`
- Jalur: `Performance = Sedang AND Discipline = Tidak Ada AND Absence = Baik`
- Jumlah data: `575`
- Distribusi kelas: `dipertahankan=575`
- Entropy node: `H(S_N24) = -(575/575) log2(575/575) = 0.000000`
- Atribut tersedia: `Level`, `Type`, `Quota`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 0.000000 | 0.000000 | 0.735625 | 0.000000 | Tidak |
| `Type` | 0.000000 | 0.000000 | 1.905644 | 0.000000 | Tidak |
| `Quota` | 0.000000 | 0.000000 | 0.999369 | 0.000000 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 456 | 0.793043 | dipertahankan=456 | 0.000000 |
| `junior` | 119 | 0.206957 | dipertahankan=119 | 0.000000 |

- Weighted entropy: `H(Level|S) = (456/575) × 0.000000 + (119/575) × 0.000000 = 0.000000`
- Gain: `Gain(S,Level) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Level) = -(456/575) log2(456/575) - (119/575) log2(119/575) = 0.735625`
- Gain ratio: `GainRatio(S,Level) = 0.000000 / 0.735625 = 0.000000`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `tetap` | 227 | 0.394783 | dipertahankan=227 | 0.000000 |
| `purna waktu` | 234 | 0.406957 | dipertahankan=234 | 0.000000 |
| `kontrak` | 40 | 0.069565 | dipertahankan=40 | 0.000000 |
| `harian lepas` | 27 | 0.046957 | dipertahankan=27 | 0.000000 |
| `paruh waktu` | 37 | 0.064348 | dipertahankan=37 | 0.000000 |
| `masa percobaan` | 5 | 0.008696 | dipertahankan=5 | 0.000000 |
| `magang` | 5 | 0.008696 | dipertahankan=5 | 0.000000 |

- Weighted entropy: `H(Type|S) = (227/575) × 0.000000 + (234/575) × 0.000000 + (40/575) × 0.000000 + (27/575) × 0.000000 + (37/575) × 0.000000 + (5/575) × 0.000000 + (5/575) × 0.000000 = 0.000000`
- Gain: `Gain(S,Type) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Type) = -(227/575) log2(227/575) - (234/575) log2(234/575) - (40/575) log2(40/575) - (27/575) log2(27/575) - (37/575) log2(37/575) - (5/575) log2(5/575) - (5/575) log2(5/575) = 1.905644`
- Gain ratio: `GainRatio(S,Type) = 0.000000 / 1.905644 = 0.000000`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 296 | 0.514783 | dipertahankan=296 | 0.000000 |
| `banyak` | 279 | 0.485217 | dipertahankan=279 | 0.000000 |

- Weighted entropy: `H(Quota|S) = (296/575) × 0.000000 + (279/575) × 0.000000 = 0.000000`
- Gain: `Gain(S,Quota) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Quota) = -(296/575) log2(296/575) - (279/575) log2(279/575) = 0.999369`
- Gain ratio: `GainRatio(S,Quota) = 0.000000 / 0.999369 = 0.000000`

### Status akhir node

- Label daun: `dipertahankan`
- Alasan berhenti: `pure_node`
- Catatan: node sudah murni, sehingga entropy = 0 dan tidak perlu split lanjutan.

## Node N25

- Tipe node: `leaf`
- Jalur: `Performance = Sedang AND Discipline = Tidak Ada AND Absence = Kurang`
- Jumlah data: `573`
- Distribusi kelas: `dilepaskan=53, dipertahankan=181, dipertimbangkan=339`
- Entropy node: `H(S_N25) = -(53/573) log2(53/573) - (181/573) log2(181/573) - (339/573) log2(339/573) = 1.290847`
- Atribut tersedia: `Level`, `Type`, `Quota`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 1.290677 | 0.000170 | 0.772526 | 0.000220 | Tidak |
| `Type` | 1.273936 | 0.016911 | 1.997901 | 0.008464 | Tidak |
| `Quota` | 1.285931 | 0.004916 | 0.999892 | 0.004917 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 443 | 0.773124 | dilepaskan=42, dipertahankan=140, dipertimbangkan=261 | 1.297121 |
| `junior` | 130 | 0.226876 | dilepaskan=11, dipertahankan=41, dipertimbangkan=78 | 1.268716 |

- Weighted entropy: `H(Level|S) = (443/573) × 1.297121 + (130/573) × 1.268716 = 1.290677`
- Gain: `Gain(S,Level) = 1.290847 - 1.290677 = 0.000170`
- Split info: `SplitInfo(S,Level) = -(443/573) log2(443/573) - (130/573) log2(130/573) = 0.772526`
- Gain ratio: `GainRatio(S,Level) = 0.000170 / 0.772526 = 0.000220`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `paruh waktu` | 37 | 0.064572 | dilepaskan=4, dipertahankan=12, dipertimbangkan=21 | 1.337610 |
| `purna waktu` | 228 | 0.397906 | dilepaskan=19, dipertahankan=69, dipertimbangkan=140 | 1.252634 |
| `tetap` | 211 | 0.368237 | dilepaskan=21, dipertahankan=65, dipertimbangkan=125 | 1.302068 |
| `masa percobaan` | 6 | 0.010471 | dipertahankan=1, dipertimbangkan=5 | 0.650022 |
| `kontrak` | 40 | 0.069808 | dilepaskan=3, dipertahankan=14, dipertimbangkan=23 | 1.269434 |
| `harian lepas` | 47 | 0.082024 | dilepaskan=6, dipertahankan=16, dipertimbangkan=25 | 1.392755 |
| `magang` | 4 | 0.006981 | dipertahankan=4 | 0.000000 |

- Weighted entropy: `H(Type|S) = (37/573) × 1.337610 + (228/573) × 1.252634 + (211/573) × 1.302068 + (6/573) × 0.650022 + (40/573) × 1.269434 + (47/573) × 1.392755 + (4/573) × 0.000000 = 1.273936`
- Gain: `Gain(S,Type) = 1.290847 - 1.273936 = 0.016911`
- Split info: `SplitInfo(S,Type) = -(37/573) log2(37/573) - (228/573) log2(228/573) - (211/573) log2(211/573) - (6/573) log2(6/573) - (40/573) log2(40/573) - (47/573) log2(47/573) - (4/573) log2(4/573) = 1.997901`
- Gain ratio: `GainRatio(S,Type) = 0.016911 / 1.997901 = 0.008464`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 290 | 0.506108 | dilepaskan=30, dipertahankan=81, dipertimbangkan=179 | 1.282193 |
| `banyak` | 283 | 0.493892 | dilepaskan=23, dipertahankan=100, dipertimbangkan=160 | 1.289761 |

- Weighted entropy: `H(Quota|S) = (290/573) × 1.282193 + (283/573) × 1.289761 = 1.285931`
- Gain: `Gain(S,Quota) = 1.290847 - 1.285931 = 0.004916`
- Split info: `SplitInfo(S,Quota) = -(290/573) log2(290/573) - (283/573) log2(283/573) = 0.999892`
- Gain ratio: `GainRatio(S,Quota) = 0.004916 / 0.999892 = 0.004917`

### Status akhir node

- Label daun: `dipertimbangkan`
- Alasan berhenti: `pruned_to_leaf`
- Catatan: subset ini masih memiliki kandidat split, tetapi subtree diganti menjadi daun saat tahap pruning karena model akhir yang dipakai aplikasi lebih baik dalam estimasi error.

## Node N26

- Tipe node: `decision`
- Jalur: `Performance = Tinggi`
- Jumlah data: `6722`
- Distribusi kelas: `dilepaskan=1350, dipertahankan=3627, dipertimbangkan=1745`
- Entropy node: `H(S_N26) = -(1350/6722) log2(1350/6722) - (3627/6722) log2(3627/6722) - (1745/6722) log2(1745/6722) = 1.450481`
- Atribut tersedia: `Level`, `Type`, `Quota`, `Absence`, `Discipline`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 1.449890 | 0.000591 | 0.788982 | 0.000749 | Tidak |
| `Type` | 1.449293 | 0.001188 | 1.933609 | 0.000615 | Tidak |
| `Quota` | 1.450298 | 0.000183 | 1.000000 | 0.000183 | Tidak |
| `Absence` | 1.107168 | 0.343313 | 1.584949 | 0.216608 | Ya |
| `Discipline` | 1.215632 | 0.234849 | 1.996866 | 0.117609 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 5133 | 0.763612 | dilepaskan=1042, dipertahankan=2730, dipertimbangkan=1361 | 1.459249 |
| `junior` | 1589 | 0.236388 | dilepaskan=308, dipertahankan=897, dipertimbangkan=384 | 1.419658 |

- Weighted entropy: `H(Level|S) = (5133/6722) × 1.459249 + (1589/6722) × 1.419658 = 1.449890`
- Gain: `Gain(S,Level) = 1.450481 - 1.449890 = 0.000591`
- Split info: `SplitInfo(S,Level) = -(5133/6722) log2(5133/6722) - (1589/6722) log2(1589/6722) = 0.788982`
- Gain ratio: `GainRatio(S,Level) = 0.000591 / 0.788982 = 0.000749`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `tetap` | 2718 | 0.404344 | dilepaskan=557, dipertahankan=1473, dipertimbangkan=688 | 1.449311 |
| `purna waktu` | 2587 | 0.384856 | dilepaskan=501, dipertahankan=1381, dipertimbangkan=705 | 1.453205 |
| `harian lepas` | 389 | 0.057870 | dilepaskan=79, dipertahankan=210, dipertimbangkan=100 | 1.450989 |
| `paruh waktu` | 443 | 0.065903 | dilepaskan=88, dipertahankan=247, dipertimbangkan=108 | 1.429527 |
| `kontrak` | 485 | 0.072151 | dilepaskan=95, dipertahankan=264, dipertimbangkan=126 | 1.443504 |
| `masa percobaan` | 55 | 0.008182 | dilepaskan=16, dipertahankan=29, dipertimbangkan=10 | 1.452256 |
| `magang` | 45 | 0.006694 | dilepaskan=14, dipertahankan=23, dipertimbangkan=8 | 1.461967 |

- Weighted entropy: `H(Type|S) = (2718/6722) × 1.449311 + (2587/6722) × 1.453205 + (389/6722) × 1.450989 + (443/6722) × 1.429527 + (485/6722) × 1.443504 + (55/6722) × 1.452256 + (45/6722) × 1.461967 = 1.449293`
- Gain: `Gain(S,Type) = 1.450481 - 1.449293 = 0.001188`
- Split info: `SplitInfo(S,Type) = -(2718/6722) log2(2718/6722) - (2587/6722) log2(2587/6722) - (389/6722) log2(389/6722) - (443/6722) log2(443/6722) - (485/6722) log2(485/6722) - (55/6722) log2(55/6722) - (45/6722) log2(45/6722) = 1.933609`
- Gain ratio: `GainRatio(S,Type) = 0.001188 / 1.933609 = 0.000615`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `banyak` | 3362 | 0.500149 | dilepaskan=656, dipertahankan=1817, dipertimbangkan=889 | 1.447253 |
| `kurang` | 3360 | 0.499851 | dilepaskan=694, dipertahankan=1810, dipertimbangkan=856 | 1.453344 |

- Weighted entropy: `H(Quota|S) = (3362/6722) × 1.447253 + (3360/6722) × 1.453344 = 1.450298`
- Gain: `Gain(S,Quota) = 1.450481 - 1.450298 = 0.000183`
- Split info: `SplitInfo(S,Quota) = -(3362/6722) log2(3362/6722) - (3360/6722) log2(3360/6722) = 1.000000`
- Gain ratio: `GainRatio(S,Quota) = 0.000183 / 1.000000 = 0.000183`

#### Atribut `Absence`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `Kurang` | 2229 | 0.331598 | dilepaskan=1203, dipertahankan=332, dipertimbangkan=694 | 1.413506 |
| `Cukup` | 2253 | 0.335168 | dilepaskan=98, dipertahankan=1470, dipertimbangkan=685 | 1.120913 |
| `Baik` | 2240 | 0.333234 | dilepaskan=49, dipertahankan=1825, dipertimbangkan=366 | 0.788509 |

- Weighted entropy: `H(Absence|S) = (2229/6722) × 1.413506 + (2253/6722) × 1.120913 + (2240/6722) × 0.788509 = 1.107168`
- Gain: `Gain(S,Absence) = 1.450481 - 1.107168 = 0.343313`
- Split info: `SplitInfo(S,Absence) = -(2229/6722) log2(2229/6722) - (2253/6722) log2(2253/6722) - (2240/6722) log2(2240/6722) = 1.584949`
- Gain ratio: `GainRatio(S,Absence) = 0.343313 / 1.584949 = 0.216608`

#### Atribut `Discipline`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `Tidak Ada` | 1807 | 0.268819 | dilepaskan=57, dipertahankan=1380, dipertimbangkan=370 | 0.922806 |
| `Ringan` | 1611 | 0.239661 | dilepaskan=47, dipertahankan=1240, dipertimbangkan=324 | 0.904783 |
| `Sedang` | 1537 | 0.228652 | dilepaskan=576, dipertahankan=642, dipertimbangkan=319 | 1.527542 |
| `Berat` | 1767 | 0.262868 | dilepaskan=670, dipertahankan=365, dipertimbangkan=732 | 1.527181 |

- Weighted entropy: `H(Discipline|S) = (1807/6722) × 0.922806 + (1611/6722) × 0.904783 + (1537/6722) × 1.527542 + (1767/6722) × 1.527181 = 1.215632`
- Gain: `Gain(S,Discipline) = 1.450481 - 1.215632 = 0.234849`
- Split info: `SplitInfo(S,Discipline) = -(1807/6722) log2(1807/6722) - (1611/6722) log2(1611/6722) - (1537/6722) log2(1537/6722) - (1767/6722) log2(1767/6722) = 1.996866`
- Gain ratio: `GainRatio(S,Discipline) = 0.234849 / 1.996866 = 0.117609`

### Keputusan split

- Atribut terpilih: `Absence`
- Gain model final: `0.343313`
- Gain ratio model final: `0.216608`
- Split info model final: `1.584949`

## Node N27

- Tipe node: `decision`
- Jalur: `Performance = Tinggi AND Absence = Kurang`
- Jumlah data: `2229`
- Distribusi kelas: `dilepaskan=1203, dipertahankan=332, dipertimbangkan=694`
- Entropy node: `H(S_N27) = -(1203/2229) log2(1203/2229) - (332/2229) log2(332/2229) - (694/2229) log2(694/2229) = 1.413506`
- Atribut tersedia: `Level`, `Type`, `Quota`, `Discipline`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 1.413353 | 0.000153 | 0.776703 | 0.000197 | Tidak |
| `Type` | 1.407462 | 0.006044 | 1.939199 | 0.003117 | Tidak |
| `Quota` | 1.413484 | 0.000021 | 0.999047 | 0.000021 | Tidak |
| `Discipline` | 0.642215 | 0.771291 | 1.998638 | 0.385908 | Ya |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 1718 | 0.770749 | dilepaskan=934, dipertahankan=254, dipertimbangkan=530 | 1.409155 |
| `junior` | 511 | 0.229251 | dilepaskan=269, dipertahankan=78, dipertimbangkan=164 | 1.427467 |

- Weighted entropy: `H(Level|S) = (1718/2229) × 1.409155 + (511/2229) × 1.427467 = 1.413353`
- Gain: `Gain(S,Level) = 1.413506 - 1.413353 = 0.000153`
- Split info: `SplitInfo(S,Level) = -(1718/2229) log2(1718/2229) - (511/2229) log2(511/2229) = 0.776703`
- Gain ratio: `GainRatio(S,Level) = 0.000153 / 0.776703 = 0.000197`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `tetap` | 918 | 0.411844 | dilepaskan=498, dipertahankan=146, dipertimbangkan=274 | 1.421156 |
| `purna waktu` | 845 | 0.379094 | dilepaskan=447, dipertahankan=125, dipertimbangkan=273 | 1.420450 |
| `paruh waktu` | 138 | 0.061911 | dilepaskan=74, dipertahankan=12, dipertimbangkan=52 | 1.319090 |
| `harian lepas` | 130 | 0.058322 | dilepaskan=69, dipertahankan=23, dipertimbangkan=38 | 1.445819 |
| `kontrak` | 157 | 0.070435 | dilepaskan=87, dipertahankan=22, dipertimbangkan=48 | 1.391934 |
| `masa percobaan` | 20 | 0.008973 | dilepaskan=14, dipertimbangkan=6 | 0.881291 |
| `magang` | 21 | 0.009421 | dilepaskan=14, dipertahankan=4, dipertimbangkan=3 | 1.246705 |

- Weighted entropy: `H(Type|S) = (918/2229) × 1.421156 + (845/2229) × 1.420450 + (138/2229) × 1.319090 + (130/2229) × 1.445819 + (157/2229) × 1.391934 + (20/2229) × 0.881291 + (21/2229) × 1.246705 = 1.407462`
- Gain: `Gain(S,Type) = 1.413506 - 1.407462 = 0.006044`
- Split info: `SplitInfo(S,Type) = -(918/2229) log2(918/2229) - (845/2229) log2(845/2229) - (138/2229) log2(138/2229) - (130/2229) log2(130/2229) - (157/2229) log2(157/2229) - (20/2229) log2(20/2229) - (21/2229) log2(21/2229) = 1.939199`
- Gain ratio: `GainRatio(S,Type) = 0.006044 / 1.939199 = 0.003117`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `banyak` | 1074 | 0.481830 | dilepaskan=582, dipertahankan=158, dipertimbangkan=334 | 1.409791 |
| `kurang` | 1155 | 0.518170 | dilepaskan=621, dipertahankan=174, dipertimbangkan=360 | 1.416918 |

- Weighted entropy: `H(Quota|S) = (1074/2229) × 1.409791 + (1155/2229) × 1.416918 = 1.413484`
- Gain: `Gain(S,Quota) = 1.413506 - 1.413484 = 0.000021`
- Split info: `SplitInfo(S,Quota) = -(1074/2229) log2(1074/2229) - (1155/2229) log2(1155/2229) = 0.999047`
- Gain ratio: `GainRatio(S,Quota) = 0.000021 / 0.999047 = 0.000021`

#### Atribut `Discipline`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `Tidak Ada` | 591 | 0.265141 | dilepaskan=57, dipertahankan=164, dipertimbangkan=370 | 1.261626 |
| `Berat` | 569 | 0.255271 | dilepaskan=569 | 0.000000 |
| `Ringan` | 539 | 0.241812 | dilepaskan=47, dipertahankan=168, dipertimbangkan=324 | 1.272497 |
| `Sedang` | 530 | 0.237775 | dilepaskan=530 | 0.000000 |

- Weighted entropy: `H(Discipline|S) = (591/2229) × 1.261626 + (569/2229) × 0.000000 + (539/2229) × 1.272497 + (530/2229) × 0.000000 = 0.642215`
- Gain: `Gain(S,Discipline) = 1.413506 - 0.642215 = 0.771291`
- Split info: `SplitInfo(S,Discipline) = -(591/2229) log2(591/2229) - (569/2229) log2(569/2229) - (539/2229) log2(539/2229) - (530/2229) log2(530/2229) = 1.998638`
- Gain ratio: `GainRatio(S,Discipline) = 0.771291 / 1.998638 = 0.385908`

### Keputusan split

- Atribut terpilih: `Discipline`
- Gain model final: `0.771291`
- Gain ratio model final: `0.385908`
- Split info model final: `1.998638`

## Node N28

- Tipe node: `leaf`
- Jalur: `Performance = Tinggi AND Absence = Kurang AND Discipline = Tidak Ada`
- Jumlah data: `591`
- Distribusi kelas: `dilepaskan=57, dipertahankan=164, dipertimbangkan=370`
- Entropy node: `H(S_N28) = -(57/591) log2(57/591) - (164/591) log2(164/591) - (370/591) log2(370/591) = 1.261626`
- Atribut tersedia: `Level`, `Type`, `Quota`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 1.261295 | 0.000331 | 0.789824 | 0.000419 | Tidak |
| `Type` | 1.245612 | 0.016014 | 1.939238 | 0.008258 | Tidak |
| `Quota` | 1.261200 | 0.000426 | 0.998262 | 0.000427 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 451 | 0.763113 | dilepaskan=45, dipertahankan=124, dipertimbangkan=282 | 1.267522 |
| `junior` | 140 | 0.236887 | dilepaskan=12, dipertahankan=40, dipertimbangkan=88 | 1.241235 |

- Weighted entropy: `H(Level|S) = (451/591) × 1.267522 + (140/591) × 1.241235 = 1.261295`
- Gain: `Gain(S,Level) = 1.261626 - 1.261295 = 0.000331`
- Split info: `SplitInfo(S,Level) = -(451/591) log2(451/591) - (140/591) log2(140/591) = 0.789824`
- Gain ratio: `GainRatio(S,Level) = 0.000331 / 0.789824 = 0.000419`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `tetap` | 231 | 0.390863 | dilepaskan=20, dipertahankan=70, dipertimbangkan=141 | 1.262290 |
| `purna waktu` | 229 | 0.387479 | dilepaskan=21, dipertahankan=63, dipertimbangkan=145 | 1.245780 |
| `paruh waktu` | 42 | 0.071066 | dilepaskan=6, dipertahankan=5, dipertimbangkan=31 | 1.089948 |
| `masa percobaan` | 3 | 0.005076 | dipertimbangkan=3 | 0.000000 |
| `harian lepas` | 40 | 0.067682 | dilepaskan=4, dipertahankan=10, dipertimbangkan=26 | 1.236160 |
| `kontrak` | 44 | 0.074450 | dilepaskan=6, dipertahankan=15, dipertimbangkan=23 | 1.410453 |
| `magang` | 2 | 0.003384 | dipertahankan=1, dipertimbangkan=1 | 1.000000 |

- Weighted entropy: `H(Type|S) = (231/591) × 1.262290 + (229/591) × 1.245780 + (42/591) × 1.089948 + (3/591) × 0.000000 + (40/591) × 1.236160 + (44/591) × 1.410453 + (2/591) × 1.000000 = 1.245612`
- Gain: `Gain(S,Type) = 1.261626 - 1.245612 = 0.016014`
- Split info: `SplitInfo(S,Type) = -(231/591) log2(231/591) - (229/591) log2(229/591) - (42/591) log2(42/591) - (3/591) log2(3/591) - (40/591) log2(40/591) - (44/591) log2(44/591) - (2/591) log2(2/591) = 1.939238`
- Gain ratio: `GainRatio(S,Type) = 0.016014 / 1.939238 = 0.008258`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `banyak` | 281 | 0.475465 | dilepaskan=26, dipertahankan=81, dipertimbangkan=174 | 1.263211 |
| `kurang` | 310 | 0.524535 | dilepaskan=31, dipertahankan=83, dipertimbangkan=196 | 1.259378 |

- Weighted entropy: `H(Quota|S) = (281/591) × 1.263211 + (310/591) × 1.259378 = 1.261200`
- Gain: `Gain(S,Quota) = 1.261626 - 1.261200 = 0.000426`
- Split info: `SplitInfo(S,Quota) = -(281/591) log2(281/591) - (310/591) log2(310/591) = 0.998262`
- Gain ratio: `GainRatio(S,Quota) = 0.000426 / 0.998262 = 0.000427`

### Status akhir node

- Label daun: `dipertimbangkan`
- Alasan berhenti: `pruned_to_leaf`
- Catatan: subset ini masih memiliki kandidat split, tetapi subtree diganti menjadi daun saat tahap pruning karena model akhir yang dipakai aplikasi lebih baik dalam estimasi error.

## Node N29

- Tipe node: `leaf`
- Jalur: `Performance = Tinggi AND Absence = Kurang AND Discipline = Berat`
- Jumlah data: `569`
- Distribusi kelas: `dilepaskan=569`
- Entropy node: `H(S_N29) = -(569/569) log2(569/569) = 0.000000`
- Atribut tersedia: `Level`, `Type`, `Quota`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 0.000000 | 0.000000 | 0.765965 | 0.000000 | Tidak |
| `Type` | 0.000000 | 0.000000 | 1.956707 | 0.000000 | Tidak |
| `Quota` | 0.000000 | 0.000000 | 0.996251 | 0.000000 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 442 | 0.776801 | dilepaskan=442 | 0.000000 |
| `junior` | 127 | 0.223199 | dilepaskan=127 | 0.000000 |

- Weighted entropy: `H(Level|S) = (442/569) × 0.000000 + (127/569) × 0.000000 = 0.000000`
- Gain: `Gain(S,Level) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Level) = -(442/569) log2(442/569) - (127/569) log2(127/569) = 0.765965`
- Gain ratio: `GainRatio(S,Level) = 0.000000 / 0.765965 = 0.000000`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `purna waktu` | 208 | 0.365554 | dilepaskan=208 | 0.000000 |
| `tetap` | 242 | 0.425308 | dilepaskan=242 | 0.000000 |
| `paruh waktu` | 33 | 0.057996 | dilepaskan=33 | 0.000000 |
| `harian lepas` | 34 | 0.059754 | dilepaskan=34 | 0.000000 |
| `kontrak` | 37 | 0.065026 | dilepaskan=37 | 0.000000 |
| `magang` | 6 | 0.010545 | dilepaskan=6 | 0.000000 |
| `masa percobaan` | 9 | 0.015817 | dilepaskan=9 | 0.000000 |

- Weighted entropy: `H(Type|S) = (208/569) × 0.000000 + (242/569) × 0.000000 + (33/569) × 0.000000 + (34/569) × 0.000000 + (37/569) × 0.000000 + (6/569) × 0.000000 + (9/569) × 0.000000 = 0.000000`
- Gain: `Gain(S,Type) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Type) = -(208/569) log2(208/569) - (242/569) log2(242/569) - (33/569) log2(33/569) - (34/569) log2(34/569) - (37/569) log2(37/569) - (6/569) log2(6/569) - (9/569) log2(9/569) = 1.956707`
- Gain ratio: `GainRatio(S,Type) = 0.000000 / 1.956707 = 0.000000`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 305 | 0.536028 | dilepaskan=305 | 0.000000 |
| `banyak` | 264 | 0.463972 | dilepaskan=264 | 0.000000 |

- Weighted entropy: `H(Quota|S) = (305/569) × 0.000000 + (264/569) × 0.000000 = 0.000000`
- Gain: `Gain(S,Quota) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Quota) = -(305/569) log2(305/569) - (264/569) log2(264/569) = 0.996251`
- Gain ratio: `GainRatio(S,Quota) = 0.000000 / 0.996251 = 0.000000`

### Status akhir node

- Label daun: `dilepaskan`
- Alasan berhenti: `pure_node`
- Catatan: node sudah murni, sehingga entropy = 0 dan tidak perlu split lanjutan.

## Node N30

- Tipe node: `leaf`
- Jalur: `Performance = Tinggi AND Absence = Kurang AND Discipline = Ringan`
- Jumlah data: `539`
- Distribusi kelas: `dilepaskan=47, dipertahankan=168, dipertimbangkan=324`
- Entropy node: `H(S_N30) = -(47/539) log2(47/539) - (168/539) log2(168/539) - (324/539) log2(324/539) = 1.272497`
- Atribut tersedia: `Level`, `Type`, `Quota`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 1.272263 | 0.000234 | 0.784519 | 0.000298 | Tidak |
| `Type` | 1.255105 | 0.017392 | 1.888838 | 0.009208 | Tidak |
| `Quota` | 1.270574 | 0.001923 | 0.999580 | 0.001924 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 413 | 0.766234 | dilepaskan=35, dipertahankan=130, dipertimbangkan=248 | 1.268513 |
| `junior` | 126 | 0.233766 | dilepaskan=12, dipertahankan=38, dipertimbangkan=76 | 1.284555 |

- Weighted entropy: `H(Level|S) = (413/539) × 1.268513 + (126/539) × 1.284555 = 1.272263`
- Gain: `Gain(S,Level) = 1.272497 - 1.272263 = 0.000234`
- Split info: `SplitInfo(S,Level) = -(413/539) log2(413/539) - (126/539) log2(126/539) = 0.784519`
- Gain ratio: `GainRatio(S,Level) = 0.000234 / 0.784519 = 0.000298`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `purna waktu` | 206 | 0.382189 | dilepaskan=16, dipertahankan=62, dipertimbangkan=128 | 1.234267 |
| `tetap` | 230 | 0.426716 | dilepaskan=21, dipertahankan=76, dipertimbangkan=133 | 1.300126 |
| `harian lepas` | 27 | 0.050093 | dilepaskan=2, dipertahankan=13, dipertimbangkan=12 | 1.305804 |
| `paruh waktu` | 31 | 0.057514 | dilepaskan=3, dipertahankan=7, dipertimbangkan=21 | 1.191453 |
| `kontrak` | 35 | 0.064935 | dilepaskan=3, dipertahankan=7, dipertimbangkan=25 | 1.114918 |
| `magang` | 6 | 0.011132 | dilepaskan=1, dipertahankan=3, dipertimbangkan=2 | 1.459148 |
| `masa percobaan` | 4 | 0.007421 | dilepaskan=1, dipertimbangkan=3 | 0.811278 |

- Weighted entropy: `H(Type|S) = (206/539) × 1.234267 + (230/539) × 1.300126 + (27/539) × 1.305804 + (31/539) × 1.191453 + (35/539) × 1.114918 + (6/539) × 1.459148 + (4/539) × 0.811278 = 1.255105`
- Gain: `Gain(S,Type) = 1.272497 - 1.255105 = 0.017392`
- Split info: `SplitInfo(S,Type) = -(206/539) log2(206/539) - (230/539) log2(230/539) - (27/539) log2(27/539) - (31/539) log2(31/539) - (35/539) log2(35/539) - (6/539) log2(6/539) - (4/539) log2(4/539) = 1.888838`
- Gain ratio: `GainRatio(S,Type) = 0.017392 / 1.888838 = 0.009208`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 276 | 0.512059 | dilepaskan=21, dipertahankan=91, dipertimbangkan=164 | 1.256762 |
| `banyak` | 263 | 0.487941 | dilepaskan=26, dipertahankan=77, dipertimbangkan=160 | 1.285069 |

- Weighted entropy: `H(Quota|S) = (276/539) × 1.256762 + (263/539) × 1.285069 = 1.270574`
- Gain: `Gain(S,Quota) = 1.272497 - 1.270574 = 0.001923`
- Split info: `SplitInfo(S,Quota) = -(276/539) log2(276/539) - (263/539) log2(263/539) = 0.999580`
- Gain ratio: `GainRatio(S,Quota) = 0.001923 / 0.999580 = 0.001924`

### Status akhir node

- Label daun: `dipertimbangkan`
- Alasan berhenti: `pruned_to_leaf`
- Catatan: subset ini masih memiliki kandidat split, tetapi subtree diganti menjadi daun saat tahap pruning karena model akhir yang dipakai aplikasi lebih baik dalam estimasi error.

## Node N31

- Tipe node: `leaf`
- Jalur: `Performance = Tinggi AND Absence = Kurang AND Discipline = Sedang`
- Jumlah data: `530`
- Distribusi kelas: `dilepaskan=530`
- Entropy node: `H(S_N31) = -(530/530) log2(530/530) = 0.000000`
- Atribut tersedia: `Level`, `Type`, `Quota`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 0.000000 | 0.000000 | 0.764962 | 0.000000 | Tidak |
| `Type` | 0.000000 | 0.000000 | 1.953598 | 0.000000 | Tidak |
| `Quota` | 0.000000 | 0.000000 | 0.999990 | 0.000000 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 412 | 0.777358 | dilepaskan=412 | 0.000000 |
| `junior` | 118 | 0.222642 | dilepaskan=118 | 0.000000 |

- Weighted entropy: `H(Level|S) = (412/530) × 0.000000 + (118/530) × 0.000000 = 0.000000`
- Gain: `Gain(S,Level) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Level) = -(412/530) log2(412/530) - (118/530) log2(118/530) = 0.764962`
- Gain ratio: `GainRatio(S,Level) = 0.000000 / 0.764962 = 0.000000`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `purna waktu` | 202 | 0.381132 | dilepaskan=202 | 0.000000 |
| `harian lepas` | 29 | 0.054717 | dilepaskan=29 | 0.000000 |
| `tetap` | 215 | 0.405660 | dilepaskan=215 | 0.000000 |
| `kontrak` | 41 | 0.077358 | dilepaskan=41 | 0.000000 |
| `magang` | 7 | 0.013208 | dilepaskan=7 | 0.000000 |
| `paruh waktu` | 32 | 0.060377 | dilepaskan=32 | 0.000000 |
| `masa percobaan` | 4 | 0.007547 | dilepaskan=4 | 0.000000 |

- Weighted entropy: `H(Type|S) = (202/530) × 0.000000 + (29/530) × 0.000000 + (215/530) × 0.000000 + (41/530) × 0.000000 + (7/530) × 0.000000 + (32/530) × 0.000000 + (4/530) × 0.000000 = 0.000000`
- Gain: `Gain(S,Type) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Type) = -(202/530) log2(202/530) - (29/530) log2(29/530) - (215/530) log2(215/530) - (41/530) log2(41/530) - (7/530) log2(7/530) - (32/530) log2(32/530) - (4/530) log2(4/530) = 1.953598`
- Gain ratio: `GainRatio(S,Type) = 0.000000 / 1.953598 = 0.000000`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `banyak` | 266 | 0.501887 | dilepaskan=266 | 0.000000 |
| `kurang` | 264 | 0.498113 | dilepaskan=264 | 0.000000 |

- Weighted entropy: `H(Quota|S) = (266/530) × 0.000000 + (264/530) × 0.000000 = 0.000000`
- Gain: `Gain(S,Quota) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Quota) = -(266/530) log2(266/530) - (264/530) log2(264/530) = 0.999990`
- Gain ratio: `GainRatio(S,Quota) = 0.000000 / 0.999990 = 0.000000`

### Status akhir node

- Label daun: `dilepaskan`
- Alasan berhenti: `pure_node`
- Catatan: node sudah murni, sehingga entropy = 0 dan tidak perlu split lanjutan.

## Node N32

- Tipe node: `decision`
- Jalur: `Performance = Tinggi AND Absence = Cukup`
- Jumlah data: `2253`
- Distribusi kelas: `dilepaskan=98, dipertahankan=1470, dipertimbangkan=685`
- Entropy node: `H(S_N32) = -(98/2253) log2(98/2253) - (1470/2253) log2(1470/2253) - (685/2253) log2(685/2253) = 1.120913`
- Atribut tersedia: `Level`, `Type`, `Quota`, `Discipline`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 1.119186 | 0.001727 | 0.807564 | 0.002139 | Tidak |
| `Type` | 1.116198 | 0.004715 | 1.940760 | 0.002429 | Tidak |
| `Quota` | 1.120459 | 0.000454 | 0.999067 | 0.000455 | Tidak |
| `Discipline` | 0.608810 | 0.512103 | 1.996894 | 0.256450 | Ya |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 1695 | 0.752330 | dilepaskan=73, dipertahankan=1085, dipertimbangkan=537 | 1.132753 |
| `junior` | 558 | 0.247670 | dilepaskan=25, dipertahankan=385, dipertimbangkan=148 | 1.077973 |

- Weighted entropy: `H(Level|S) = (1695/2253) × 1.132753 + (558/2253) × 1.077973 = 1.119186`
- Gain: `Gain(S,Level) = 1.120913 - 1.119186 = 0.001727`
- Split info: `SplitInfo(S,Level) = -(1695/2253) log2(1695/2253) - (558/2253) log2(558/2253) = 0.807564`
- Gain ratio: `GainRatio(S,Level) = 0.001727 / 0.807564 = 0.002139`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `tetap` | 888 | 0.394141 | dilepaskan=37, dipertahankan=574, dipertimbangkan=277 | 1.122217 |
| `purna waktu` | 874 | 0.387927 | dilepaskan=36, dipertahankan=560, dipertimbangkan=278 | 1.126659 |
| `harian lepas` | 142 | 0.063027 | dilepaskan=9, dipertahankan=87, dipertimbangkan=46 | 1.212076 |
| `kontrak` | 177 | 0.078562 | dilepaskan=6, dipertahankan=125, dipertimbangkan=46 | 1.025139 |
| `masa percobaan` | 19 | 0.008433 | dilepaskan=2, dipertahankan=15, dipertimbangkan=2 | 0.953014 |
| `paruh waktu` | 145 | 0.064359 | dilepaskan=8, dipertahankan=103, dipertimbangkan=34 | 1.071748 |
| `magang` | 8 | 0.003551 | dipertahankan=6, dipertimbangkan=2 | 0.811278 |

- Weighted entropy: `H(Type|S) = (888/2253) × 1.122217 + (874/2253) × 1.126659 + (142/2253) × 1.212076 + (177/2253) × 1.025139 + (19/2253) × 0.953014 + (145/2253) × 1.071748 + (8/2253) × 0.811278 = 1.116198`
- Gain: `Gain(S,Type) = 1.120913 - 1.116198 = 0.004715`
- Split info: `SplitInfo(S,Type) = -(888/2253) log2(888/2253) - (874/2253) log2(874/2253) - (142/2253) log2(142/2253) - (177/2253) log2(177/2253) - (19/2253) log2(19/2253) - (145/2253) log2(145/2253) - (8/2253) log2(8/2253) = 1.940760`
- Gain ratio: `GainRatio(S,Type) = 0.004715 / 1.940760 = 0.002429`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 1086 | 0.482024 | dilepaskan=53, dipertahankan=705, dipertimbangkan=328 | 1.138952 |
| `banyak` | 1167 | 0.517976 | dilepaskan=45, dipertahankan=765, dipertimbangkan=357 | 1.103249 |

- Weighted entropy: `H(Quota|S) = (1086/2253) × 1.138952 + (1167/2253) × 1.103249 = 1.120459`
- Gain: `Gain(S,Quota) = 1.120913 - 1.120459 = 0.000454`
- Split info: `SplitInfo(S,Quota) = -(1086/2253) log2(1086/2253) - (1167/2253) log2(1167/2253) = 0.999067`
- Gain ratio: `GainRatio(S,Quota) = 0.000454 / 0.999067 = 0.000455`

#### Atribut `Discipline`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `Ringan` | 555 | 0.246338 | dipertahankan=555 | 0.000000 |
| `Sedang` | 507 | 0.225033 | dilepaskan=46, dipertahankan=142, dipertimbangkan=319 | 1.248953 |
| `Berat` | 589 | 0.261429 | dilepaskan=52, dipertahankan=171, dipertimbangkan=366 | 1.253700 |
| `Tidak Ada` | 602 | 0.267199 | dipertahankan=602 | 0.000000 |

- Weighted entropy: `H(Discipline|S) = (555/2253) × 0.000000 + (507/2253) × 1.248953 + (589/2253) × 1.253700 + (602/2253) × 0.000000 = 0.608810`
- Gain: `Gain(S,Discipline) = 1.120913 - 0.608810 = 0.512103`
- Split info: `SplitInfo(S,Discipline) = -(555/2253) log2(555/2253) - (507/2253) log2(507/2253) - (589/2253) log2(589/2253) - (602/2253) log2(602/2253) = 1.996894`
- Gain ratio: `GainRatio(S,Discipline) = 0.512103 / 1.996894 = 0.256450`

### Keputusan split

- Atribut terpilih: `Discipline`
- Gain model final: `0.512103`
- Gain ratio model final: `0.256450`
- Split info model final: `1.996894`

## Node N33

- Tipe node: `leaf`
- Jalur: `Performance = Tinggi AND Absence = Cukup AND Discipline = Ringan`
- Jumlah data: `555`
- Distribusi kelas: `dipertahankan=555`
- Entropy node: `H(S_N33) = -(555/555) log2(555/555) = 0.000000`
- Atribut tersedia: `Level`, `Type`, `Quota`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 0.000000 | 0.000000 | 0.839258 | 0.000000 | Tidak |
| `Type` | 0.000000 | 0.000000 | 1.992146 | 0.000000 | Tidak |
| `Quota` | 0.000000 | 0.000000 | 0.999154 | 0.000000 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 406 | 0.731532 | dipertahankan=406 | 0.000000 |
| `junior` | 149 | 0.268468 | dipertahankan=149 | 0.000000 |

- Weighted entropy: `H(Level|S) = (406/555) × 0.000000 + (149/555) × 0.000000 = 0.000000`
- Gain: `Gain(S,Level) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Level) = -(406/555) log2(406/555) - (149/555) log2(149/555) = 0.839258`
- Gain ratio: `GainRatio(S,Level) = 0.000000 / 0.839258 = 0.000000`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `tetap` | 203 | 0.365766 | dipertahankan=203 | 0.000000 |
| `harian lepas` | 37 | 0.066667 | dipertahankan=37 | 0.000000 |
| `purna waktu` | 220 | 0.396396 | dipertahankan=220 | 0.000000 |
| `kontrak` | 45 | 0.081081 | dipertahankan=45 | 0.000000 |
| `paruh waktu` | 43 | 0.077477 | dipertahankan=43 | 0.000000 |
| `magang` | 3 | 0.005405 | dipertahankan=3 | 0.000000 |
| `masa percobaan` | 4 | 0.007207 | dipertahankan=4 | 0.000000 |

- Weighted entropy: `H(Type|S) = (203/555) × 0.000000 + (37/555) × 0.000000 + (220/555) × 0.000000 + (45/555) × 0.000000 + (43/555) × 0.000000 + (3/555) × 0.000000 + (4/555) × 0.000000 = 0.000000`
- Gain: `Gain(S,Type) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Type) = -(203/555) log2(203/555) - (37/555) log2(37/555) - (220/555) log2(220/555) - (45/555) log2(45/555) - (43/555) log2(43/555) - (3/555) log2(3/555) - (4/555) log2(4/555) = 1.992146`
- Gain ratio: `GainRatio(S,Type) = 0.000000 / 1.992146 = 0.000000`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 268 | 0.482883 | dipertahankan=268 | 0.000000 |
| `banyak` | 287 | 0.517117 | dipertahankan=287 | 0.000000 |

- Weighted entropy: `H(Quota|S) = (268/555) × 0.000000 + (287/555) × 0.000000 = 0.000000`
- Gain: `Gain(S,Quota) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Quota) = -(268/555) log2(268/555) - (287/555) log2(287/555) = 0.999154`
- Gain ratio: `GainRatio(S,Quota) = 0.000000 / 0.999154 = 0.000000`

### Status akhir node

- Label daun: `dipertahankan`
- Alasan berhenti: `pure_node`
- Catatan: node sudah murni, sehingga entropy = 0 dan tidak perlu split lanjutan.

## Node N34

- Tipe node: `leaf`
- Jalur: `Performance = Tinggi AND Absence = Cukup AND Discipline = Sedang`
- Jumlah data: `507`
- Distribusi kelas: `dilepaskan=46, dipertahankan=142, dipertimbangkan=319`
- Entropy node: `H(S_N34) = -(46/507) log2(46/507) - (142/507) log2(142/507) - (319/507) log2(319/507) = 1.248953`
- Atribut tersedia: `Level`, `Type`, `Quota`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 1.244208 | 0.004745 | 0.775908 | 0.006116 | Tidak |
| `Type` | 1.239385 | 0.009568 | 1.824800 | 0.005244 | Tidak |
| `Quota` | 1.244115 | 0.004838 | 0.997953 | 0.004848 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 391 | 0.771203 | dilepaskan=35, dipertahankan=102, dipertimbangkan=254 | 1.221669 |
| `junior` | 116 | 0.228797 | dilepaskan=11, dipertahankan=40, dipertimbangkan=65 | 1.320181 |

- Weighted entropy: `H(Level|S) = (391/507) × 1.221669 + (116/507) × 1.320181 = 1.244208`
- Gain: `Gain(S,Level) = 1.248953 - 1.244208 = 0.004745`
- Split info: `SplitInfo(S,Level) = -(391/507) log2(391/507) - (116/507) log2(116/507) = 0.775908`
- Gain ratio: `GainRatio(S,Level) = 0.004745 / 0.775908 = 0.006116`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `purna waktu` | 219 | 0.431953 | dilepaskan=18, dipertahankan=59, dipertimbangkan=142 | 1.211323 |
| `harian lepas` | 35 | 0.069034 | dilepaskan=6, dipertahankan=9, dipertimbangkan=20 | 1.401350 |
| `tetap` | 190 | 0.374753 | dilepaskan=16, dipertahankan=53, dipertimbangkan=121 | 1.229002 |
| `kontrak` | 39 | 0.076923 | dilepaskan=4, dipertahankan=11, dipertimbangkan=24 | 1.283022 |
| `paruh waktu` | 23 | 0.045365 | dilepaskan=2, dipertahankan=9, dipertimbangkan=12 | 1.325785 |
| `magang` | 1 | 0.001972 | dipertahankan=1 | 0.000000 |

- Weighted entropy: `H(Type|S) = (219/507) × 1.211323 + (35/507) × 1.401350 + (190/507) × 1.229002 + (39/507) × 1.283022 + (23/507) × 1.325785 + (1/507) × 0.000000 = 1.239385`
- Gain: `Gain(S,Type) = 1.248953 - 1.239385 = 0.009568`
- Split info: `SplitInfo(S,Type) = -(219/507) log2(219/507) - (35/507) log2(35/507) - (190/507) log2(190/507) - (39/507) log2(39/507) - (23/507) log2(23/507) - (1/507) log2(1/507) = 1.824800`
- Gain ratio: `GainRatio(S,Type) = 0.009568 / 1.824800 = 0.005244`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `banyak` | 267 | 0.526627 | dilepaskan=22, dipertahankan=67, dipertimbangkan=178 | 1.187228 |
| `kurang` | 240 | 0.473373 | dilepaskan=24, dipertahankan=75, dipertimbangkan=141 | 1.307402 |

- Weighted entropy: `H(Quota|S) = (267/507) × 1.187228 + (240/507) × 1.307402 = 1.244115`
- Gain: `Gain(S,Quota) = 1.248953 - 1.244115 = 0.004838`
- Split info: `SplitInfo(S,Quota) = -(267/507) log2(267/507) - (240/507) log2(240/507) = 0.997953`
- Gain ratio: `GainRatio(S,Quota) = 0.004838 / 0.997953 = 0.004848`

### Status akhir node

- Label daun: `dipertimbangkan`
- Alasan berhenti: `pruned_to_leaf`
- Catatan: subset ini masih memiliki kandidat split, tetapi subtree diganti menjadi daun saat tahap pruning karena model akhir yang dipakai aplikasi lebih baik dalam estimasi error.

## Node N35

- Tipe node: `leaf`
- Jalur: `Performance = Tinggi AND Absence = Cukup AND Discipline = Berat`
- Jumlah data: `589`
- Distribusi kelas: `dilepaskan=52, dipertahankan=171, dipertimbangkan=366`
- Entropy node: `H(S_N35) = -(52/589) log2(52/589) - (171/589) log2(171/589) - (366/589) log2(366/589) = 1.253700`
- Atribut tersedia: `Level`, `Type`, `Quota`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 1.250320 | 0.003379 | 0.810605 | 0.004169 | Tidak |
| `Type` | 1.238650 | 0.015050 | 1.943116 | 0.007745 | Tidak |
| `Quota` | 1.250097 | 0.003603 | 0.999948 | 0.003603 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `junior` | 147 | 0.249576 | dilepaskan=14, dipertahankan=50, dipertimbangkan=83 | 1.317876 |
| `senior` | 442 | 0.750424 | dilepaskan=38, dipertahankan=121, dipertimbangkan=283 | 1.227853 |

- Weighted entropy: `H(Level|S) = (147/589) × 1.317876 + (442/589) × 1.227853 = 1.250320`
- Gain: `Gain(S,Level) = 1.253700 - 1.250320 = 0.003379`
- Split info: `SplitInfo(S,Level) = -(147/589) log2(147/589) - (442/589) log2(442/589) = 0.810605`
- Gain ratio: `GainRatio(S,Level) = 0.003379 / 0.810605 = 0.004169`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `harian lepas` | 43 | 0.073005 | dilepaskan=3, dipertahankan=14, dipertimbangkan=26 | 1.233956 |
| `purna waktu` | 207 | 0.351443 | dilepaskan=18, dipertahankan=53, dipertimbangkan=136 | 1.207818 |
| `tetap` | 252 | 0.427844 | dilepaskan=21, dipertahankan=75, dipertimbangkan=156 | 1.247427 |
| `kontrak` | 41 | 0.069610 | dilepaskan=2, dipertahankan=17, dipertimbangkan=22 | 1.221104 |
| `masa percobaan` | 5 | 0.008489 | dilepaskan=2, dipertahankan=1, dipertimbangkan=2 | 1.521928 |
| `paruh waktu` | 39 | 0.066214 | dilepaskan=6, dipertahankan=11, dipertimbangkan=22 | 1.396402 |
| `magang` | 2 | 0.003396 | dipertimbangkan=2 | 0.000000 |

- Weighted entropy: `H(Type|S) = (43/589) × 1.233956 + (207/589) × 1.207818 + (252/589) × 1.247427 + (41/589) × 1.221104 + (5/589) × 1.521928 + (39/589) × 1.396402 + (2/589) × 0.000000 = 1.238650`
- Gain: `Gain(S,Type) = 1.253700 - 1.238650 = 0.015050`
- Split info: `SplitInfo(S,Type) = -(43/589) log2(43/589) - (207/589) log2(207/589) - (252/589) log2(252/589) - (41/589) log2(41/589) - (5/589) log2(5/589) - (39/589) log2(39/589) - (2/589) log2(2/589) = 1.943116`
- Gain ratio: `GainRatio(S,Type) = 0.015050 / 1.943116 = 0.007745`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 292 | 0.495756 | dilepaskan=29, dipertahankan=76, dipertimbangkan=187 | 1.248067 |
| `banyak` | 297 | 0.504244 | dilepaskan=23, dipertahankan=95, dipertimbangkan=179 | 1.252093 |

- Weighted entropy: `H(Quota|S) = (292/589) × 1.248067 + (297/589) × 1.252093 = 1.250097`
- Gain: `Gain(S,Quota) = 1.253700 - 1.250097 = 0.003603`
- Split info: `SplitInfo(S,Quota) = -(292/589) log2(292/589) - (297/589) log2(297/589) = 0.999948`
- Gain ratio: `GainRatio(S,Quota) = 0.003603 / 0.999948 = 0.003603`

### Status akhir node

- Label daun: `dipertimbangkan`
- Alasan berhenti: `pruned_to_leaf`
- Catatan: subset ini masih memiliki kandidat split, tetapi subtree diganti menjadi daun saat tahap pruning karena model akhir yang dipakai aplikasi lebih baik dalam estimasi error.

## Node N36

- Tipe node: `leaf`
- Jalur: `Performance = Tinggi AND Absence = Cukup AND Discipline = Tidak Ada`
- Jumlah data: `602`
- Distribusi kelas: `dipertahankan=602`
- Entropy node: `H(S_N36) = -(602/602) log2(602/602) = 0.000000`
- Atribut tersedia: `Level`, `Type`, `Quota`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 0.000000 | 0.000000 | 0.799214 | 0.000000 | Tidak |
| `Type` | 0.000000 | 0.000000 | 1.950348 | 0.000000 | Tidak |
| `Quota` | 0.000000 | 0.000000 | 0.998208 | 0.000000 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 456 | 0.757475 | dipertahankan=456 | 0.000000 |
| `junior` | 146 | 0.242525 | dipertahankan=146 | 0.000000 |

- Weighted entropy: `H(Level|S) = (456/602) × 0.000000 + (146/602) × 0.000000 = 0.000000`
- Gain: `Gain(S,Level) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Level) = -(456/602) log2(456/602) - (146/602) log2(146/602) = 0.799214`
- Gain ratio: `GainRatio(S,Level) = 0.000000 / 0.799214 = 0.000000`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `purna waktu` | 228 | 0.378738 | dipertahankan=228 | 0.000000 |
| `tetap` | 243 | 0.403654 | dipertahankan=243 | 0.000000 |
| `harian lepas` | 27 | 0.044850 | dipertahankan=27 | 0.000000 |
| `paruh waktu` | 40 | 0.066445 | dipertahankan=40 | 0.000000 |
| `masa percobaan` | 10 | 0.016611 | dipertahankan=10 | 0.000000 |
| `kontrak` | 52 | 0.086379 | dipertahankan=52 | 0.000000 |
| `magang` | 2 | 0.003322 | dipertahankan=2 | 0.000000 |

- Weighted entropy: `H(Type|S) = (228/602) × 0.000000 + (243/602) × 0.000000 + (27/602) × 0.000000 + (40/602) × 0.000000 + (10/602) × 0.000000 + (52/602) × 0.000000 + (2/602) × 0.000000 = 0.000000`
- Gain: `Gain(S,Type) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Type) = -(228/602) log2(228/602) - (243/602) log2(243/602) - (27/602) log2(27/602) - (40/602) log2(40/602) - (10/602) log2(10/602) - (52/602) log2(52/602) - (2/602) log2(2/602) = 1.950348`
- Gain ratio: `GainRatio(S,Type) = 0.000000 / 1.950348 = 0.000000`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 286 | 0.475083 | dipertahankan=286 | 0.000000 |
| `banyak` | 316 | 0.524917 | dipertahankan=316 | 0.000000 |

- Weighted entropy: `H(Quota|S) = (286/602) × 0.000000 + (316/602) × 0.000000 = 0.000000`
- Gain: `Gain(S,Quota) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Quota) = -(286/602) log2(286/602) - (316/602) log2(316/602) = 0.998208`
- Gain ratio: `GainRatio(S,Quota) = 0.000000 / 0.998208 = 0.000000`

### Status akhir node

- Label daun: `dipertahankan`
- Alasan berhenti: `pure_node`
- Catatan: node sudah murni, sehingga entropy = 0 dan tidak perlu split lanjutan.

## Node N37

- Tipe node: `decision`
- Jalur: `Performance = Tinggi AND Absence = Baik`
- Jumlah data: `2240`
- Distribusi kelas: `dilepaskan=49, dipertahankan=1825, dipertimbangkan=366`
- Entropy node: `H(S_N37) = -(49/2240) log2(49/2240) - (1825/2240) log2(1825/2240) - (366/2240) log2(366/2240) = 0.788509`
- Atribut tersedia: `Level`, `Type`, `Quota`, `Discipline`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 0.787300 | 0.001209 | 0.781728 | 0.001547 | Tidak |
| `Type` | 0.784859 | 0.003650 | 1.916353 | 0.001905 | Tidak |
| `Quota` | 0.786940 | 0.001569 | 0.999999 | 0.001569 | Tidak |
| `Discipline` | 0.342492 | 0.446017 | 1.993793 | 0.223703 | Ya |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 1720 | 0.767857 | dilepaskan=35, dipertahankan=1391, dipertimbangkan=294 | 0.797658 |
| `junior` | 520 | 0.232143 | dilepaskan=14, dipertahankan=434, dipertimbangkan=72 | 0.753039 |

- Weighted entropy: `H(Level|S) = (1720/2240) × 0.797658 + (520/2240) × 0.753039 = 0.787300`
- Gain: `Gain(S,Level) = 0.788509 - 0.787300 = 0.001209`
- Split info: `SplitInfo(S,Level) = -(1720/2240) log2(1720/2240) - (520/2240) log2(520/2240) = 0.781728`
- Gain ratio: `GainRatio(S,Level) = 0.001209 / 0.781728 = 0.001547`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `tetap` | 912 | 0.407143 | dilepaskan=22, dipertahankan=753, dipertimbangkan=137 | 0.768650 |
| `purna waktu` | 868 | 0.387500 | dilepaskan=18, dipertahankan=696, dipertimbangkan=154 | 0.814048 |
| `paruh waktu` | 160 | 0.071429 | dilepaskan=6, dipertahankan=132, dipertimbangkan=22 | 0.800195 |
| `harian lepas` | 117 | 0.052232 | dilepaskan=1, dipertahankan=100, dipertimbangkan=16 | 0.644847 |
| `kontrak` | 151 | 0.067411 | dilepaskan=2, dipertahankan=117, dipertimbangkan=32 | 0.842162 |
| `magang` | 16 | 0.007143 | dipertahankan=13, dipertimbangkan=3 | 0.696212 |
| `masa percobaan` | 16 | 0.007143 | dipertahankan=14, dipertimbangkan=2 | 0.543564 |

- Weighted entropy: `H(Type|S) = (912/2240) × 0.768650 + (868/2240) × 0.814048 + (160/2240) × 0.800195 + (117/2240) × 0.644847 + (151/2240) × 0.842162 + (16/2240) × 0.696212 + (16/2240) × 0.543564 = 0.784859`
- Gain: `Gain(S,Type) = 0.788509 - 0.784859 = 0.003650`
- Split info: `SplitInfo(S,Type) = -(912/2240) log2(912/2240) - (868/2240) log2(868/2240) - (160/2240) log2(160/2240) - (117/2240) log2(117/2240) - (151/2240) log2(151/2240) - (16/2240) log2(16/2240) - (16/2240) log2(16/2240) = 1.916353`
- Gain ratio: `GainRatio(S,Type) = 0.003650 / 1.916353 = 0.001905`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 1119 | 0.499554 | dilepaskan=20, dipertahankan=931, dipertimbangkan=168 | 0.735266 |
| `banyak` | 1121 | 0.500446 | dilepaskan=29, dipertahankan=894, dipertimbangkan=198 | 0.838521 |

- Weighted entropy: `H(Quota|S) = (1119/2240) × 0.735266 + (1121/2240) × 0.838521 = 0.786940`
- Gain: `Gain(S,Quota) = 0.788509 - 0.786940 = 0.001569`
- Split info: `SplitInfo(S,Quota) = -(1119/2240) log2(1119/2240) - (1121/2240) log2(1121/2240) = 0.999999`
- Gain ratio: `GainRatio(S,Quota) = 0.001569 / 0.999999 = 0.001569`

#### Atribut `Discipline`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `Berat` | 609 | 0.271875 | dilepaskan=49, dipertahankan=194, dipertimbangkan=366 | 1.259740 |
| `Sedang` | 500 | 0.223214 | dipertahankan=500 | 0.000000 |
| `Tidak Ada` | 614 | 0.274107 | dipertahankan=614 | 0.000000 |
| `Ringan` | 517 | 0.230804 | dipertahankan=517 | 0.000000 |

- Weighted entropy: `H(Discipline|S) = (609/2240) × 1.259740 + (500/2240) × 0.000000 + (614/2240) × 0.000000 + (517/2240) × 0.000000 = 0.342492`
- Gain: `Gain(S,Discipline) = 0.788509 - 0.342492 = 0.446017`
- Split info: `SplitInfo(S,Discipline) = -(609/2240) log2(609/2240) - (500/2240) log2(500/2240) - (614/2240) log2(614/2240) - (517/2240) log2(517/2240) = 1.993793`
- Gain ratio: `GainRatio(S,Discipline) = 0.446017 / 1.993793 = 0.223703`

### Keputusan split

- Atribut terpilih: `Discipline`
- Gain model final: `0.446017`
- Gain ratio model final: `0.223703`
- Split info model final: `1.993793`

## Node N38

- Tipe node: `decision`
- Jalur: `Performance = Tinggi AND Absence = Baik AND Discipline = Berat`
- Jumlah data: `609`
- Distribusi kelas: `dilepaskan=49, dipertahankan=194, dipertimbangkan=366`
- Entropy node: `H(S_N38) = -(49/609) log2(49/609) - (194/609) log2(194/609) - (366/609) log2(366/609) = 1.259740`
- Atribut tersedia: `Level`, `Type`, `Quota`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 1.257357 | 0.002384 | 0.741828 | 0.003213 | Tidak |
| `Type` | 1.244350 | 0.015390 | 1.874188 | 0.008212 | Tidak |
| `Quota` | 1.251044 | 0.008696 | 0.999671 | 0.008699 | Ya |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 481 | 0.789819 | dilepaskan=35, dipertahankan=152, dipertimbangkan=294 | 1.234397 |
| `junior` | 128 | 0.210181 | dilepaskan=14, dipertahankan=42, dipertimbangkan=72 | 1.343634 |

- Weighted entropy: `H(Level|S) = (481/609) × 1.234397 + (128/609) × 1.343634 = 1.257357`
- Gain: `Gain(S,Level) = 1.259740 - 1.257357 = 0.002384`
- Split info: `SplitInfo(S,Level) = -(481/609) log2(481/609) - (128/609) log2(128/609) = 0.741828`
- Gain ratio: `GainRatio(S,Level) = 0.002384 / 0.741828 = 0.003213`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `tetap` | 243 | 0.399015 | dilepaskan=22, dipertahankan=84, dipertimbangkan=137 | 1.309617 |
| `purna waktu` | 245 | 0.402299 | dilepaskan=18, dipertahankan=73, dipertimbangkan=154 | 1.218267 |
| `paruh waktu` | 39 | 0.064039 | dilepaskan=6, dipertahankan=11, dipertimbangkan=22 | 1.396402 |
| `magang` | 3 | 0.004926 | dipertimbangkan=3 | 0.000000 |
| `kontrak` | 48 | 0.078818 | dilepaskan=2, dipertahankan=14, dipertimbangkan=32 | 1.099484 |
| `harian lepas` | 29 | 0.047619 | dilepaskan=1, dipertahankan=12, dipertimbangkan=16 | 1.167652 |
| `masa percobaan` | 2 | 0.003284 | dipertimbangkan=2 | 0.000000 |

- Weighted entropy: `H(Type|S) = (243/609) × 1.309617 + (245/609) × 1.218267 + (39/609) × 1.396402 + (3/609) × 0.000000 + (48/609) × 1.099484 + (29/609) × 1.167652 + (2/609) × 0.000000 = 1.244350`
- Gain: `Gain(S,Type) = 1.259740 - 1.244350 = 0.015390`
- Split info: `SplitInfo(S,Type) = -(243/609) log2(243/609) - (245/609) log2(245/609) - (39/609) log2(39/609) - (3/609) log2(3/609) - (48/609) log2(48/609) - (29/609) log2(29/609) - (2/609) log2(2/609) = 1.874188`
- Gain ratio: `GainRatio(S,Type) = 0.015390 / 1.874188 = 0.008212`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `kurang` | 298 | 0.489327 | dilepaskan=20, dipertahankan=110, dipertimbangkan=168 | 1.258439 |
| `banyak` | 311 | 0.510673 | dilepaskan=29, dipertahankan=84, dipertimbangkan=198 | 1.243958 |

- Weighted entropy: `H(Quota|S) = (298/609) × 1.258439 + (311/609) × 1.243958 = 1.251044`
- Gain: `Gain(S,Quota) = 1.259740 - 1.251044 = 0.008696`
- Split info: `SplitInfo(S,Quota) = -(298/609) log2(298/609) - (311/609) log2(311/609) = 0.999671`
- Gain ratio: `GainRatio(S,Quota) = 0.008696 / 0.999671 = 0.008699`

### Keputusan split

- Atribut terpilih: `Quota`
- Gain model final: `0.008696`
- Gain ratio model final: `0.008699`
- Split info model final: `0.999671`

## Node N39

- Tipe node: `decision`
- Jalur: `Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang`
- Jumlah data: `298`
- Distribusi kelas: `dilepaskan=20, dipertahankan=110, dipertimbangkan=168`
- Entropy node: `H(S_N39) = -(20/298) log2(20/298) - (110/298) log2(110/298) - (168/298) log2(168/298) = 1.258439`
- Atribut tersedia: `Level`, `Type`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 1.251489 | 0.006950 | 0.762854 | 0.009110 | Tidak |
| `Type` | 1.227271 | 0.031168 | 1.823960 | 0.017088 | Ya |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 232 | 0.778523 | dilepaskan=17, dipertahankan=80, dipertimbangkan=135 | 1.260519 |
| `junior` | 66 | 0.221477 | dilepaskan=3, dipertahankan=30, dipertimbangkan=33 | 1.219748 |

- Weighted entropy: `H(Level|S) = (232/298) × 1.260519 + (66/298) × 1.219748 = 1.251489`
- Gain: `Gain(S,Level) = 1.258439 - 1.251489 = 0.006950`
- Split info: `SplitInfo(S,Level) = -(232/298) log2(232/298) - (66/298) log2(66/298) = 0.762854`
- Gain ratio: `GainRatio(S,Level) = 0.006950 / 0.762854 = 0.009110`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `tetap` | 125 | 0.419463 | dilepaskan=9, dipertahankan=44, dipertimbangkan=72 | 1.261953 |
| `purna waktu` | 118 | 0.395973 | dilepaskan=11, dipertahankan=43, dipertimbangkan=64 | 1.328549 |
| `magang` | 2 | 0.006711 | dipertimbangkan=2 | 0.000000 |
| `kontrak` | 22 | 0.073826 | dipertahankan=8, dipertimbangkan=14 | 0.945660 |
| `harian lepas` | 17 | 0.057047 | dipertahankan=7, dipertimbangkan=10 | 0.977418 |
| `paruh waktu` | 14 | 0.046980 | dipertahankan=8, dipertimbangkan=6 | 0.985228 |

- Weighted entropy: `H(Type|S) = (125/298) × 1.261953 + (118/298) × 1.328549 + (2/298) × 0.000000 + (22/298) × 0.945660 + (17/298) × 0.977418 + (14/298) × 0.985228 = 1.227271`
- Gain: `Gain(S,Type) = 1.258439 - 1.227271 = 0.031168`
- Split info: `SplitInfo(S,Type) = -(125/298) log2(125/298) - (118/298) log2(118/298) - (2/298) log2(2/298) - (22/298) log2(22/298) - (17/298) log2(17/298) - (14/298) log2(14/298) = 1.823960`
- Gain ratio: `GainRatio(S,Type) = 0.031168 / 1.823960 = 0.017088`

### Keputusan split

- Atribut terpilih: `Type`
- Gain model final: `0.031168`
- Gain ratio model final: `0.017088`
- Split info model final: `1.823960`

## Node N40

- Tipe node: `decision`
- Jalur: `Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = tetap`
- Jumlah data: `125`
- Distribusi kelas: `dilepaskan=9, dipertahankan=44, dipertimbangkan=72`
- Entropy node: `H(S_N40) = -(9/125) log2(9/125) - (44/125) log2(44/125) - (72/125) log2(72/125) = 1.261953`
- Atribut tersedia: `Level`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 1.238526 | 0.023427 | 0.402179 | 0.058250 | Ya |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 115 | 0.920000 | dilepaskan=7, dipertahankan=39, dipertimbangkan=69 | 1.217052 |
| `junior` | 10 | 0.080000 | dilepaskan=2, dipertahankan=5, dipertimbangkan=3 | 1.485475 |

- Weighted entropy: `H(Level|S) = (115/125) × 1.217052 + (10/125) × 1.485475 = 1.238526`
- Gain: `Gain(S,Level) = 1.261953 - 1.238526 = 0.023427`
- Split info: `SplitInfo(S,Level) = -(115/125) log2(115/125) - (10/125) log2(10/125) = 0.402179`
- Gain ratio: `GainRatio(S,Level) = 0.023427 / 0.402179 = 0.058250`

### Keputusan split

- Atribut terpilih: `Level`
- Gain model final: `0.023427`
- Gain ratio model final: `0.058250`
- Split info model final: `0.402179`

## Node N41

- Tipe node: `leaf`
- Jalur: `Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = tetap AND Level = senior`
- Jumlah data: `115`
- Distribusi kelas: `dilepaskan=7, dipertahankan=39, dipertimbangkan=69`
- Entropy node: `H(S_N41) = -(7/115) log2(7/115) - (39/115) log2(39/115) - (69/115) log2(69/115) = 1.217052`
- Atribut tersedia: ``

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |

### Status akhir node

- Label daun: `dipertimbangkan`
- Alasan berhenti: `no_features_left`
- Catatan: semua atribut pada jalur ini sudah habis dipakai.

## Node N42

- Tipe node: `leaf`
- Jalur: `Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = tetap AND Level = junior`
- Jumlah data: `10`
- Distribusi kelas: `dilepaskan=2, dipertahankan=5, dipertimbangkan=3`
- Entropy node: `H(S_N42) = -(2/10) log2(2/10) - (5/10) log2(5/10) - (3/10) log2(3/10) = 1.485475`
- Atribut tersedia: ``

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |

### Status akhir node

- Label daun: `dipertahankan`
- Alasan berhenti: `no_features_left`
- Catatan: semua atribut pada jalur ini sudah habis dipakai.

## Node N43

- Tipe node: `decision`
- Jalur: `Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = purna waktu`
- Jumlah data: `118`
- Distribusi kelas: `dilepaskan=11, dipertahankan=43, dipertimbangkan=64`
- Entropy node: `H(S_N43) = -(11/118) log2(11/118) - (43/118) log2(43/118) - (64/118) log2(64/118) = 1.328549`
- Atribut tersedia: `Level`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 1.288200 | 0.040349 | 0.594794 | 0.067836 | Ya |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 101 | 0.855932 | dilepaskan=10, dipertahankan=32, dipertimbangkan=59 | 1.308754 |
| `junior` | 17 | 0.144068 | dilepaskan=1, dipertahankan=11, dipertimbangkan=5 | 1.166087 |

- Weighted entropy: `H(Level|S) = (101/118) × 1.308754 + (17/118) × 1.166087 = 1.288200`
- Gain: `Gain(S,Level) = 1.328549 - 1.288200 = 0.040349`
- Split info: `SplitInfo(S,Level) = -(101/118) log2(101/118) - (17/118) log2(17/118) = 0.594794`
- Gain ratio: `GainRatio(S,Level) = 0.040349 / 0.594794 = 0.067836`

### Keputusan split

- Atribut terpilih: `Level`
- Gain model final: `0.040349`
- Gain ratio model final: `0.067836`
- Split info model final: `0.594794`

## Node N44

- Tipe node: `leaf`
- Jalur: `Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = purna waktu AND Level = senior`
- Jumlah data: `101`
- Distribusi kelas: `dilepaskan=10, dipertahankan=32, dipertimbangkan=59`
- Entropy node: `H(S_N44) = -(10/101) log2(10/101) - (32/101) log2(32/101) - (59/101) log2(59/101) = 1.308754`
- Atribut tersedia: ``

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |

### Status akhir node

- Label daun: `dipertimbangkan`
- Alasan berhenti: `no_features_left`
- Catatan: semua atribut pada jalur ini sudah habis dipakai.

## Node N45

- Tipe node: `leaf`
- Jalur: `Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = purna waktu AND Level = junior`
- Jumlah data: `17`
- Distribusi kelas: `dilepaskan=1, dipertahankan=11, dipertimbangkan=5`
- Entropy node: `H(S_N45) = -(1/17) log2(1/17) - (11/17) log2(11/17) - (5/17) log2(5/17) = 1.166087`
- Atribut tersedia: ``

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |

### Status akhir node

- Label daun: `dipertahankan`
- Alasan berhenti: `no_features_left`
- Catatan: semua atribut pada jalur ini sudah habis dipakai.

## Node N46

- Tipe node: `leaf`
- Jalur: `Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = magang`
- Jumlah data: `2`
- Distribusi kelas: `dipertimbangkan=2`
- Entropy node: `H(S_N46) = -(2/2) log2(2/2) = 0.000000`
- Atribut tersedia: `Level`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | — | — | — | — | Tidak |

#### Atribut `Level`
Atribut tidak bisa membelah subset ini (hanya punya 1 nilai unik atau jumlah data tidak cukup).

### Status akhir node

- Label daun: `dipertimbangkan`
- Alasan berhenti: `pure_node`
- Catatan: node sudah murni, sehingga entropy = 0 dan tidak perlu split lanjutan.

## Node N47

- Tipe node: `leaf`
- Jalur: `Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = kontrak`
- Jumlah data: `22`
- Distribusi kelas: `dipertahankan=8, dipertimbangkan=14`
- Entropy node: `H(S_N47) = -(8/22) log2(8/22) - (14/22) log2(14/22) = 0.945660`
- Atribut tersedia: `Level`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 0.944578 | 0.001082 | 0.845351 | 0.001280 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `junior` | 16 | 0.727273 | dipertahankan=6, dipertimbangkan=10 | 0.954434 |
| `senior` | 6 | 0.272727 | dipertahankan=2, dipertimbangkan=4 | 0.918296 |

- Weighted entropy: `H(Level|S) = (16/22) × 0.954434 + (6/22) × 0.918296 = 0.944578`
- Gain: `Gain(S,Level) = 0.945660 - 0.944578 = 0.001082`
- Split info: `SplitInfo(S,Level) = -(16/22) log2(16/22) - (6/22) log2(6/22) = 0.845351`
- Gain ratio: `GainRatio(S,Level) = 0.001082 / 0.845351 = 0.001280`

### Status akhir node

- Label daun: `dipertimbangkan`
- Alasan berhenti: `pruned_to_leaf`
- Catatan: subset ini masih memiliki kandidat split, tetapi subtree diganti menjadi daun saat tahap pruning karena model akhir yang dipakai aplikasi lebih baik dalam estimasi error.

## Node N48

- Tipe node: `leaf`
- Jalur: `Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = harian lepas`
- Jumlah data: `17`
- Distribusi kelas: `dipertahankan=7, dipertimbangkan=10`
- Entropy node: `H(S_N48) = -(7/17) log2(7/17) - (10/17) log2(10/17) = 0.977418`
- Atribut tersedia: `Level`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 0.977246 | 0.000172 | 0.873981 | 0.000197 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `junior` | 12 | 0.705882 | dipertahankan=5, dipertimbangkan=7 | 0.979869 |
| `senior` | 5 | 0.294118 | dipertahankan=2, dipertimbangkan=3 | 0.970951 |

- Weighted entropy: `H(Level|S) = (12/17) × 0.979869 + (5/17) × 0.970951 = 0.977246`
- Gain: `Gain(S,Level) = 0.977418 - 0.977246 = 0.000172`
- Split info: `SplitInfo(S,Level) = -(12/17) log2(12/17) - (5/17) log2(5/17) = 0.873981`
- Gain ratio: `GainRatio(S,Level) = 0.000172 / 0.873981 = 0.000197`

### Status akhir node

- Label daun: `dipertimbangkan`
- Alasan berhenti: `pruned_to_leaf`
- Catatan: subset ini masih memiliki kandidat split, tetapi subtree diganti menjadi daun saat tahap pruning karena model akhir yang dipakai aplikasi lebih baik dalam estimasi error.

## Node N49

- Tipe node: `decision`
- Jalur: `Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = paruh waktu`
- Jumlah data: `14`
- Distribusi kelas: `dipertahankan=8, dipertimbangkan=6`
- Entropy node: `H(S_N49) = -(8/14) log2(8/14) - (6/14) log2(6/14) = 0.985228`
- Atribut tersedia: `Level`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 0.590333 | 0.394895 | 0.940286 | 0.419973 | Ya |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `junior` | 9 | 0.642857 | dipertahankan=3, dipertimbangkan=6 | 0.918296 |
| `senior` | 5 | 0.357143 | dipertahankan=5 | 0.000000 |

- Weighted entropy: `H(Level|S) = (9/14) × 0.918296 + (5/14) × 0.000000 = 0.590333`
- Gain: `Gain(S,Level) = 0.985228 - 0.590333 = 0.394895`
- Split info: `SplitInfo(S,Level) = -(9/14) log2(9/14) - (5/14) log2(5/14) = 0.940286`
- Gain ratio: `GainRatio(S,Level) = 0.394895 / 0.940286 = 0.419973`

### Keputusan split

- Atribut terpilih: `Level`
- Gain model final: `0.394895`
- Gain ratio model final: `0.419973`
- Split info model final: `0.940286`

## Node N50

- Tipe node: `leaf`
- Jalur: `Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = paruh waktu AND Level = junior`
- Jumlah data: `9`
- Distribusi kelas: `dipertahankan=3, dipertimbangkan=6`
- Entropy node: `H(S_N50) = -(3/9) log2(3/9) - (6/9) log2(6/9) = 0.918296`
- Atribut tersedia: ``

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |

### Status akhir node

- Label daun: `dipertimbangkan`
- Alasan berhenti: `no_features_left`
- Catatan: semua atribut pada jalur ini sudah habis dipakai.

## Node N51

- Tipe node: `leaf`
- Jalur: `Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = paruh waktu AND Level = senior`
- Jumlah data: `5`
- Distribusi kelas: `dipertahankan=5`
- Entropy node: `H(S_N51) = -(5/5) log2(5/5) = 0.000000`
- Atribut tersedia: ``

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |

### Status akhir node

- Label daun: `dipertahankan`
- Alasan berhenti: `pure_node`
- Catatan: node sudah murni, sehingga entropy = 0 dan tidak perlu split lanjutan.

## Node N52

- Tipe node: `leaf`
- Jalur: `Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = banyak`
- Jumlah data: `311`
- Distribusi kelas: `dilepaskan=29, dipertahankan=84, dipertimbangkan=198`
- Entropy node: `H(S_N52) = -(29/311) log2(29/311) - (84/311) log2(84/311) - (198/311) log2(198/311) = 1.243958`
- Atribut tersedia: `Level`, `Type`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 1.228151 | 0.015807 | 0.720640 | 0.021935 | Tidak |
| `Type` | 1.201055 | 0.042904 | 1.904429 | 0.022528 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 249 | 0.800643 | dilepaskan=18, dipertahankan=72, dipertimbangkan=159 | 1.204815 |
| `junior` | 62 | 0.199357 | dilepaskan=11, dipertahankan=12, dipertimbangkan=39 | 1.321874 |

- Weighted entropy: `H(Level|S) = (249/311) × 1.204815 + (62/311) × 1.321874 = 1.228151`
- Gain: `Gain(S,Level) = 1.243958 - 1.228151 = 0.015807`
- Split info: `SplitInfo(S,Level) = -(249/311) log2(249/311) - (62/311) log2(62/311) = 0.720640`
- Gain ratio: `GainRatio(S,Level) = 0.015807 / 0.720640 = 0.021935`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `purna waktu` | 127 | 0.408360 | dilepaskan=7, dipertahankan=30, dipertimbangkan=90 | 1.074315 |
| `paruh waktu` | 25 | 0.080386 | dilepaskan=6, dipertahankan=3, dipertimbangkan=16 | 1.273270 |
| `tetap` | 118 | 0.379421 | dilepaskan=13, dipertahankan=40, dipertimbangkan=65 | 1.353518 |
| `harian lepas` | 12 | 0.038585 | dilepaskan=1, dipertahankan=5, dipertimbangkan=6 | 1.325011 |
| `masa percobaan` | 2 | 0.006431 | dipertimbangkan=2 | 0.000000 |
| `kontrak` | 26 | 0.083601 | dilepaskan=2, dipertahankan=6, dipertimbangkan=18 | 1.140116 |
| `magang` | 1 | 0.003215 | dipertimbangkan=1 | 0.000000 |

- Weighted entropy: `H(Type|S) = (127/311) × 1.074315 + (25/311) × 1.273270 + (118/311) × 1.353518 + (12/311) × 1.325011 + (2/311) × 0.000000 + (26/311) × 1.140116 + (1/311) × 0.000000 = 1.201055`
- Gain: `Gain(S,Type) = 1.243958 - 1.201055 = 0.042904`
- Split info: `SplitInfo(S,Type) = -(127/311) log2(127/311) - (25/311) log2(25/311) - (118/311) log2(118/311) - (12/311) log2(12/311) - (2/311) log2(2/311) - (26/311) log2(26/311) - (1/311) log2(1/311) = 1.904429`
- Gain ratio: `GainRatio(S,Type) = 0.042904 / 1.904429 = 0.022528`

### Status akhir node

- Label daun: `dipertimbangkan`
- Alasan berhenti: `pruned_to_leaf`
- Catatan: subset ini masih memiliki kandidat split, tetapi subtree diganti menjadi daun saat tahap pruning karena model akhir yang dipakai aplikasi lebih baik dalam estimasi error.

## Node N53

- Tipe node: `leaf`
- Jalur: `Performance = Tinggi AND Absence = Baik AND Discipline = Sedang`
- Jumlah data: `500`
- Distribusi kelas: `dipertahankan=500`
- Entropy node: `H(S_N53) = -(500/500) log2(500/500) = 0.000000`
- Atribut tersedia: `Level`, `Type`, `Quota`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 0.000000 | 0.000000 | 0.801629 | 0.000000 | Tidak |
| `Type` | 0.000000 | 0.000000 | 1.941255 | 0.000000 | Tidak |
| `Quota` | 0.000000 | 0.000000 | 0.995829 | 0.000000 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 378 | 0.756000 | dipertahankan=378 | 0.000000 |
| `junior` | 122 | 0.244000 | dipertahankan=122 | 0.000000 |

- Weighted entropy: `H(Level|S) = (378/500) × 0.000000 + (122/500) × 0.000000 = 0.000000`
- Gain: `Gain(S,Level) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Level) = -(378/500) log2(378/500) - (122/500) log2(122/500) = 0.801629`
- Gain ratio: `GainRatio(S,Level) = 0.000000 / 0.801629 = 0.000000`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `purna waktu` | 182 | 0.364000 | dipertahankan=182 | 0.000000 |
| `tetap` | 210 | 0.420000 | dipertahankan=210 | 0.000000 |
| `paruh waktu` | 42 | 0.084000 | dipertahankan=42 | 0.000000 |
| `kontrak` | 34 | 0.068000 | dipertahankan=34 | 0.000000 |
| `harian lepas` | 24 | 0.048000 | dipertahankan=24 | 0.000000 |
| `magang` | 5 | 0.010000 | dipertahankan=5 | 0.000000 |
| `masa percobaan` | 3 | 0.006000 | dipertahankan=3 | 0.000000 |

- Weighted entropy: `H(Type|S) = (182/500) × 0.000000 + (210/500) × 0.000000 + (42/500) × 0.000000 + (34/500) × 0.000000 + (24/500) × 0.000000 + (5/500) × 0.000000 + (3/500) × 0.000000 = 0.000000`
- Gain: `Gain(S,Type) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Type) = -(182/500) log2(182/500) - (210/500) log2(210/500) - (42/500) log2(42/500) - (34/500) log2(34/500) - (24/500) log2(24/500) - (5/500) log2(5/500) - (3/500) log2(3/500) = 1.941255`
- Gain ratio: `GainRatio(S,Type) = 0.000000 / 1.941255 = 0.000000`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `banyak` | 269 | 0.538000 | dipertahankan=269 | 0.000000 |
| `kurang` | 231 | 0.462000 | dipertahankan=231 | 0.000000 |

- Weighted entropy: `H(Quota|S) = (269/500) × 0.000000 + (231/500) × 0.000000 = 0.000000`
- Gain: `Gain(S,Quota) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Quota) = -(269/500) log2(269/500) - (231/500) log2(231/500) = 0.995829`
- Gain ratio: `GainRatio(S,Quota) = 0.000000 / 0.995829 = 0.000000`

### Status akhir node

- Label daun: `dipertahankan`
- Alasan berhenti: `pure_node`
- Catatan: node sudah murni, sehingga entropy = 0 dan tidak perlu split lanjutan.

## Node N54

- Tipe node: `leaf`
- Jalur: `Performance = Tinggi AND Absence = Baik AND Discipline = Tidak Ada`
- Jumlah data: `614`
- Distribusi kelas: `dipertahankan=614`
- Entropy node: `H(S_N54) = -(614/614) log2(614/614) = 0.000000`
- Atribut tersedia: `Level`, `Type`, `Quota`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 0.000000 | 0.000000 | 0.812566 | 0.000000 | Tidak |
| `Type` | 0.000000 | 0.000000 | 1.951352 | 0.000000 | Tidak |
| `Quota` | 0.000000 | 0.000000 | 0.997519 | 0.000000 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `junior` | 154 | 0.250814 | dipertahankan=154 | 0.000000 |
| `senior` | 460 | 0.749186 | dipertahankan=460 | 0.000000 |

- Weighted entropy: `H(Level|S) = (154/614) × 0.000000 + (460/614) × 0.000000 = 0.000000`
- Gain: `Gain(S,Level) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Level) = -(154/614) log2(154/614) - (460/614) log2(460/614) = 0.812566`
- Gain ratio: `GainRatio(S,Level) = 0.000000 / 0.812566 = 0.000000`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `paruh waktu` | 42 | 0.068404 | dipertahankan=42 | 0.000000 |
| `purna waktu` | 248 | 0.403909 | dipertahankan=248 | 0.000000 |
| `tetap` | 237 | 0.385993 | dipertahankan=237 | 0.000000 |
| `harian lepas` | 30 | 0.048860 | dipertahankan=30 | 0.000000 |
| `kontrak` | 43 | 0.070033 | dipertahankan=43 | 0.000000 |
| `magang` | 6 | 0.009772 | dipertahankan=6 | 0.000000 |
| `masa percobaan` | 8 | 0.013029 | dipertahankan=8 | 0.000000 |

- Weighted entropy: `H(Type|S) = (42/614) × 0.000000 + (248/614) × 0.000000 + (237/614) × 0.000000 + (30/614) × 0.000000 + (43/614) × 0.000000 + (6/614) × 0.000000 + (8/614) × 0.000000 = 0.000000`
- Gain: `Gain(S,Type) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Type) = -(42/614) log2(42/614) - (248/614) log2(248/614) - (237/614) log2(237/614) - (30/614) log2(30/614) - (43/614) log2(43/614) - (6/614) log2(6/614) - (8/614) log2(8/614) = 1.951352`
- Gain ratio: `GainRatio(S,Type) = 0.000000 / 1.951352 = 0.000000`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `banyak` | 289 | 0.470684 | dipertahankan=289 | 0.000000 |
| `kurang` | 325 | 0.529316 | dipertahankan=325 | 0.000000 |

- Weighted entropy: `H(Quota|S) = (289/614) × 0.000000 + (325/614) × 0.000000 = 0.000000`
- Gain: `Gain(S,Quota) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Quota) = -(289/614) log2(289/614) - (325/614) log2(325/614) = 0.997519`
- Gain ratio: `GainRatio(S,Quota) = 0.000000 / 0.997519 = 0.000000`

### Status akhir node

- Label daun: `dipertahankan`
- Alasan berhenti: `pure_node`
- Catatan: node sudah murni, sehingga entropy = 0 dan tidak perlu split lanjutan.

## Node N55

- Tipe node: `leaf`
- Jalur: `Performance = Tinggi AND Absence = Baik AND Discipline = Ringan`
- Jumlah data: `517`
- Distribusi kelas: `dipertahankan=517`
- Entropy node: `H(S_N55) = -(517/517) log2(517/517) = 0.000000`
- Atribut tersedia: `Level`, `Type`, `Quota`

### Ringkasan evaluasi atribut

| Atribut | Weighted entropy | Gain | Split info | Gain ratio | Dipilih di model final |
| --- | --- | --- | --- | --- | --- |
| `Level` | 0.000000 | 0.000000 | 0.768070 | 0.000000 | Tidak |
| `Type` | 0.000000 | 0.000000 | 1.875927 | 0.000000 | Tidak |
| `Quota` | 0.000000 | 0.000000 | 0.999544 | 0.000000 | Tidak |

#### Atribut `Level`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `senior` | 401 | 0.775629 | dipertahankan=401 | 0.000000 |
| `junior` | 116 | 0.224371 | dipertahankan=116 | 0.000000 |

- Weighted entropy: `H(Level|S) = (401/517) × 0.000000 + (116/517) × 0.000000 = 0.000000`
- Gain: `Gain(S,Level) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Level) = -(401/517) log2(401/517) - (116/517) log2(116/517) = 0.768070`
- Gain ratio: `GainRatio(S,Level) = 0.000000 / 0.768070 = 0.000000`

#### Atribut `Type`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `tetap` | 222 | 0.429400 | dipertahankan=222 | 0.000000 |
| `paruh waktu` | 37 | 0.071567 | dipertahankan=37 | 0.000000 |
| `purna waktu` | 193 | 0.373308 | dipertahankan=193 | 0.000000 |
| `harian lepas` | 34 | 0.065764 | dipertahankan=34 | 0.000000 |
| `kontrak` | 26 | 0.050290 | dipertahankan=26 | 0.000000 |
| `masa percobaan` | 3 | 0.005803 | dipertahankan=3 | 0.000000 |
| `magang` | 2 | 0.003868 | dipertahankan=2 | 0.000000 |

- Weighted entropy: `H(Type|S) = (222/517) × 0.000000 + (37/517) × 0.000000 + (193/517) × 0.000000 + (34/517) × 0.000000 + (26/517) × 0.000000 + (3/517) × 0.000000 + (2/517) × 0.000000 = 0.000000`
- Gain: `Gain(S,Type) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Type) = -(222/517) log2(222/517) - (37/517) log2(37/517) - (193/517) log2(193/517) - (34/517) log2(34/517) - (26/517) log2(26/517) - (3/517) log2(3/517) - (2/517) log2(2/517) = 1.875927`
- Gain ratio: `GainRatio(S,Type) = 0.000000 / 1.875927 = 0.000000`

#### Atribut `Quota`
| Nilai | |S_v| | Proporsi | Distribusi kelas | Entropy |
| --- | --- | --- | --- | --- |
| `banyak` | 252 | 0.487427 | dipertahankan=252 | 0.000000 |
| `kurang` | 265 | 0.512573 | dipertahankan=265 | 0.000000 |

- Weighted entropy: `H(Quota|S) = (252/517) × 0.000000 + (265/517) × 0.000000 = 0.000000`
- Gain: `Gain(S,Quota) = 0.000000 - 0.000000 = 0.000000`
- Split info: `SplitInfo(S,Quota) = -(252/517) log2(252/517) - (265/517) log2(265/517) = 0.999544`
- Gain ratio: `GainRatio(S,Quota) = 0.000000 / 0.999544 = 0.000000`

### Status akhir node

- Label daun: `dipertahankan`
- Alasan berhenti: `pure_node`
- Catatan: node sudah murni, sehingga entropy = 0 dan tidak perlu split lanjutan.

## Aturan Keputusan Final

| No | Rule | Samples | Distribusi leaf |
| --- | --- | --- | --- |
| 1 | `IF Performance = Rendah AND Discipline = Tidak Ada AND Absence = Kurang THEN Status = dilepaskan` | 543 | dilepaskan=543 |
| 2 | `IF Performance = Rendah AND Discipline = Tidak Ada AND Absence = Cukup THEN Status = dipertimbangkan` | 560 | dilepaskan=35, dipertahankan=182, dipertimbangkan=343 |
| 3 | `IF Performance = Rendah AND Discipline = Tidak Ada AND Absence = Baik THEN Status = dipertimbangkan` | 515 | dilepaskan=55, dipertahankan=185, dipertimbangkan=275 |
| 4 | `IF Performance = Rendah AND Discipline = Ringan AND Absence = Cukup THEN Status = dilepaskan` | 576 | dilepaskan=576 |
| 5 | `IF Performance = Rendah AND Discipline = Ringan AND Absence = Kurang THEN Status = dilepaskan` | 527 | dilepaskan=527 |
| 6 | `IF Performance = Rendah AND Discipline = Ringan AND Absence = Baik THEN Status = dipertimbangkan` | 547 | dilepaskan=60, dipertahankan=166, dipertimbangkan=321 |
| 7 | `IF Performance = Rendah AND Discipline = Sedang THEN Status = dilepaskan` | 1665 | dilepaskan=1665 |
| 8 | `IF Performance = Rendah AND Discipline = Berat THEN Status = dilepaskan` | 1679 | dilepaskan=1679 |
| 9 | `IF Performance = Sedang AND Discipline = Berat THEN Status = dilepaskan` | 1629 | dilepaskan=1629 |
| 10 | `IF Performance = Sedang AND Discipline = Sedang AND Absence = Cukup THEN Status = dipertimbangkan` | 562 | dilepaskan=43, dipertahankan=161, dipertimbangkan=358 |
| 11 | `IF Performance = Sedang AND Discipline = Sedang AND Absence = Kurang THEN Status = dilepaskan` | 530 | dilepaskan=530 |
| 12 | `IF Performance = Sedang AND Discipline = Sedang AND Absence = Baik THEN Status = dipertimbangkan` | 533 | dilepaskan=50, dipertahankan=170, dipertimbangkan=313 |
| 13 | `IF Performance = Sedang AND Discipline = Ringan AND Absence = Baik THEN Status = dipertahankan` | 553 | dipertahankan=553 |
| 14 | `IF Performance = Sedang AND Discipline = Ringan AND Absence = Kurang THEN Status = dilepaskan` | 573 | dilepaskan=573 |
| 15 | `IF Performance = Sedang AND Discipline = Ringan AND Absence = Cukup THEN Status = dipertimbangkan` | 554 | dilepaskan=55, dipertahankan=161, dipertimbangkan=338 |
| 16 | `IF Performance = Sedang AND Discipline = Tidak Ada AND Absence = Cukup THEN Status = dipertahankan` | 584 | dipertahankan=584 |
| 17 | `IF Performance = Sedang AND Discipline = Tidak Ada AND Absence = Baik THEN Status = dipertahankan` | 575 | dipertahankan=575 |
| 18 | `IF Performance = Sedang AND Discipline = Tidak Ada AND Absence = Kurang THEN Status = dipertimbangkan` | 573 | dilepaskan=53, dipertahankan=181, dipertimbangkan=339 |
| 19 | `IF Performance = Tinggi AND Absence = Kurang AND Discipline = Tidak Ada THEN Status = dipertimbangkan` | 591 | dilepaskan=57, dipertahankan=164, dipertimbangkan=370 |
| 20 | `IF Performance = Tinggi AND Absence = Kurang AND Discipline = Berat THEN Status = dilepaskan` | 569 | dilepaskan=569 |
| 21 | `IF Performance = Tinggi AND Absence = Kurang AND Discipline = Ringan THEN Status = dipertimbangkan` | 539 | dilepaskan=47, dipertahankan=168, dipertimbangkan=324 |
| 22 | `IF Performance = Tinggi AND Absence = Kurang AND Discipline = Sedang THEN Status = dilepaskan` | 530 | dilepaskan=530 |
| 23 | `IF Performance = Tinggi AND Absence = Cukup AND Discipline = Ringan THEN Status = dipertahankan` | 555 | dipertahankan=555 |
| 24 | `IF Performance = Tinggi AND Absence = Cukup AND Discipline = Sedang THEN Status = dipertimbangkan` | 507 | dilepaskan=46, dipertahankan=142, dipertimbangkan=319 |
| 25 | `IF Performance = Tinggi AND Absence = Cukup AND Discipline = Berat THEN Status = dipertimbangkan` | 589 | dilepaskan=52, dipertahankan=171, dipertimbangkan=366 |
| 26 | `IF Performance = Tinggi AND Absence = Cukup AND Discipline = Tidak Ada THEN Status = dipertahankan` | 602 | dipertahankan=602 |
| 27 | `IF Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = tetap AND Level = senior THEN Status = dipertimbangkan` | 115 | dilepaskan=7, dipertahankan=39, dipertimbangkan=69 |
| 28 | `IF Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = tetap AND Level = junior THEN Status = dipertahankan` | 10 | dilepaskan=2, dipertahankan=5, dipertimbangkan=3 |
| 29 | `IF Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = purna waktu AND Level = senior THEN Status = dipertimbangkan` | 101 | dilepaskan=10, dipertahankan=32, dipertimbangkan=59 |
| 30 | `IF Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = purna waktu AND Level = junior THEN Status = dipertahankan` | 17 | dilepaskan=1, dipertahankan=11, dipertimbangkan=5 |
| 31 | `IF Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = magang THEN Status = dipertimbangkan` | 2 | dipertimbangkan=2 |
| 32 | `IF Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = kontrak THEN Status = dipertimbangkan` | 22 | dipertahankan=8, dipertimbangkan=14 |
| 33 | `IF Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = harian lepas THEN Status = dipertimbangkan` | 17 | dipertahankan=7, dipertimbangkan=10 |
| 34 | `IF Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = paruh waktu AND Level = junior THEN Status = dipertimbangkan` | 9 | dipertahankan=3, dipertimbangkan=6 |
| 35 | `IF Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = kurang AND Type = paruh waktu AND Level = senior THEN Status = dipertahankan` | 5 | dipertahankan=5 |
| 36 | `IF Performance = Tinggi AND Absence = Baik AND Discipline = Berat AND Quota = banyak THEN Status = dipertimbangkan` | 311 | dilepaskan=29, dipertahankan=84, dipertimbangkan=198 |
| 37 | `IF Performance = Tinggi AND Absence = Baik AND Discipline = Sedang THEN Status = dipertahankan` | 500 | dipertahankan=500 |
| 38 | `IF Performance = Tinggi AND Absence = Baik AND Discipline = Tidak Ada THEN Status = dipertahankan` | 614 | dipertahankan=614 |
| 39 | `IF Performance = Tinggi AND Absence = Baik AND Discipline = Ringan THEN Status = dipertahankan` | 517 | dipertahankan=517 |

## Catatan Penelusuran

- Perhitungan node pada dokumen ini mengikuti model final hasil `train()` yang sudah melalui tahap pruning.
- Untuk node daun dengan alasan `pruned_to_leaf`, tabel evaluasi atribut tetap ditampilkan agar calon split pada subset tersebut tetap bisa dilacak secara matematis.
- Karena seluruh fitur pada dataset aktif bersifat kategorikal, dokumen ini tidak memerlukan perhitungan threshold numerik.
- Jika file dataset berubah, jalankan ulang generator ini agar seluruh angka gain, entropy, dan rule ikut diperbarui.
