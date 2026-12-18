# Cara Menyalakan Versi Indonesia

Fork dari [google/comprehensive-rust](https://github.com/google/comprehensive-rust) dengan terjemahan
bahasa Indonesia di branch `terjemahan-id` (file `po/id.po`, 6925 pesan). Terjemahan tidak resmi,
dibuat dengan bantuan AI dan belum ditinjau manusia satu per satu. `README.md` asli proyek ini tidak diubah.

Repo ini **tidak punya Dockerfile**: build-nya butuh banyak alat Rust. Dinyalakan langsung dengan `cargo`.

## Clone

```bash
git clone -b terjemahan-id https://github.com/aliftheprogramer/comprehensive-rust-indo.git comprehensive-rust
cd comprehensive-rust
git remote add upstream https://github.com/google/comprehensive-rust/   # opsional, untuk ambil pembaruan Google
```

Tambahkan `--depth 1` pada `git clone` kalau ingin cepat dan hemat ruang.
Beri nama folder `comprehensive-rust` jika Anda ingin memakai `rakit.sh` dari repo `course-belajar-rust`.

## Pasang alat (sekali saja)

Butuh `cargo` (lewat [rustup](https://rustup.rs)).

```bash
cargo xtask install-tools     # mengompilasi mdbook-course, mdbook-gettext, mdbook-svgbob, dll. (lama)
```

## Nyalakan

```bash
cargo xtask serve -l id       # versi Indonesia, buka http://localhost:3000
cargo xtask serve             # versi Inggris
```

Berhenti dengan `Ctrl+C`. Halaman ter-refresh otomatis saat `po/id.po` diedit.
Peringatan `WARN unclosed HTML tag ...` saat build boleh diabaikan.

## Bangun file statis

```bash
MDBOOK_BOOK__LANGUAGE=id mdbook build -d book/id      # hasil di book/id/html
```

Hasilnya dipakai oleh repo
[course-belajar-rust](https://github.com/aliftheprogramer/course-belajar-rust): jalankan `./rakit.sh` di sana
(skrip itu menyalin `../comprehensive-rust/book/id/html` ke `situs/kursus`).

## Mengedit terjemahan

Edit `po/id.po` lalu lihat hasilnya dengan `cargo xtask serve -l id`.
Salinan file ini juga disimpan di `course-belajar-rust/terjemahan/id.po`: ubah di kedua repo agar tidak berbeda.

Kalau sumber Google berubah dan ada pesan baru:

```bash
git fetch upstream
git merge upstream/main          # selesaikan konflik di po/id.po bila ada
```

## Masalah umum

| Gejala | Solusi |
|---|---|
| `cargo xtask` tidak ditemukan | Jalankan dari folder utama repo ini (yang berisi `Cargo.toml`) |
| `mdbook-...: command not found` | Jalankan `cargo xtask install-tools`, pastikan `~/.cargo/bin` ada di `PATH` |
| Port 3000 terpakai | Hentikan proses lain di port itu |
| Halaman tetap Inggris | Pastikan memakai `-l id` |
