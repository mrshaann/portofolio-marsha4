# Portofolio Website — Annisa Marsha

Website portofolio statis yang direkonstruksi dari:
- File ekspor Figma yang diberikan (`import figma.zip`): screenshot desktop, mobile, dan style guide.
- Website publik Figma Sites: https://form-tokens-17324564.figma.site/

## Teknologi
- HTML5
- CSS3
- JavaScript vanilla
- Google Fonts: Roboto
- Gambar lokal WebP (tidak bergantung pada URL aset Figma)

## Menjalankan secara lokal
1. Ekstrak ZIP ini.
2. Buka folder hasil ekstraksi di Visual Studio Code.
3. Instal ekstensi **Live Server**.
4. Klik kanan `index.html` → **Open with Live Server**.
5. Navigasi menggunakan menu website. Tautan internal menggunakan file `.html` agar berjalan di Live Server maupun Vercel.

## Upload ke GitHub Web
Semua file website sengaja ditempatkan pada satu folder/root tanpa subfolder aset agar lebih mudah diunggah melalui GitHub Web:
1. Buat repository kosong di GitHub.
2. Ekstrak ZIP ini.
3. Buka folder hasil ekstraksi.
4. Pilih semua file (`Ctrl + A`) lalu unggah melalui **Add file → Upload files**.
5. Commit ke branch `main`.

## Deploy ke Vercel
- Framework Preset: Other
- Build Command: kosong
- Output Directory: `.`
- Install Command: kosong
- Root Directory: `./`

`vercel.json` menyediakan rewrite agar halaman dapat dibuka dengan URL bersih, misalnya `/about-me`, `/experiences`, dan `/kokasia`.

## Halaman yang dibuat
- `/` — Home
- `/about-me`
- `/experiences`
- `/personal-project`
- `/contact`
- `/kokasia`
- `/alfamidi`
- `/bnsp`
- `/summarecon`
- `/skenaria`
- `/tatarupa`
- `/final`
- `/branding`
- `/logo-design-competition`

Catatan:
- Route `/summarecon` dibuat berdasarkan screenshot yang tersedia pada ZIP ekspor; route publik Figma Sites saat pemeriksaan mengembalikan 404.
- Route `/final-2` tidak dibuat karena route publik juga mengembalikan 404 dan tidak ada konten halaman yang dapat diverifikasi.
- Halaman detail menggunakan screenshot proyek yang dipotong menjadi panel galeri sebagai visual karya. Struktur halaman, judul, navigasi, kartu, teks, dan responsive layout dibuat sebagai HTML/CSS, bukan menampilkan screenshot seluruh website sebagai satu gambar.
- Beberapa teks proyek mengikuti konten yang terbaca pada website publik. Detail yang tidak tersedia tidak ditambahkan sebagai fakta baru.
