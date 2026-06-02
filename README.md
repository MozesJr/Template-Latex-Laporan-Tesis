# Template LaTeX Laporan Tesis

Template LaTeX untuk penulisan Laporan Tesis, disesuaikan dengan **Panduan Tugas Akhir Program Studi Magister Ilmu Komputer (MCS) Universitas Gadjah Mada 2026**.

---

## Pembuat

Template ini dibuat oleh **Mozes Markus Sapari**
[Website](https://mozesjr.github.io/) | [GitHub](https://github.com/MozesJr)

---

## Fitur Utama

- Format margin, spasi, dan tipografi sesuai panduan UGM (atas 4cm, kiri 4cm, bawah 3cm, kanan 3cm; spasi 1,5; Times New Roman 12pt)
- Sistem sitasi Harvard (Author, Year) menggunakan `biblatex` + `bibtex8`
- Penomoran bab romawi, gambar dan tabel per-bab (contoh: `Gambar 1.1`)
- Header/footer otomatis: halaman pertama bab di tengah bawah, halaman lainnya di kanan atas
- Daftar Isi, Daftar Gambar, dan Daftar Tabel terotomasi dengan `tocloft`
- Dukungan kode sumber dengan `listings`
- Bahasa Indonesia melalui `babel`

---

## Struktur Proyek

```
.
├── main.tex                    # File utama — titik kompilasi, mengatur urutan semua bagian
├── preamble.tex                # Konfigurasi paket, format, dan pengaturan global
│
├── halaman_judul.tex           # Halaman judul (judul tesis, nama, NIM, institusi, tahun)
├── halaman_persetujuan.tex     # Halaman persetujuan & pengesahan dosen pembimbing
├── intisari.tex                # Intisari (abstrak Bahasa Indonesia)
├── abstract_en.tex             # Abstract (abstrak Bahasa Inggris)
│
├── daftar_isi.tex              # Generator Daftar Isi otomatis
├── daftar_gambar.tex           # Generator Daftar Gambar otomatis
├── daftar_tabel.tex            # Generator Daftar Tabel otomatis
│
├── bab1_pendahuluan.tex        # BAB I   — Pendahuluan (Latar Belakang, Tujuan, Manfaat, Kontribusi)
├── bab2_tinjauan_pustaka.tex   # BAB II  — Tinjauan Pustaka
├── bab3_metodologi.tex         # BAB III — Metodologi Penelitian
├── bab4_implementasi.tex       # BAB IV  — Implementasi
├── bab5_hasil_pembahasan.tex   # BAB V   — Hasil Penelitian dan Pembahasan
├── bab6_kesimpulan.tex         # BAB VI  — Kesimpulan dan Saran
│
├── lampiran.tex                # Lampiran
├── daftar_pustaka.bib          # Database referensi (format BibTeX, sistem Harvard)
│
└── gambar/
    └── Lambang_UGM.png         # Logo resmi Universitas Gadjah Mada
```

---

## Cara Penggunaan

### Prasyarat

Pastikan distribusi LaTeX berikut telah terpasang:

- **TeX Live** (Linux/macOS) atau **MiKTeX** (Windows)
- **bibtex8** — backend bibliografi yang digunakan template ini
- Editor yang disarankan: **TeXstudio** atau **VS Code** dengan ekstensi [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop)

### Langkah Kompilasi

#### Menggunakan `latexmk` (disarankan)

```bash
latexmk -pdf -bibtex main.tex
```

#### Menggunakan `pdflatex` secara manual

```bash
pdflatex main.tex
bibtex8 main
pdflatex main.tex
pdflatex main.tex
```

> Kompilasi perlu dijalankan minimal **dua kali** agar referensi silang dan daftar pustaka terselesaikan dengan benar.

#### Menggunakan TeXstudio

1. Buka `main.tex` di TeXstudio
2. Pastikan *Default Compiler* diatur ke `pdflatex` dan *Default Bibliography Tool* ke `bibtex8`
3. Tekan `F5` (Build & View) atau gunakan menu **Tools → Build & View**

#### Menggunakan VS Code dengan LaTeX Workshop

Tambahkan konfigurasi berikut ke `settings.json`:

```json
"latex-workshop.latex.recipes": [
    {
        "name": "pdflatex -> bibtex8 -> pdflatex x2",
        "tools": ["pdflatex", "bibtex8", "pdflatex", "pdflatex"]
    }
]
```

---

## Memulai dengan Template Ini

### Clone Repository

```bash
git clone https://github.com/MozesJr/Template-Latex-Laporan-Tesis.git
cd Template-Latex-Laporan-Tesis
```

### Kustomisasi Awal

1. **`halaman_judul.tex`** — Ganti `JUDUL BAHASA INDONESIA`, `JUDUL BAHASA INGGRIS`, nama, dan NIM sesuai identitas Anda
2. **`intisari.tex`** dan **`abstract_en.tex`** — Tulis abstrak penelitian Anda
3. **`bab1_pendahuluan.tex` s.d. `bab6_kesimpulan.tex`** — Isi konten setiap bab
4. **`daftar_pustaka.bib`** — Tambahkan entri referensi dalam format BibTeX
5. **`gambar/`** — Simpan semua file gambar yang digunakan dalam laporan

---

## Lisensi

Template ini dibagikan secara bebas untuk keperluan akademik. Atribusi kepada pembuat sangat dihargai.

---

*Dibuat oleh [Mozes Markus Sapari](https://mozesjr.github.io/) — Program Studi Magister Ilmu Komputer, FMIPA, Universitas Gadjah Mada, 2026*
