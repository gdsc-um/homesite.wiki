## Gambaran Umum

Situs web GDSC menggunakan [react markdown](https://www.npmjs.com/package/react-markdown) sebagai media rendering konten artikel. Hal ini memungkinkan untuk mengunggah artikel atau konten dalam bentuk `markdown` ketimbang dalam format yang lain. Hal ini juga cukup memudahkan karena setiap elemen pada markdown dapat dilakukan testing secara menyeluruh dan terintergrasi dengan `build system`.

### Prasyarat Umum

1. Memiliki akun Github
2. Telah membaca setidaknya [Basic Markdown Syntax](https://www.markdownguide.org/basic-syntax/)
3. Memahami secara dasar Github Git Flow, baca artikel [Contributing to Project](https://docs.github.com/en/get-started/quickstart/contributing-to-projects) sebaai referensi dasar

### Usefull Tools

Terdapat beberapa tools yang dapat kalian gunakan dalam proses editing markdown secara mudah dan intuitif, diantaranya

1. https://stackedit.io/
2. https://dillinger.io/
3. https://onlinemarkdowneditor.dev/
4. https://vscode.dev/

## Spesifikasi Teknis Markdown

Terdapat beberapa aturan umum yang dtetapkan oleh tim engineering dalam memproses markdown. Berikut ialah beberapa panduan dasar sebelum anda melakukan unggahan markdown pada repository ini. Pada konten markdown, terdapat dua komponen utama yang akan dikonsumsi oleh sistem, yaitu `frontmatter` dan `content`.  Berikut adalah contoh dari struktur dasar markdown:

```markdown
---
frontmatter: terletak diantara tiga garis strip pada awal dokumen
---

content terletak dibawah frontmatter 
```

### Spesifikasi Frontmatter

`frontmatter` ialah metadata atau properti identitas dari markdown yang diunggah, mulai dari judul, tanggal, deskripsi singkat, tag dan thumbnail. Setiap element frontmatter akan menjadi acuan sistem dalam menampilkan artikel pada situs web GDSC. Berikut adalah struktur dari frontmatter yang digunakan pada situs web gdsc

```markdown
---
title: Maksimal 50 karakter
date: "YYYY-MM-DD"
excerpt: deskripsi / summary dari artikel. tidak lebih dari 100 karakter.
tags: [ kategori 1, kategori 2, maksimal 3 kategori]
thumbnail: "URL thumbnail konten, wajib dalam format JPG"
---
```

### Spesfikasi Content

sedangkan pada komponen `content`, terdapat beberapa aturan umum yang ditetapkan untuk melakukan formatting content pada markdown diantaranya:

1. Tidak diperbolehkan adanya `inline-html` / `tag-html` / `inline-css`
```markdown
<!-- CONTOH SALAH -->
<!-- Potongan content dibawah menggunakan tag html. -->
Saya sangat suka dengan topik <b> Web Development </b>

<!-- CONTOH BENAR-->
<!-- Potongan content dibawah menggunakan tag bold sesuai dengan GFM -->
Saya sangat suka dengan topik **Web Development**
```

2. Melakukan cetak tebal menggunakan double-asterisk. Contohnya seperti `**cetak tebal**`
3. Mekakukan cetak miring menggunakan single-asterisk. Contohnya seperti `*cetak-miring*`
4. Diperkenankan untuk menggunakan emoji / emotikon. Daftar emotikon yang didukung oleh sistem dapat dilihat di [getemoji.com](https://getemoji.com/)
5. Image attachment diharapkan menggunakan CDN google drive atau absolute URL storage publik. Hotlinking pada resources situs web asing tidak diperkenankan. (tutorial CDN Google Drive menyusul)
6. Heading selalu dimulai dari H2, hal ini dikarenakan H1 telah diambil alih oleh judul artikel pada frontmatter.

***

### Contoh Markdown 

```markdown
---
title: Cara kami mengembangkan situs web GDSC UM
date: "2023-06-20"
excerpt: Cerita singkat tim engineering dalam membangun infrastruktur sederhana menggunakan Google Sheets dan NextJS
tags: [ infrastruktur, nextjs, webdev]
thumbnail: "https://drive.google.com/uc?id=10eaAzCnE6tQY3cC_4zuWslHuVoZCtoXs"
---

## Gambaran Umum

![Cover Gambar](https://drive.google.com/uc?id=10eaAzCnE6tQY3cC_4zuWslHuVoZCtoXs)

Dalam proses pengembangan situs web GDSC, **banyak** sekali pertimbangan dalam pemilihan *database* untuk menyimpan hasil kuis, terdapat pilihan database diantara:

1. [MySQL](mysql.com)
2. [PostreSQL](posgres:co)
3. [Google Spreadsheet](https://docs.google.com)

Tim engineering pun sempat merasa *kaget* ketika mendengar kata Google Spreadsheet sebagai pengganti database.

> Kadang ga habis pikir bisa make Google Sheets sebagai structured data storage

## Engineering Principles

Dan konten berlanjut seterusnya......

```
***

## Tata Cara Unggah Artikel

Proses unggah artikel akan dijelaskan dan diperagakan melalui web browser interface. Seharusnya tidak terlalu sulit untuk diikuti dan dipahami.

1. Login ke akun Github milik pribadi
2. Kunjungi repository [Situs web GDSC ](https://github.com/GDSC-UM-Indonesia/nextjs_finalproject)
3. Lakukan `fork` pada respitory dengan klik tombol fork
![image](https://github.com/GDSC-UM-Indonesia/nextjs_finalproject/assets/14950309/9c08621d-537b-4493-ae7e-9f6255c80e5d)
4. Klik kolom owner, pilih `username` atau akun pribadi kalian, dan klik **Create Fork**
![image](https://github.com/GDSC-UM-Indonesia/nextjs_finalproject/assets/14950309/52a22a18-22ec-402c-af56-56f1ea6b3b48)
5. Kalian akan diarahkan ke `remote copy` atau hasil fork dari repository utama. Masuklah pada folder `posts`
![image](https://github.com/GDSC-UM-Indonesia/nextjs_finalproject/assets/14950309/0792c5d8-80c9-4104-b5a8-7f7ae1bdfd81)
6. Klik **Add File** pada pojok kanan atas, pilih `upload files` jika kaian telah memiliki file markdown yang telah kalian buat.
7. Drag-n-Drop file kalian pada kotak yang disediakan atau kalian bisa memasukkan secara manual dengan klik **choose your files**
8. Masukkan commit changes dengan format `feat(article): judul singkat` dan deskripsi dengan format:
```
judul: judul artikel
author: nama pembuat artikel
```
9. Pada pilihan commit pilih `Commit directly to the main branch`. Lalu klik **Commit Changes**.
![image](https://github.com/GDSC-UM-Indonesia/nextjs_finalproject/assets/14950309/91213d12-0e4f-4596-bb65-5864015ef452)
10. Setelah file terlah terunggah, buatlah sebuah `pull request` dengan cara klik Contribute, dan klik **Open Pull Request**
![image](https://github.com/GDSC-UM-Indonesia/nextjs_finalproject/assets/14950309/7acf3012-bbbe-4a4a-ac5c-ee9551e3c6a8)
11. Kalian akan diarahkan pada laman Open Pull Request. Biarkan judul Pull Request tetap seperti apa adanya. Ubahlah deskripi sesuai dengan `commit description` yang sama pada saat proses unggah.
![image](https://github.com/GDSC-UM-Indonesia/nextjs_finalproject/assets/14950309/3f2b9c3e-1802-4c38-aa09-105c0eec4020)
12. Jika telah sesuai, klik **Create Pull Request**. Setelah pull request terbuat, mohon untuk memberikan kabar kepada tim technial untuk melakukan review dan pengecekan hingga proses merge
13. Tunggu hingga proses review dan proses merging diselesaikan. Jika terdapat permintaan pengubahan, lakukan perubahan sesuai dengan instruksi tim technical.
14. Selesai.