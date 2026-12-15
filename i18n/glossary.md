# Glossary of the Bahasa Indonesia edition

Started from the glossary of `basic-atlas` (QGIS Basics), whose conventions this tutorial keeps; the terms of
earthquakes and expressions below were added when the translation of this tutorial began (2026-12-15).

## Conventions

- Prose numbers: decimal comma, thousands dot (49,7%; 1.129.730 jiwa; 1:110.000; 7,5667° LS; 0,6 mm), also for a
  value the reader types into a QGIS field. Versions keep dots (QGIS 4.4.0, CC BY 4.0), and so do document numbers
  (Tabel 3.1) and TM-3 zone names (zona 49.1). Code, quoted map text and values quoted from a QGIS screen
  (**Preview**, the **Statistics** panel) stay as they are.
- Alt text: a number QGIS prints in a field, table or panel is quoted as the screen shows it (Distance 2000.000000,
  legend 402.318904 - 1366.187921); a number the alt text states itself uses the Indonesian format (sekitar 1:8.000,
  1,2 km).
- The reader is *Anda*.
- Chapter = Bab, section = bagian, Part = Bagian, ledger Lnn stays as it is ("ledger", a space, the row ID).
- Chapter titles: `Bab N: ` + `title.id` of the chapter in `tutorial.yml`, in the front matter and the heading.
- QGIS menu, tool, dialog and option names stay in English and in bold, as the reader sees them on screen. On first
  use in a chapter one short gloss may follow: **Processing Toolbox** (kotak alat pemrosesan).
- Quoted QGIS messages stay in English. Text quoted from an Indonesian source stays as it is (the region names of
  Keppres 41/1987 in Chapter 4).
- Section names: Tujuan pembelajaran, Sebelum menjalankan, Lihat dulu sebelum lanjut, Satu langkah tambahan di
  Windows, Checkpoint, Pemecahan masalah (Gejala, Penyebab, Solusi), Selanjutnya. "The mistake: ..." = "Kesalahan: ...".
- Glance: "about 60 minutes" = "sekitar 60 menit", "beginner" = "pemula".
- Compass directions in prose: BT/BB for longitude, LU/LS for latitude (110,4° BT, 7,8° LS). In the USGS `place`
  text (`36 km NW of Labuan Lombok`) the compass points stay in English, as in the data.
- Times: Indonesian time with a dot (06.47 WITA) in prose; times printed by QGIS or quoted from an expression result
  stay as printed (`5 Agustus 2018 19:46 WITA`, `2018-08-05 11:46:38`).
- Expressions, field names, layer names, function names and their arguments stay in English, in backticks, exactly
  as the reader types them. Comments or text values inside an expression may be translated only where the chapter
  does not measure or picture them.
- Credits that a provider words ("U.S. Geological Survey", the PB2002 and Slab2 citations) stay in English.
- Text typed onto a layout page, map tip HTML, constraint descriptions and action names stay in English where the
  chapter pictures them.

- Review of 2026-12-15: one word per idea across all chapters, and no word-for-word calques.
  *file* (not berkas), *filter* (not saringan), *tile* (not ubin), *bilah status* (not status bar),
  *khatulistiwa* (not ekuator), *galat* for an error (the QGIS label **Mean error** stays), *algoritme* (KBBI),
  *installer*; *brings / includes* = menyertakan, *carries* = memuat, *by eye* = secara visual, *keep* (a column,
  a file) = pertahankan / biarkan, *halo* (of a label) = halo, *harvest* (tiles) = mengunduh secara massal,
  *toy exercises* = latihan contoh, "What it is, and is not" = Cakupan dan batasan.

- Review of 2026-12-16 (Indonesian review): numbers in prose and in tables of results use the decimal comma even
  when QGIS computed them (`aggregate` gives 6,9; magnitudes 6,4 in the main-shock table; sizes 1,76 mm). Dots stay
  only in code and backticks, in values typed in or shown by a dialog field (**Values from** 4.5), in text quoted
  from a page or label, in alt text quoting the screen, and in the Ch 2 and Ch 3 tables of raw expression output
  (82.80999999999999), whose subject is how QGIS prints numbers.
- EYD: *bahasa Indonesia*, *bahasa Inggris* with a small b in running text; no space before % (70%);
  *tumpang tindih* without hyphen; *di mana* only as a question word or in *di mana pun / di mana saja*, never as a
  conjunction (use *ketika*, *bila*, *tempat*).
- Words settled by the review: double-click = klik dua kali; Duplicate (a layer) = gandakan; by hand = secara
  manual; keep (features, rows) = mempertahankan, never menyimpan (= save); at a glance = secara sekilas; leaves
  out = melewatkan; wins (takes precedence) = yang berlaku; runs (a line) = membentang; a question to take with
  you = pertanyaan untuk direnungkan; the ruler agrees = hasil pengukurannya sesuai; spend their time = menjadi
  fokus utama.

## Terms

| English | Indonesian |
|---|---|
| layer | layer |
| feature | fitur |
| field (of a table) | field (kolom) on first use, then field |
| attribute table | tabel atribut |
| project | proyek |
| map window / map canvas | jendela peta |
| join | join (penggabungan) on first use, then join |
| expression | ekspresi |
| buffer, clip, dissolve | buffer, clip, dissolve |
| selection, to select | seleksi, memilih |
| scale | skala |
| legend, label, symbol | legenda, label, simbol |
| choropleth map | peta koroplet |
| rate (people per km²) | rasio |
| map of counts | peta jumlah |
| basemap | peta dasar |
| credit (of a basemap) | atribusi |
| georeferencing | georeferensi |
| control point (GCP) | titik kontrol (GCP) |
| residual | residu (the column name **Residual (pixels)** stays) |
| digitizing | digitasi |
| snapping, tracing | snapping, tracing |
| resampling | resampling |
| height model (DEM) | model ketinggian (DEM) |
| slope | kemiringan lereng |
| hillshade | hillshade (bayangan relief) |
| contour | kontur |
| terrain | medan |
| land cover | tutupan lahan |
| print layout | layout cetak |
| atlas | atlas |
| export | ekspor |
| coordinate reference system | sistem referensi koordinat (CRS) |
| degree, metre | derajat, meter |
| mistake | kesalahan |
| population | penduduk |
| people per km² | jiwa per km² |
| registry (civil registry) | data kependudukan (Dukcapil) on first use, then data kependudukan |
| sex ratio | rasio jenis kelamin |
| field calculator (in running text) | kalkulator field |
| QGIS Intermediate: Access to Health Care on Sumba | QGIS Menengah: Akses Layanan Kesehatan di Sumba |
| QGIS Basics: Mapping a Kabupaten | Dasar QGIS: Memetakan Kabupaten |

### Earthquakes and expressions (this tutorial)

| English | Indonesian |
|---|---|
| earthquake, event | gempa, kejadian |
| catalogue | katalog |
| magnitude | magnitudo |
| depth; shallow, intermediate, deep | kedalaman; dangkal, menengah, dalam |
| main shock, aftershock, foreshock | gempa utama, gempa susulan, gempa pendahuluan |
| sequence (of aftershocks) | rangkaian |
| plate, plate boundary, subduction | lempeng, batas lempeng, subduksi (penunjaman) |
| slab (Slab2) | slab (lempeng yang menunjam) on first use, then slab |
| trench | palung |
| felt report (Did You Feel It?) | laporan guncangan (nama layanan **Did You Feel It?** tetap) |
| time zone; UTC, WIB, WITA, WIT | zona waktu; UTC, WIB, WITA, WIT |
| expression; expression dialog | ekspresi; dialog ekspresi |
| function, argument, operator | fungsi, argumen, operator |
| value, NULL | nilai, NULL |
| text (string), number, date | teks, angka, tanggal |
| condition | kondisi |
| virtual field | virtual field |
| aggregate | agregat |
| overlay | overlay |
| relation; parent, child | relasi; induk, anak |
| array | array |
| map (the data type: keys and values) | map (pasangan kunci dan nilai); never "peta" for this |
| key | kunci |
| variable; scope | variabel; cakupan |
| data-defined override | data-defined override (penimpaan berbasis data) on first use |
| geometry generator | geometry generator |
| temporal controller | **Temporal Controller** (pengendali waktu) on first use |
| form, default value, constraint | formulir, nilai bawaan, constraint (batasan) on first use |
| map tip, action | map tip, action |
| atlas, coverage layer | atlas, layer cakupan (**Coverage layer** stays) |
| Function Editor | **Function Editor** |
| reference card | kartu rujukan |
| earthquake explorer | penjelajah gempa |
| preview | pratinjau (the label **Preview** stays) |
| check (at chapter end) | pemeriksaan; the section **Checkpoint** keeps its name |
| magnitude in prose (M6.9) | M6,9 (decimal comma); in code, previews and alt text quoted from screen: M6.9 |
| moment / body-wave magnitude | magnitudo momen / magnitudo gelombang badan |
| decade; the 1970s | dekade (not dasawarsa); 1970-an |
| integer division; remainder | pembagian bilangan bulat; sisa pembagian |
| default value | nilai bawaan |
| display name | nama tampilan (the label **Display Name** stays) |
| regular expression | regular expression |
| compass letters | huruf arah mata angin |
| layer filter; to filter a layer | filter layer; memfilter |
| add to / remove from / narrow a selection | menambah / mengurangi / mempersempit seleksi |
| user expressions | ekspresi pengguna (the group **User expressions** stays) |
| true / false (of a comparison) | benar (true) / salah (false) on first use |
| comparable | sebanding |
| size legend; colour ramp | legenda ukuran; color ramp (gradasi warna) on first use |
| fill colour; stroke | warna isi; garis tepi |
| opacity | opasitas |
| rendering order; ascending / descending | urutan penggambaran; menaik / menurun |
| threshold | ambang batas, then ambang |
| line break; to wrap text | pemisah baris; memecah teks |
| ring (of a buffer) | cincin |
| vertex | titik sudut |
| epicentre | episentrum |
| projected coordinate system | sistem koordinat terproyeksi |
| frame (of the Temporal Controller) | frame (frame ke-49) |
| instant (a moment in time) | saat |
| an expression with an error | ekspresi yang mengandung galat |
| New Guinea (the island; slab name in prose) | Nugini (the slab label `New Guinea` stays in data, legends and code) |
| median | median (never rata-rata, which is the mean) |
| print layout; layout designer | layout cetak; perancang layout |
| dynamic text; atlas feature | teks dinamis; fitur atlas |
| input / output (of an algorithm) | masukan / keluaran |
| temporary layer | layer sementara |
| one-to-many relation | relasi satu-ke-banyak |
| referenced / referencing layer | layer yang dirujuk / layer yang merujuk |
| element (of an array) | elemen |
| built-in variables | variabel bawaan |
| local time | waktu setempat |
| denominator (of a scale) | penyebut skala |
| mouse; web browser | tetikus; peramban web |
| compass point; place text | titik mata angin; teks tempat |
| function file | file fungsi |

No em dashes: use " - " or ":".
