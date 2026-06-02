# SJK-ETABSRebarPro v2.2

**PT Struclab Jaya Konsultindo**  
Otomasi desain penulangan balok beton bertulang berbasis output ETABS

---

## Deskripsi

SJK-ETABSRebarPro adalah aplikasi berbasis browser (single-file HTML) yang mengotomasi seluruh alur desain penulangan balok dari output ETABS. Aplikasi membaca file model `.e2k`/`.et` dan dua file Excel hasil export ETABS, menjalankan engine desain sesuai SNI 2847:2019, lalu menghasilkan file siap pakai: Excel penulangan, DXF per story, dan E2K yang sudah diupdate tulangan.

**Standar:** SNI 2847:2019 · SNI 1726:2019 · SNI 1727:2020  
**ETABS minimum:** v20

---

## Fitur Utama

| Fitur | Keterangan |
|---|---|
| Parser E2K/ET | Baca material (fc', fy_long, fy_conf), dimensi section, story, dan connectivity joint |
| M2 — Grouping | Klasifikasi G/B dari topologi joint kolom, urut b×h ascending |
| M3 — Longitudinal | Engine SNI 9.6, 9.3.3, 18.6.3 dengan suffix kumulatif lintas zona |
| M4 — Sengkang | Engine SNI 22.5 dengan iterasi diameter D8–D16 |
| Excel Output | Format tabel penulangan per zona, panel berdampingan |
| DXF Output | Section view per story, siap buka di AutoCAD/ZWCAD |
| E2K Output | File model diupdate FRAMESECTION + FRAMESECASSIGN per suffix |
| Auth | Login Owner / Admin / Senior Eng / Junior Eng dengan password hashed |

---

## Cara Pakai

### 1. Deploy ke GitHub Pages

```
repo/
└── index.html   ← satu file ini saja
```

1. Push `index.html` ke repository GitHub
2. Aktifkan **Settings → Pages → Deploy from branch → main / root**
3. Akses di `https://<username>.github.io/<repo>/`

Tidak perlu build step, tidak perlu backend, tidak perlu Node.js.

### 2. Alur Kerja

```
Login → Project Setup → Parameter → Desain Tulangan → Output
```

**Tab 1 — Login**
- Pilih peran: Owner / Admin / Senior Engineer / Junior Engineer
- Password disimpan terenkripsi di `localStorage` browser
- Owner dan Admin membuat password sendiri saat pertama kali login
- Engineer ditambahkan oleh Admin/Owner di menu Manajemen User

**Tab 2 — Project Setup**
- Isi nama project
- Upload file `.e2k` atau `.et` (model ETABS)
- Aplikasi otomatis membaca: fc', fy longitudinal, fy confinement, daftar story, dimensi section, dan joint kolom untuk klasifikasi G/B

**Tab 3 — Parameter Desain**
- Material: fc', fy_long, fy_conf, agregat maks, selimut beton, λ
- Tipe G (balok induk): diameter base min–maks
- Tipe B (balok anak): diameter base min–maks
- Sengkang: diameter min–maks (D8–D16), spasi tumpuan maks, pembulatan lapangan
- Story zone grouping: N lantai per zona (sisa digabung ke zona terakhir)

**Tab 4 — Desain Tulangan**
- Upload `Flexural_Reinf.xlsx` dan `Shear_Reinf.xlsx` sekaligus
- Klik **Jalankan Engine (M2 + M3 + M4)**
- Filter hasil per tipe / zona / section / status
- Download output

**Tab 5 — Output**
- Download semua file sekaligus

---

## Format File Input

### File E2K / ET

File text model ETABS. Dibaca otomatis tanpa modifikasi. Bagian yang diparsing:

```
MATERIAL "BJ41" TYPE REBAR  FY 4200  FU 5500
MATERIAL "K300" TYPE CONCRETE  FC 30
FRAMESECTION "G35X70" D 0.7  B 0.35  LONGREBAR "BJ41"  CONFREBAR "BJ41"
STORY  "L2"
JOINT  "1"  X 0  Y 0  Z 4.0
FRAMEOBJ "B1"  POINTI "1"  POINTJ "2"  SECTION "G35X70"  STORY "L2"
FRAMESECASSIGN "L2"  "B1"  SECTION "G35X70"
```

### Flexural_Reinf.xlsx

Export dari ETABS: **Design → Concrete Frame Design → Tabulate → Concrete Beam Flexure Envelope**

| Baris | Isi |
|---|---|
| 1–3 | Header / keterangan ETABS (diabaikan engine) |
| 4+ | Data: Story, Label, Section, Location, As Top (mm²), As Bot (mm²) |

Kolom yang dibaca (auto-detect nama kolom):

```
Story | Label | Section | Location | As Top / Area Top Rebar | As Bot / Area Bottom Rebar
```

Satuan: mm² atau m² (dideteksi otomatis, dikonversi ke mm²)

### Shear_Reinf.xlsx

Export dari ETABS: **Design → Concrete Frame Design → Tabulate → Concrete Beam Shear Envelope**

| Baris | Isi |
|---|---|
| 1–3 | Header / keterangan ETABS |
| 4+ | Data: Story, Label, Section, Location, Shear Force (kN), VRebar Av/s |

```
Story | Label | Section | Location | Shear Force / Vu | VRebar Av/s
```

Satuan Av/s: m²/m atau mm²/m (dideteksi otomatis)

---

## Logika Engine

### M2 — Grouping & Penamaan

**Klasifikasi G/B:**
```
Kedua ujung joint ada kolom → G (balok induk, termasuk kantilever induk)
Selain itu                  → B (balok anak)
```
Tidak ada simbol KB/KG — murni dari topologi joint.

**Penomoran:**
- Section unik per tipe diurutkan b × h ascending
- G: G1 (terkecil) → G2 → G3 ...
- B: B1 → B2 → B3 ...

**Suffix tipe tulangan (kumulatif lintas zona):**
```
Beda ≤ 1 batang total (top + bot) → tipe sama, adopt yang terbesar
Beda ≥ 2 batang                   → suffix baru (-1, -2, ...)
```
Contoh: G3 punya 2 varian → G3-1 dan G3-2. Kalau di zona berikutnya ada yang cocok dengan G3-1, langsung pakai G3-1 (tidak dibuat G3-3).

### M3 — Longitudinal

Berdasarkan SNI 2847:2019 Ps. 9.6.1.2, 9.3.3.1, 18.6.3.1:

```
As_min = max(0.25√fc/fy · bw · d,  1.4/fy · bw · d)
As_max = 0.025 · bw · d
As_top ≥ max(As_min, As_bot / 4)    ← SNI 18.6.3.1
```

**Aturan pemilihan tulangan:**
- 1 base diameter, konsisten untuk tumpuan dan lapangan
- Add-bar diameter = 1 step di atas base (misal base D16 → add D19)
- Jumlah add-bar tidak dibatasi — dihitung dari lebar balok (SNI 25.2.1)
- Pilih kombinasi yang **paling mendekati** kebutuhan, bukan langsung ke yang besar
- Jarak bersih: `s ≥ max(25mm, db, 4/3 · agg_max)`

### M4 — Sengkang

Berdasarkan SNI 2847:2019 Ps. 22.5.5.1, 22.5.8.5:

```
Tumpuan (SRPMK): Vc = 0, spasi dari Av/s ETABS, s ≤ swTump_maks
Lapangan:        Vc = 0.17 · λ · √fc · bw · d
                 Vs = Vu/φ − Vc  (φ = 0.75)
                 s  = Av · fy_conf · d / Vs
                 Av_min = max(0.062√fc · bw/fy, 0.35 · bw/fy) × s
```

Engine mengiterasi diameter sengkang dalam rentang yang dipilih user (D8–D16) dan memilih yang menghasilkan spasi lapangan terbesar (paling efisien) sambil tetap memenuhi semua syarat.

**Kaki sengkang:** `b ≤ threshold → 2 kaki | b > threshold → 4 kaki`

---

## Format File Output

### Excel Penulangan (.xlsx)

- **1 sheet per zona** (Z1, Z2, ...)
- Layout panel berdampingan: G1-1 | G1-2 | G2 | ... lalu B1 | B2 | ...
- Tiap panel: header nama grup + dimensi, baris TOP LAYER / BOTTOM LAYER / STIRRUPS / WEB REBAR
- Kolom per panel: LEFT END | MIDDLE | RIGHT END | CHECK
- **Sheet SUMMARY**: tabel flat semua zona

### DXF Section (.dxf)

- **1 file per story**: `SJK_<project>_SECTION_<story>.dxf`
- Format: ASCII DXF R12 (kompatibel AutoCAD 2000+, ZWCAD, BricsCAD)
- Layer: `SECTION`, `LABEL`, `REBAR_TOP`, `REBAR_BOT`, `STIRRUP`, `STORY`
- Isi: kotak section balok + label grup, dimensi, tulangan atas/bawah, sengkang

### E2K v1 — Longitudinal

File `.e2k` asli diupdate:
- `FRAMESECTION` → direname ke nama suffix (G3-1, G3-2, ...) + parameter `REBAR3I REBAR3J REBAR2`
- `CONCRETESECTION` → direname sesuai suffix
- `FRAMESECASSIGN` → tiap member (story + label) diupdate ke groupName yang tepat
- Member yang belum punya FRAMESECASSIGN → dibuatkan blok baru di akhir file

### E2K Final — Longitudinal + Shear

Sama dengan E2K v1, ditambah:
- `STIRRUPSPACETOP` (spasi tumpuan) dan `STIRRUPSPACE` (spasi lapangan) di tiap FRAMESECTION

---

## Sistem Keamanan

| Peran | Akses |
|---|---|
| **Owner** | Semua fitur + set password Admin + ubah password sendiri |
| **Admin** | Semua fitur + tambah/edit/hapus Engineer + reset password Engineer |
| **Senior Engineer** | Login + akses semua tab desain |
| **Junior Engineer** | Login + akses semua tab desain |

- Password di-hash dengan fungsi deterministik client-side (djb2 variant) dan disimpan di `localStorage`
- Tidak ada data yang dikirim ke server — semua berjalan di browser
- Logout membersihkan session (data project tidak ikut terhapus)

---

## Catatan Teknis

- **Browser:** Chrome / Edge / Firefox terbaru (direkomendasikan Chrome)
- **File size:** Tidak ada batas dari sisi aplikasi; performa tergantung RAM browser
- **localStorage:** Data engineer dan password tersimpan per browser/device
- **Tidak perlu internet** setelah file HTML terload (kecuali logo dari struclab.co.id)
- Dependency eksternal: [SheetJS (xlsx) v0.18.5](https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js) — di-load dari CDN

---

## Struktur File

```
repo/
└── index.html          ← seluruh aplikasi dalam 1 file
    ├── CSS             (styling inline)
    ├── HTML            (struktur UI)
    └── JavaScript
        ├── Auth        (login, password, session)
        ├── Parser E2K  (M1: baca file model ETABS)
        ├── M2          (grouping, klasifikasi G/B, suffix)
        ├── M3          (engine longitudinal SNI)
        ├── M4          (engine sengkang SNI)
        ├── Excel Out   (XLSX builder)
        ├── DXF Out     (DXF R12 builder)
        └── E2K Out     (E2K suffix-aware builder)
```

---

## Changelog

| Versi | Perubahan |
|---|---|
| v2.2 | Upload Flexural+Shear sekaligus, M2-M4 terintegrasi, download Excel (format panel) + DXF per story + E2K suffix-aware |
| v2.1 | Suffix kumulatif lintas zona, pisah fy_long/fy_conf, config G/B terpisah, sengkang D8–D16 |
| v2.0 | Restrukturisasi alur, parser E2K v2, engine longitudinal + shear dasar |
| v1.x | Versi awal React, engine dasar |

---

*PT Struclab Jaya Konsultindo — Internal Use Only*  
*© 2026 — Konfidensial*
