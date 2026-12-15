# **Indonesian Journal of Multidisciplinary on Social and Technology** Homepage: <u>https://journal.ilmudata.co.id/index.php/ijmst</u> Vol. 4 No. 3 (2026) pp: 962-970 <u>0</u> P-ISSN: 2986-6790, e-ISSN: 2986-6782 Sistem Informasi Penerimaan Peserta Didik Baru Berbasis Web Dengan Metode Waterfall 

1Abdil Rambhani, 2Arie Nugraha, 3Futtuh Fauzan Firdhaus, 4Suryaningrat 

1,2,3,4 Program Studi Teknik Informatika, Fakultas Ilmu Komputer, Universitas Pamulang 1abdilno21@gmail.com , 2arnugrha1@gmail.com , 3futtuhfauzan84@gmail.com , 4d02362@unpam.ac.id 

## **Abstrak** 

Penerimaan Peserta Didik Baru (PPDB) merupakan kegiatan administrasi penting di sekolah yang sering kali masih dilakukan secara manual, seperti di SD Negeri 2 Kumpay. Proses pendaftaran yang mengharuskan orang tua hadir secara fisik ke sekolah, mengisi formulir kertas, dan menyerahkan berkas salinan dokumen secara langsung menimbulkan berbagai permasalahan, antara lain rentannya kesalahan penulisan data, risiko kehilangan berkas, serta tidak efisiennya waktu pelayanan. Penelitian ini bertujuan merancang dan membangun sistem informasi PPDB berbasis web yang mampu mengotomatisasi proses pendaftaran peserta didik baru secara daring. Metode pengembangan yang digunakan adalah Waterfall, yang meliputi tahapan analisis kebutuhan, perancangan, pengkodean, pengujian, dan pemeliharaan. Sistem dirancang menggunakan Unified Modeling Language (UML) untuk memodelkan use case, activity diagram, dan class diagram. Hasil pengujian menggunakan Black Box Testing menunjukkan bahwa seluruh fitur sistem berjalan sesuai fungsionalitas yang diharapkan dengan status valid. Sistem ini terbukti mampu meningkatkan efisiensi pengelolaan data pendaftaran, mengurangi beban kerja operator sekolah, serta meminimalisir risiko human error dalam proses administrasi PPDB. 

**Kata Kunci:** Sistem Informasi, PPDB, Web, Waterfall, Sekolah Dasar. 

## **Abstract** 

New Student Admission (PPDB) is an essential administrative activity in schools that is often still carried out manually, such as at SD Negeri 2 Kumpay. The registration process, which requires parents to be physically present at the school to fill out paper forms and submit photocopies of documents, causes various problems including data entry errors, risk of document loss, and inefficient service time. This research aims to design and build a web-based PPDB information system capable of automating the new student registration process online. The Waterfall development method was used, covering requirements analysis, design, coding, testing, and maintenance phases. The system was designed using Unified Modeling Language (UML) to model use cases, activity diagrams, and class diagrams. Black Box Testing results showed that all system features functioned as expected with valid status. The system proved capable of improving registration data management efficiency, reducing the workload of school operators, and minimizing the risk of human error in the PPDB administrative process. 

**Keywords:** Information System, PPDB, Web, Waterfall, Elementary School. 

## **1. Pendahuluan** 

Perkembangan teknologi informasi yang pesat telah mendorong berbagai instansi pendidikan untuk beralih menggunakan sistem digital dalam pengelolaan administrasi. Salah satu bagian administrasi sekolah yang memerlukan perhatian serius adalah proses Penerimaan Peserta Didik Baru (PPDB). Di banyak sekolah, khususnya di daerah pedesaan, proses PPDB masih dilakukan secara manual dengan menggunakan formulir kertas dan pencatatan data yang belum terkomputerisasi [1]. Kondisi ini menyebabkan berbagai kendala operasional seperti data yang tidak konsisten, proses verifikasi yang memakan waktu, serta tingginya potensi terjadinya kesalahan input data oleh petugas [2]. 

Pengelolaan PPDB berbasis web terbukti dapat mengoptimalkan efisiensi dan efektivitas kinerja panitia sekolah dalam mengolah data pendaftaran, jadwal penerimaan, persyaratan, hingga publikasi hasil seleksi [3]. Sistem berbasis web memungkinkan akses yang lebih luas, di mana orang tua atau calon siswa dapat mengakses informasi dan melakukan pendaftaran dari mana saja tanpa harus datang secara langsung ke sekolah [4]. Beberapa penelitian terdahulu juga telah menunjukkan bahwa pendekatan digital dalam PPDB mampu mengurangi biaya operasional, meningkatkan transparansi proses, dan mempercepat waktu pelayanan [5]. 

Di SD Negeri 2 Kumpay yang berlokasi di Kampung Kumpay, Desa Kumpay, Kecamatan Banjarsari, Kabupaten Lebak, Banten, proses PPDB masih sepenuhnya dilakukan secara manual. Orang tua calon siswa harus datang ke sekolah untuk mengambil formulir, mengisi data secara handwriting, dan menyerahkan berkas fotokopi 

Sistem Informasi Penerimaan Peserta Didik Baru Berbasis Web Dengan Metode Waterfall 

962 

1Abdil Rambhani, 2Arie Nugraha, 3Futtuh Fauzan Firdhaus, 4Suryaningrat Indonesian Journal of Multidisciplinary on Social and Technology Vol. 4 No. 3, 2026 

persyaratan. Data yang terkumpul kemudian dicatat ulang oleh operator ke dalam spreadsheet Microsoft Excel. Proses ini tidak hanya membuang waktu tetapi juga rentan terhadap kesalahan transkripsi data dan potensi kehilangan berkas fisik. 

Untuk mengatasi permasalahan tersebut, dalam penelitian ini dirancang sistem informasi PPDB online menggunakan metode Waterfall. Metode Waterfall dipilih karena sifatnya yang terstruktur, sistematis, dan sesuai dengan kebutuhan pengembangan perangkat lunak yang memiliki kebutuhan yang sudah jelas dan terdefinisi dengan baik sejak awal [6]. Model ini memastikan setiap tahapan pengembangan diselesaikan secara berurutan mulai dari analisis kebutuhan, perancangan, implementasi, pengujian, hingga pemeliharaan [7]. Dengan pendekatan ini, diharapkan sistem PPDB yang dihasilkan dapat berjalan sesuai dengan kebutuhan panitia sekolah SD Negeri 2 Kumpay dan memberikan solusi yang efektif terhadap permasalahan administrasi pendaftaran yang selama ini terjadi [8]. 

## **2. Metode Penelitian** 

Penelitian ini dilaksanakan di SD Negeri 2 Kumpay yang berlokasi di Kampung Kumpay, Desa Kumpay, Kecamatan Banjarsari, Kabupaten Lebak, Banten. Tahapan pengumpulan data dilakukan melalui observasi langsung terhadap proses PPDB manual yang berjalan di sekolah, wawancara dengan pihak panitia PPDB dan operator sekolah, serta studi literatur dari jurnal dan buku yang relevan. Analisis kebutuhan sistem dilakukan untuk mengidentifikasi fungsi-fungsi yang diperlukan oleh pengguna, baik admin maupun calon pendaftar. 

## _2.1. Metode Pengembangan Sistem_ 

Sistem informasi PPDB ini dikembangkan menggunakan model Waterfall. Menurut Pressman [6], metode Waterfall merupakan model pengembangan perangkat lunak klasik yang bersifat sekuensial (berurutan) dan memiliki tahapan yang jelas serta terstruktur. Model ini terdiri dari lima tahapan utama yaitu: (1) Communication, tahap komunikasi untuk mengumpulkan kebutuhan sistem melalui observasi dan wawancara; (2) Planning, tahap perencanaan yang mencakup estimasi waktu, sumber daya, dan penjadwalan kegiatan; (3) Modeling, tahap pemodelan menggunakan UML yang menghasilkan use case diagram, activity diagram, dan class diagram; (4) Construction, tahap konstruksi yang meliputi pengkodean program menggunakan PHP Native dengan pola desain MVC serta pembuatan basis data MySQL; dan (5) Deployment, tahap deployment yang mencakup pengujian fungsional menggunakan Black Box Testing dan penyerahan sistem ke pengguna [9]. 

## _2.2. Analisis dan Perancangan Sistem_ 

Perancangan sistem informasi PPDB menggunakan diagram Unified Modeling Language (UML). Interaksi aktor dengan sistem dimodelkan melalui Use Case Diagram yang membagi hak akses ke dalam dua pengguna utama, yaitu admin (panitia PPDB) dan user (orang tua calon siswa). Admin bertugas mengelola data siswa, verifikasi berkas pendaftaran, dan publikasi hasil seleksi, sedangkan user dapat melakukan registrasi akun, login, mengisi formulir pendaftaran, dan mengunggah dokumen persyaratan secara digital [10]. 

DOI: https://doi.org/10.69693/ijmst.v4i2.11307 Lisensi: Creative Commons Attribution 4.0 International (CC BY 4.0) 

963 

1Abdil Rambhani, 2Arie Nugraha, 3Futtuh Fauzan Firdhaus, 4Suryaningrat Indonesian Journal of Multidisciplinary on Social and Technology Vol. 4 No. 3, 2026 



<!-- Start of picture text -->
Login<br>Mengelola<br>Data PPDB Register<br>Melihat<br>Mengelola Profile<br>Data Guru<br>Sekolah<br>Admin Mengatur Mendaftar User<br>Jadwal<br>PPDB<br>PPDB<br>Mengelola Melihat Hasil<br>User<br>Pendaftaran<br>Logout<br><!-- End of picture text -->

Gambar 1. Use Case Diagram Sistem PPDB 

Pada alur sistem yang sedang berjalan (manual), orang tua harus hadir secara fisik ke sekolah untuk mengambil formulir pendaftaran, mengisi data calon siswa secara manual di kertas, kemudian menyerahkan kembali formulir beserta berkas persyaratan. Petugas sekolah kemudian memeriksa kelengkapan berkas dan mencatat data siswa ke dalam buku register serta spreadsheet. Alur ini memerlukan waktu yang lama dan berpotensi menimbulkan kesalahan pada saat pencatatan ulang data. 





<!-- Start of picture text -->
Orang Tua Operator Sekolah / Petugas PPDB Arsip<br>START<br>Orang Tua Data Ke<br>Sekolah<br>Memberikan<br>Formulir<br>Pendaftaran<br>Validasi Formulir<br>Mengisi FormulirPendaftaran Pendaftaran SecaraManual<br>FormulirValid ? -YA MengarsipkanPendaftaranFormulir<br>TIDAK<br>Memberikan informasi<br>bahwa formulir ada yang<br>salah dan memerintahkan<br>untuk mengisi ulang<br>Memberikan informasi<br>bahwa formulir diterima<br>dan menginstruksikan<br>agar mengunggu<br>informasi penerimaan<br>Mengunggu<br>penerimaan peserta<br>didik baru<br>END<br>Gambar 2. Activity Diagram Sistem Berjalan<br><!-- End of picture text -->

DOI: https://doi.org/10.69693/ijmst.v4i2.11307 Lisensi: Creative Commons Attribution 4.0 International (CC BY 4.0) 

964 

1Abdil Rambhani, 2Arie Nugraha, 3Futtuh Fauzan Firdhaus, 4Suryaningrat Indonesian Journal of Multidisciplinary on Social and Technology Vol. 4 No. 3, 2026 

Pada alur sistem usulan berbasis web, orang tua calon siswa dapat mengakses web PPDB dari rumah, mengisi formulir pendaftaran, dan mengunggah dokumen digital persyaratan. Data tersimpan di database dan dapat diverifikasi oleh admin secara langsung melalui dashboard. Hasil seleksi dipublikasikan melalui website sehingga orang tua tidak perlu datang ke sekolah untuk mengetahui status diterima atau ditolaknya pendaftaran. 



<!-- Start of picture text -->
Pengguna (User) Sistem Database<br>START<br>Website dan klikMengunjungi Menampilkan Form<br>pendaftaran Pendaftaran PPDB<br>Mengisi form<br>pendaftaran PPDB<br>Mengecek field dan<br>berkas yang di input<br>pengguna<br>Field sudah<br>Belum lengkap? Sudah<br>Menampilkan pesanada input yangbelum terisi Mengecek NIK siswayang di daftarkan<br>Sudah terdaftar?NIK sudah Belum→ pendaftaran siswaMenyimpan data<br>Menampilkan pesanbahwa NIK sudah<br>tedaftar<br>Menampilkan Data<br>Pendaftaran dan<br>Status Pendaftaran<br>Unduh Bukti<br>Pendaftaran<br><!-- End of picture text -->

Gambar 3. Activity Diagram Sistem Usulan 

## _2.3. Perancangan Basis Data_ 

Penyimpanan data pada aplikasi PPDB online dikelola menggunakan Database Management System (DBMS) MySQL dan dirancang menggunakan diagram kelas (Class Diagram) untuk memetakan relasi antar data. Struktur tabel utama meliputi tabel users, siswa, dokumen, dan pendaftaran. Tabel users menyimpan data akun untuk autentikasi login, tabel siswa menyimpan informasi pribadi calon siswa yang diisi melalui formulir pendaftaran, tabel dokumen menyimpan referensi file unggahan persyaratan, dan tabel pendaftaran menghubungkan data siswa dengan status pendaftaran dan verifikasi admin. Relasi antar tabel dirancang untuk menjaga integritas referensial data. 

DOI: https://doi.org/10.69693/ijmst.v4i2.11307 Lisensi: Creative Commons Attribution 4.0 International (CC BY 4.0) 

965 

1Abdil Rambhani, 2Arie Nugraha, 3Futtuh Fauzan Firdhaus, 4Suryaningrat Indonesian Journal of Multidisciplinary on Social and Technology Vol. 4 No. 3, 2026 



<!-- Start of picture text -->
nun6 ppdb_settings<br>id_guru INT id_setting INT users<br>nip VARCHAR nama_setting VARCHAR id_user INT<br>nama_guru VARCHAR value_setting TEXT username VARCHAR<br>foto_guru VARCHAR updated_at TIMESTAMP password VARCHAR<br>email VARCHAR nama_lengkap VARCHAR<br>jabatan VARCHAR pendaftaran no_hp VARCHAR asal_anak<br>status_kepegawaian id_pendaftaran INT alamat TEXT id_asal INT<br>is_active TINYINT id_siswa INT role ENUM id_siswa INT<br>created_at TIMESTAMP no_pendaftaran VARCHAR 1 is_active TINYINT masuk_sebagai ENUM<br>updated_at TIMESTAMP tanggal_daftar DATE last_login DATETIME asal_anak ENUM<br>tanggal_diterima DATE created_at TIMESTAMP nama_tk VARCHAR<br>kelas_diterima VARCHAR updated_at TIMESTAMP nomor_surat_keterangan_tk<br>status_pendaftaran ENUM lama_belajar_tk VARCHAR<br>siswa<br>keterangan text sekolah_asal VARCHAR<br>kepala_sekolah_nama id_siswa INT tanggal_pindah DATE<br>kepala_sekolah_nip VARCHAR id_user INT dari_kelas VARCHAR<br>verified_by INT nik VARCHAR created_at TIMESTAMP<br>verified_at DATETIME nama_lengkap VARCHAR updated_at TIMESTAMP<br>created_at TIMESTAMP nama_panggilan VARCHAR<br>jenis_kelamin ENUM<br>updated_at TIMESTAMP tempat_lahir VARCHAR dokumen_pendukung<br>orang_tua_wali tanggal_lahir VARCHAR 1-id_siswa INTid_dokumen INT<br>id_orang_tua INTid_siswa INT agama VARCHARkewarganegaraan VARCHAR ktp_orang_tua VARCHAR<br>anak_ke INT kk_orang_tua VARCHAR<br>nama_ayah_kandung VARCHAR akta_calon_siswa<br>nama_ibu_kandung VARCHAR jumlah_saudara_kandung INT pasfoto VARCHAR<br>pendidikan_tertinggi_ayah VARCHAR jumlah_saudara_tiri INT<br>pendidikan_tertinggi_ibu VARCHAR jumlah_saudara_angkat INT catatan TEXTfoto_3x4_jumlah VARCHAR<br>pekerjaan_ibu VARCHARpekerjaan_ayah VARCHARtahun_lahir_ayah INT tinggi_badan DECIMALbahasa_sehari_hari VARCHARberat_badan DECIMAL updated_at TIMESTAMPcreated_at TIMESTAMP<br>golongan_darah VARCHAR<br>nama_wali_siswa VARCHAR penyakit_berat_pernah_diderita<br>alamat TEXT<br>pendidikan_tertinggi_wali VARCHAR<br>hubungan_wali_dengan_anak no_telp VARCHAR<br>tempat_tinggal_bersama VARCHAR<br>pekerjaan_wali VARCHAR<br>created_at TIMESTAMP created_at TIMESTAMP<br>updated_at TIMESTAMP<br>upadted_at TIMESTAMP<br><!-- End of picture text -->

Gambar 4. Class Diagram Sistem PPDB 

## _2.4. Pengujian Black Box_ 

Pengujian fungsionalitas sistem informasi PPDB dilakukan dengan metode Black Box Testing pada fase pengujian sistem. Pendekatan ini memfokuskan pengujian pada spesifikasi fungsional perangkat lunak tanpa mempertimbangkan struktur internal kode program. Setiap fungsi sistem diuji dengan memberikan input tertentu kemudian membandingkan output aktual dengan output yang diharapkan. Pengujian mencakup seluruh fitur utama yang tersedia pada kedua peran pengguna, yaitu admin dan user, meliputi proses registrasi, login, pengisian formulir, pengunggahan dokumen, pengelolaan data oleh admin, hingga validasi input dan keamanan unggahan berkas [11]. 

## **3. Hasil dan Diskusi** 

## _3.1. Implementasi Sistem_ 

Sistem informasi PPDB berbasis web SD Negeri 2 Kumpay diimplementasikan dalam bentuk aplikasi berbasis web menggunakan bahasa pemrograman PHP Native dengan pola desain MVC untuk menjaga keteraturan struktur kode. Tampilan antarmuka sistem hasil implementasi ditunjukkan pada Gambar 5 hingga Gambar 8. 

Halaman utama website (Gambar 5) memuat informasi profil sekolah, syarat pendaftaran, jadwal pelaksanaan PPDB, serta tombol menu pendaftaran. Desain antarmuka menggunakan pendekatan responsive yang memastikan tampilan tetap optimal saat diakses melalui berbagai perangkat. 

DOI: https://doi.org/10.69693/ijmst.v4i2.11307 Lisensi: Creative Commons Attribution 4.0 International (CC BY 4.0) 

966 

1Abdil Rambhani, 2Arie Nugraha, 3Futtuh Fauzan Firdhaus, 4Suryaningrat Indonesian Journal of Multidisciplinary on Social and Technology Vol. 4 No. 3, 2026 



<!-- Start of picture text -->
SDN2Kumpay Beranda Profil PPDB Kontak<br>ESTABLISHED TRADITION<br>Mencetak Generasi Cerdas,<br>Berkarakter,dan<br>Berakhlak Mulia<br>DaftarPPDB → Lihat Profl<br>自 PPD8 2026 0+<br>JADWAL PPDB KUOTA TERSEDIA PENDAFTAR SAAT INI<br>1 Jun - 13 Jul 100 Siswa 6 Orang<br>Gambar 5. Implementasi Halaman Beranda Website<br>localhost/PPDBSDN2/public/login/index Q☆<br>Portal Masuk<br>Slan a   ntuk<br>melanjutkan ke dashboard sekolah.<br>AKREDITASIB<br>Email atau Username<br>onama@emall.com atau NIP/NIS<br>Membangun Kata Sandi Lupa Kata Sandi?<br>ô……<br>Masa Depan<br>Ingat saya di perangkat ini<br>diSDN2Kumpay<br>Masuk →<br>Selamat datang di Portal Akademik. Masuk untuk<br>mengakses kurikulum, laporan kemajuan si s wa, dan<br>pengumuman sekolah terbar<br>Ben   a a man<br>Daftar PPDB / Akun Baru<br>SDN 2 Kumpay<br>Unggul & Berkarakter<br><!-- End of picture text -->

Gambar 6. Implementasi Halaman Login 

DOI: https://doi.org/10.69693/ijmst.v4i2.11307 

Lisensi: Creative Commons Attribution 4.0 International (CC BY 4.0) 

967 

1Abdil Rambhani, 2Arie Nugraha, 3Futtuh Fauzan Firdhaus, 4Suryaningrat Indonesian Journal of Multidisciplinary on Social and Technology Vol. 4 No. 3, 2026 



<!-- Start of picture text -->
SDN 2 Kumpay ×<br>PENERIMAAN PESERTA DIDIK BARU<br>FormulirPendaftaran<br>Silakan lengkapi seluruh informasi di bawah ini dengan benar, Data akan digunakan<br>untuk keperluan administrasi sekolah.<br>Data Identitas Siswa<br>NAMA LENGKAP (SESUAI AKTA)<br>Masukkan nema lengkap<br>NAMA PAMGGILAN NIK / NO. AKTA KELAHIRAN<br>Nama panggilan 16 Digit NIK<br>TEMPAT LAHIR TANGGAL LAHIR<br>Kota/Kabupaten dd/mm/ttt 日<br>JENIS KELAMIN AGAMA<br>σLaki-laki  Perempuan Pilih Agama<br>KEWARGANEGARAAN ANAK KE SAUDARA KANDUNG BAHASA SEHARI-HARI<br>WNI 0 0 Indonesia<br>BERAT (K0) TINOOI (CM) GOL. DARAH SAUDARA TIRI SAUDARA ANOKAT<br>Gambar 7. Implementasi Halaman Form Pendaftaran (User)<br>SDN2KumpayACADEMIC PORTAL PPDB Management Admin SDN 2<br>PenerimaanPeserta Didik Baru<br>品Dashboard Manajemen data pendaftaran siswa baru untuk tahun ajaran 2024/2025. Gunakan panel ini untuk meninjau berkas,<br>memverifikasi status, dan mengelola administrasi calon siswa.<br>PPDB<br>Data Guru g+Tambeh Siowa  Export to Excel TOTAL6 2<br>Jadwal PPDB<br>2 Kelola User<br>NAMA SISWA TEMPAT TANGGAL LAHIR JENIS KELAMIN AGAMA STATUS AKSI<br>Suherman Pandeglang, 18 Oct 2018 Laki-lakl Islam NUNGOU VERIFIKASI<br>Hijaz Januar Ihram Jawa, 10 Jul 2019 Lakilaki Kristen INOOU VERIFIKARI<br>Mamen Surahman Lebak, 20 May 2026 Laki-laki Islam DITERIMA<br>Siswantoro Jawa, 10 Jun 2018 Laki-lakl Islam DITERMA<br>AbdiI Rambhani Jawa, 01 Feb 2020 Laki-laki Islam DITERMA<br> Logout<br>Ar Arioe Nugraiha Pandieglang, 29 Jun 2005 Laki-laki Islam DITERMMA 4<br><!-- End of picture text -->

Gambar 8. Implementasi Halaman Kelola Data Siswa (Admin) 

## _3.2. Pengujian Sistem_ 

Pengujian fungsionalitas aplikasi menggunakan metode Black Box Testing dilakukan terhadap menu utama user dan admin. Hasil ringkasan pengujian disajikan pada Tabel 1. 

|**No**|**Skenario Uji**|**Hasil yang Diharapkan**|**Hasil Pengujian**|**Status**|
|---|---|---|---|---|
|1|Akses halaman utama website|Tampil<br>informasi<br>sekolah<br>dan<br>panduan PPDB|Halaman utama<br>berhasil<br>ditampilkan|Valid|
|2|Registrasi user dengan format email<br>salah|Registrasi gagal, tampil pesan error<br>format email|Sistem<br>memunculkan<br>pesan validasi<br>email|Valid|



DOI: https://doi.org/10.69693/ijmst.v4i2.11307 Lisensi: Creative Commons Attribution 4.0 International (CC BY 4.0) 

968 

1Abdil Rambhani, 2Arie Nugraha, 3Futtuh Fauzan Firdhaus, 4Suryaningrat Indonesian Journal of Multidisciplinary on Social and Technology Vol. 4 No. 3, 2026 

|3|Login dengan password salah|Login gagal dan muncul pesan<br>kredensial salah|Tampil pesan<br>kesalahan dan login<br>ditolak|Valid|
|---|---|---|---|---|
|4|Login dengan data admin benar|Login sukses, diarahkan ke Dashboard<br>Admin|Berhasil masuk ke<br>Dashboard Admin|Valid|
|5|Input NIK kurang dari 16 digit|Penyimpanan gagal, muncul validasi<br>jumlah digit|Sistem<br>memvalidasi dan<br>menolak input NIK|Valid|
|6|Unggah bukti dokumen format .pdf|Dokumen berhasil terunggah dan<br>tersimpan|Dokumen<br>terunggah dengan<br>format pdf|Valid|
|7|Unggah<br>dokumen<br>format<br>tidak<br>didukung (.exe)|Sistem<br>menolak<br>file<br>dan<br>memunculkan pesan error|Muncul pesan<br>validasi format file|Valid|
|8|Kirim pendaftaran dengan formulir<br>belum lengkap|Tombol<br>kirim<br>tidak<br>aktif<br>atau<br>memunculkan validasi|Pendaftaran tidak<br>terkirim sebelum<br>data lengkap|Valid|
|9|Verifikasi berkas calon siswa oleh<br>Admin|Status pendaftaran diperbarui menjadi<br>diterima/ditolak|Status pendaftaran<br>berhasil diperbarui|Valid|
|10|Pencetakan laporan data pendaftar<br>oleh Admin|Menampilkan data rekapitulasi PPDB<br>yang siap dicetak|Laporan<br>rekapitulasi<br>berhasil dicetak|Valid|



Tabel 1. Hasil Pengujian Black Box Testing PPDB 

Berdasarkan hasil pengujian pada Tabel 1, seluruh skenario pengujian fungsionalitas utama aplikasi menunjukkan status valid, yang berarti sistem bebas dari kesalahan logika fungsional dan siap dioperasikan di lapangan. 

## _3.3. Pembahasan_ 

Pengembangan sistem informasi PPDB berbasis website ini membuktikan bahwa metode Waterfall mampu memberikan panduan pengerjaan yang terstruktur dan teratur. Setiap tahapan diselesaikan secara berurutan dengan baik, mulai dari pemetaan kebutuhan panitia PPDB, perancangan antarmuka, pengkodean, hingga pengujian. Secara fungsional, sistem ini berhasil menggantikan prosedur manual pendaftaran yang sebelumnya digunakan di SD Negeri 2 Kumpay. Efisiensi waktu pengelolaan data meningkat secara drastis, karena operator sekolah tidak perlu menyalin data formulir fisik kertas secara manual ke Excel. Data pendaftar secara instan terangkum secara terpusat dalam database MySQL. Pengujian Black Box memvalidasi keamanan server-side di mana sistem menolak unggahan format dokumen yang tidak didukung, memastikan database tetap bersih dan aman dari file sampah [12]. 

## **4. Kesimpulan** 

Berdasarkan hasil perancangan, implementasi, dan pengujian sistem informasi Penerimaan Peserta Didik Baru (PPDB) di SD Negeri 2 Kumpay, dapat disimpulkan bahwa penerapan metode Waterfall berhasil digunakan untuk merancang dan membangun sistem informasi PPDB berbasis web yang terintegrasi serta memiliki struktur pengembangan yang sistematis. Sistem yang dikembangkan mampu mempermudah orang tua atau wali calon peserta didik dalam melakukan proses pendaftaran secara daring dari mana saja tanpa harus datang langsung ke 

DOI: https://doi.org/10.69693/ijmst.v4i2.11307 

Lisensi: Creative Commons Attribution 4.0 International (CC BY 4.0) 

969 

1Abdil Rambhani, 2Arie Nugraha, 3Futtuh Fauzan Firdhaus, 4Suryaningrat Indonesian Journal of Multidisciplinary on Social and Technology Vol. 4 No. 3, 2026 

sekolah. Selain itu, sistem ini juga mampu mengurangi beban kerja operator sekolah karena seluruh data pendaftaran tersimpan secara otomatis, sehingga proses pengelolaan data menjadi lebih cepat, akurat, dan mampu meminimalkan risiko terjadinya human error. Berdasarkan hasil pengujian menggunakan metode Black Box Testing, seluruh fitur yang tersedia pada sistem telah berfungsi sesuai dengan kebutuhan, berjalan dengan valid, aman, dan tidak ditemukan kesalahan logika dalam proses operasionalnya. 

Sebagai saran untuk pengembangan di masa mendatang, sistem PPDB diharapkan dapat diintegrasikan dengan Application Programming Interface (API) WhatsApp Gateway untuk mengirimkan notifikasi otomatis mengenai status verifikasi pendaftaran kepada orang tua atau wali calon peserta didik. Selain itu, sistem juga disarankan agar dapat terhubung secara otomatis dengan basis data Dapodik milik Kementerian Pendidikan guna meningkatkan efisiensi pengelolaan data. Pengembangan antarmuka sistem ke dalam platform mobile berbasis Android maupun iOS juga menjadi rekomendasi agar aksesibilitas dan kemudahan penggunaan sistem dapat semakin ditingkatkan. 

## **Reference** 

- [1] A. Hermawan and A. Rohman, “Analisis implementasi administrasi sekolah,” Reformasi, vol. 11, no. 2, pp. 250–258, 2021, doi: 10.33366/rfr.v11i2.2479. 

- [2] E. P. Sari, A. Wahyuni, and Narti, “Sistem informasi sekolah berbasis web,” IJSE – Indonesian Journal on Software Engineering, vol. 5, no. 1, pp. 87–94, 2019, doi: 10.31294/ijse.v5i1.5862. 

- [3] A. Asari et al., Pengembangan Website. Malang, Indonesia: Media Nusa Creative, 2023. 

- [4] R. Oktapiani, D. Prayudi, E. Triyana, I. Pangestu, R. Kartikasari, and R. Nurfauziah, “Pengembangan sistem informasi penerimaan peserta didik baru (PPDB) berbasis web di SMP Pasundan Rancaekek,” Jurnal Swabumi, vol. 11, no. 1, pp. 85–92, 2023, doi: 10.31294/swabumi.v11i1.15085. 

- [5] A. S. Atmaja, A. S. Sidabalok, M. Raihan, F. A. Putra, and N. I. L. Silalahi, “Perancangan sistem informasi penerimaan peserta didik baru (PPDB) berbasis web,” JUKTISI: Jurnal Komputer dan Teknologi Informasi, vol. 2, no. 3, pp. 515–523, 2024. 

- [6] R. S. Pressman and B. R. Maxim, Software Engineering: A Practitioner’s Approach, 8th ed. New York, NY, USA: McGraw-Hill Education, 2015. 

- [7] A. S. Rosa and M. Shalahuddin, Rekayasa Perangkat Lunak: Terstruktur dan Berorientasi Objek, rev. ed. Bandung, Indonesia: Informatika, 2018. 

- [8] F. Ayu and N. Permatasari, “Perancangan sistem informasi pengolahan data praktik kerja lapangan pada Divisi Humas PT Pegadaian,” Jurnal Intra-Tech, vol. 3, no. 2, pp. 12–26, 2019. 

- [9] H. M. Jogiyanto, Analisis dan Desain Sistem Informasi. Yogyakarta, Indonesia: Andi Offset, 2005. 

- [10] N. Najamudin, W. Bagye, and M. Ashari, “Aplikasi Penerimaan Peserta Didik Baru Berbasis Web pada SMK Negeri 2 Kuripan,” Jurnal Manajemen Informatika dan Sistem Informasi (MISI), vol. 2, no. 2, 2019. 

- [11] I. Sommerville, Software Engineering, 10th ed. Harlow, United Kingdom: Pearson Education, 2016. 

- [12] R. Munir, Algoritma dan Pemrograman dalam Bahasa Pascal dan C, Edisi Revisi. Bandung, Indonesia: Informatika, 2011. 

- [13] M. W. S. Wibowo and T. H. F. Pratama, “Sistem Informasi Penerimaan Peserta Didik Baru (PPDB) Online Berbasis Web (Studi Kasus: SD Negeri 1 Kedungwuni),” Jurnal Sains dan Informatika, vol. 5, no. 2, pp. 89–98, 2023. 

- [14] K. Mustakim, “Perancangan Sistem Informasi Akademik Berbasis Web pada SMA Negeri 1 Bengkayang,” Jurnal Khatulistiwa Informatika, vol. 9, no. 1, pp. 37–44, 2021. 

- [15] S. A. Suharjito, D. Suhendro, and A. Wibowo, “Rancang Bangun Sistem Informasi Penerimaan Siswa Baru Secara Online,” Jurnal Ilmu Komputer dan Sistem Informasi, vol. 8, no. 2, pp. 102–110, 2020. 

DOI: https://doi.org/10.69693/ijmst.v4i2.11307 Lisensi: Creative Commons Attribution 4.0 International (CC BY 4.0) 

970 

