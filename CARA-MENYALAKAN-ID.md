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

Butuh `cargo` (lewat [rustup](https://rustup.rs)). Ada dua jalan:

**A. Jika mesin punya [Bazel](https://bazel.build)** (bukan `cargo`!):

```bash
cargo xtask install-tools     # memanggil `bazel build ...`, lalu menyalin biner ke ~/.cargo/bin
```

Tanpa Bazel perintah ini gagal dengan `bazel ... No such file or directory`.

**B. Tanpa Bazel: pasang alat satu per satu dengan `cargo install`** (versi mengikuti `MODULE.bazel`;
kompilasinya lama, belasan sampai puluhan menit):

```bash
cargo install mdbook --version 0.5.3
cargo install mdbook-i18n-helpers --version 0.4.0     # menyediakan mdbook-gettext dan mdbook-xgettext
cargo install mdbook-linkcheck2 --version 0.12.0
cargo install mdbook-pandoc --version 0.11.0
cargo install mdbook-svgbob --version 0.3.1
cargo install --path mdbook-course
cargo install --path mdbook-exerciser
```

Pastikan `~/.cargo/bin` ada di `PATH`, lalu cek: `mdbook --version`.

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
| `bazel ... No such file or directory` | Mesin tidak punya Bazel. Pakai jalan B (`cargo install`) di atas |
| `mdbook-...: command not found` | Alat belum terpasang (lihat "Pasang alat"), pastikan `~/.cargo/bin` ada di `PATH` |
| Port 3000 terpakai | Hentikan proses lain di port itu |
| Halaman tetap Inggris | Pastikan memakai `-l id` |
