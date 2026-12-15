(Jurnal Teknologi Informasi) Vol.8, No.2, Desember 2024 

P-ISSN 2580-7927| E-ISSN 2615-2738 



# **RANCANGAN DIGITALISASI ARSIP SURAT MASUK DAN SURAT KELUAR BERBASIS WEB DENGAN** **_VISUAL STUDIO CODE_** (Studi Kasus Pada Bagian Organisasi, Kepegawaian dan Hukum  IAIN Ambon) 

Abu Huraira Kaplale 

_Institut Agama Islam Negeri Ambon_ 

Jl. Dr. H. Tarmizi Taher Kebun Cengkeh Batu Merah Atas Ambon 97128 

```
kaplalekhair@gmail.com
```

**_Abstract_** - Digitalization (Digital Transformation) in Indonesia is still being intensively carried out in the context of completing the 2021–2024 Digital Indonesia Roadmap so that the digitalization process of all aspects can be seen, including banking, education, marketing, offices and organizations. One of the technologies used in the digitalization process is website-based services. The Ambon State Islamic Institute (IAIN) responded by preparing a web-based public service system including SIMPEG (Personnel Management Information System), SIPAK (Credit Score Service Information System) for Lecturers, SIEKA (Electronic Information System for ASN Performance) of the Ministry of Religion. However, there are still several forms of services at IAIN Ambon which are carried out manually, namely managing archives of incoming and outgoing letters in the Organization, Personnel and Legal (OKH) section, so it is necessary to design a web-based archive digitization service for incoming and outgoing letters. This service is designed using a source code editor made by Microsoft, namely Visual Studio Code (VS Code), which is compatible with Windows, macOS and Linux operating systems. The implementation of this plan is a web-based service called the OKH IAIN Ambon Incoming and Outgoing Letter Information System (SIMKA) to assist the performance of OKH IAIN Ambon section employees when creating and storing letter archives. **_Keywords_** - Digitization, Archives, Incoming and Outgoing Mail, Visual Studio Code. 

**_Abstrak -_** Digitalisasi (Transformasi Digital) di Indonesia masih gencar dilakukan dalam rangka menyelesaikan Roadmap Indonesia Digital 2021–2024 sehingga terlihat proses digitalisasi segala aspek, baik Perbankan, Pendidikan, Pemasaran, Perkantoran dan Organisasi. Salah satu teknologi yang digunakan dalam proses digitaliasasi adalah pelayanan berbasis website atau situs. Institut Agama Islam Negeri (IAIN) Ambon merespon dengan menyiapkan sistem layanan publik berbasis web diantaranya SIMPEG (Sistem Infromasi Manajemen Kepegawaian), SIPAK (Sistem Infromasi Pelayanan Angka Kredit) bagi Dosen, SIEKA (Sistem Informasi Elektronik Kinerja ASN) Kemenag. Tetapi masih terdapat beberapa bentuk layanan di IAIN Ambon yang dilakukan secara manual yaitu pengelolaan Arsip surat masuk dan surat keluar pada Bagian Organisasi, Kepegawaian dan Hukum (OKH) maka perlu dirancang sebuah layanan digitalisasi Arsip surat masuk dan surat keluar  berbasis web. Layanan ini dirancang dengan menggunakan editor source code buatan Microsoft yaitu _Visual Studio Code (VS Code)_ yang kompatibel dengan sistem operasi Windows, macOS, dan Linux. Implementasi  dari rancangan ini adalah layanan berbasis web dengan nama Sistem Informasi Surat Masuk dan Surat Keluar (SIMKA) OKH IAIN Ambon untuk membantu kinerja pegawai bagian OKH IAIN Ambon saat pembuatan dan penyimpanan arsip surat. 

**_Kata Kunci_** -  Digitalisasi, Arsip, Surat Masuk dan Keluar, Visual Studio Code. 

## I. PENDAHULUAN 

Perkembangan teknologi informasi terus mengalami peningkatan seiring dengan bertambahnya zaman saat ini, selama peradaban manusia masih ada, teknologi akan terus menjadi bagian terpenting dalam kehidupan. Teknologi informasi dikenal lebih luas saat ini dengan istilah Teknologi Informasi dan Komunikasi (TIK) mencakup semua teknologi komunikasi, seperti ponsel, internet, Wi-Fi, komputer, perangkat lunak, komunikasi video, jejaring sosial, dan lainnya. Teknologi informasi adalah suatu teknologi yang memanipulasi data untuk menghasilkan informasi berkualitas, seperti informasi yang relevan, akurat, dan tepat waktu yang digunakan untuk keperluan individu, perusahaan, dan pemerintah . Aplikasi layanan sebagai bentuk teknologi informasi memungkinkan pengguna 

untuk mengakses, mengambil, menyimpan, mengirim dan memanipulasi informasi dalam bentuk digital. Teknologi informasi menghilangkan batas jarak dan mengurangi perbedaan antara orang-orang di kota dan perdesaan. Kecepatan penyebaran informasi tidak lagi dihambat oleh perbedaan waktu dan lokasi, serta heterogenitas demografis. 

Mendorong adopsi teknologi adalah salah satu transformasi menuju Indonesia digital yang saat ini banyak terlihat proses digitalisasi segala aspek, baik Perbankan, Pendidikan, Pemasaran, Perkantoran dan Organisasi. Salah satu teknologi yang digunakan dalam proses digitaliasasi adalah pelayanan berbasis website atau situs. Kementerian Agama (kemenag) adalah salah satu organisasi pemerintah yang sudah ber transformasi digital dengan memiliki layanan berbasis website (web) di hampir seluruh unit kerja dibawahnya baik tingkat 

208 

Fr (Jurnal Teknologi Informasi) Vol.8, No.2, Desember 2024 

P-ISSN 2580-7927| E-ISSN 2615-2738 

pusat, kantor wilayah, perguruan tinggi, dan  kantor kementerian agama kabupaten/kota. Sampai saat ini kemenag terus melakukan pengembangan layanan digital dengan regulasi pendukung untuk menyiapkan masyarakat digital, ini menjadi perhatian kemenag menuju Indonesia Digital 2021-2024. 

Menyikapi hal di atas, Institut Agama Islam Negeri (IAIN) Ambon merespon dengan menyiapkan talenta digital dalam mengadopsi teknologi layanan publik di lingkungan IAIN Ambon. bagian Organisasi, Kepegawaian dan Hukum (OKH) IAIN Ambon adalah salah satu sub unit kerja yang telah menghadirkan Sistem layanan publik berbasis web diantaranya SIMPEG (Sistem Informasi Manajemen Kepegawaian), SIPAK (Sistem Informasi Pelayanan Angka Kredit) bagi Dosen, SIEKA (Sistem Informasi Elektronik Kinerja ASN) Kemenag, dan Aplikasi Satyalancana Kemenag, tetapi masih terdapat sistem kerja bagian OKH yang perlu di digitalisasikan yaitu pengelolaan arsip surat masuk dan surat keluar. 

Sampai dengan saat ini sistem pengarsipan pada sub unit OKH IAIN Ambon dilakukan dengan cara konvensional dimana prosesnya secara manual yang informasinya terekam dalam media kertas berupa tulisan tangan atau ketikan. Hal ini meniadi masalah saat melakukan pencarian kembali sebuah dokumen pada sistem arsip manual, dengan banyaknya dokumen tersimpan pada tempat penyimpanan arsip tentu membutuhkan waktu yang lama untuk menemukan kembali arsip dokumen yang diinginkan. Masalah lain yang muncul adalah ruang atau tempat penyimpanan terbatas sementara dokumen surat terus bertambah setiap harinya. Berdasarkan masalah yang ada, maka perlu di buat satu layanan digital yang menampung seluruh dokumen surat masuk dan surat keluar berbasis website, digitalisasi arsip atau arsip elektronik memberi manfaat: (1) kecilnya kemungkinan hilangnya dokumen; (2) cepat ditemukan; (3) berbagi arsip dengan mudah; (4) sangat aman dari segi penyimpanan. 

Dengan demikian perlu di adakan kajian tentang bentuk digitalisasi arsip berbasis web yang sesuai dengan alur kerja tata persuratan pada bagian Organisasi, Kepegawaian dan Hukum IAIN Ambon. 

## _A. Digitalisasi_ 

Digitalisasi adalah proses mengubah data analog menjadi digital melalui penggunaan teknologi dan data digital dalam sistem pengoprasian otomatis atau sistem terkomputerisasi. 

Kinza Yasar (2023), Digitalisasi adalah proses mengubah informasi analog menjadi format digital. Dalam format ini, informasi diorganisasikan ke dalam unit data terpisah yang disebut _bit_ yang dapat dialamatkan secara terpisah, biasanya dalam kelompok multi-bit yang disebut _byte_ . Kinza Yazar menggambarkan kerja sebuah proses konversi analog ke digital seperti pada gambar 1. 

Proses konversi dari analog ke digital disebut Digitisasi, digitisasi bertujuan untuk mengoptimalkan 

proses internal, seperti mengotomatisasi proses dan mengurangi penggunaan kertas. Digitisasi juga bisa berarti mengubah sesuatu yang dulunya analog menjadi digital. Contohnya, dokumen tertulis di kertas dapat didigitalkan menjadi dokumen elektronik dalam format _pdf_ atau _doc_ . 



<!-- Start of picture text -->
M-E→L<br><!-- End of picture text -->

Analog signal Digital signal 

_Gambar 1. Diagram Alur Kerja Analog ke Digital_ 

Menurut Verihubs (2022), Proses digitalisasi dapat dibuat dalam tiga tahapan besar. Mulai dari proses sampling, kuantisasi, dan terakhir proses pengkodean data yang sudah didapatkan : 

1. Tahap Sampling: Tahap ini dilakukan dengan mengambil contoh besaran sinyal dan data analog secara teratur dan berurutan pada titik tertentu. Tujuan utama dari tahap ini adalah untuk mendapatkan gambaran kasar tentang data yang ada di lapangan untuk keperluan proses digitalisasi berikutnya. 

2. Tahap Kuantisasi: Tahap kedua dalam proses digitalisasi adalah kuantisasi. Ini dilakukan untuk mengidentifikasi segmen atau kategori sampel yang telah dikumpulkan pada tahap pertama. Ini akan dilakukan dengan kriteria yang jelas sehingga sampel menjadi mudah diidentifikasi dan dikenali. 

3. Tahap Pengkodean: Setelah data dikategorisasi secara sistematis, bentuknya diubah menjadi deret kode yang dapat dibaca oleh mesin atau perangkat komputer. Pengkodean ini akan berakhir sebagai file digital yang dapat dilihat pada perangkat display. Data akan diubah ke dalam bentuk kode digital biner, yang dapat dibaca oleh setiap sistem di seluruh dunia. 

## _B. Website_ 

Website merupakan kumpulan halaman situs yang terletak di World Wide Web (WWW) di Internet, biasanya tergabung dalam sebuah domain atau subdomain. Halaman web adalah dokumen yang ditulis dalam format HTML (Hyper Text Markup Language), yang hampir selalu dapat diakses melalui protokol HTTP, yang mengirimkan informasi dari server situs ke browser web pengguna. Semua publikasi yang ditemukan di website-website tersebut dapat menjadi jaringan data yang sangat besar. 

Menurut _Gregorius (2000)_ , Website merupakan kumpulan web yang saling terhubung dan seluruh file saling terkait. Web terdiri dari halaman dan kumpulan halaman yang disebut dengan homepage. _Lukmanul_ 

209 

(Jurnal Teknologi Informasi) Vol.8, No.2, Desember 2024 

P-ISSN 2580-7927| E-ISSN 2615-2738 



_Hakim (2004)_ , Website merupakan fasilitas internet yang menghubungkan dokumen dalam lingkup lokal mauun jarak jauh. Dokumen dalam website disebut dengan webpage dan link dalam website dapat digunakan oleh pengguna untuk beralih dari satu halaman ke halaman (hyertext) lain baik antar halam yang disimpan di server yang sama maupun dalam server yang ada di seluruh dunia. Halaman (page) dapat di akses atau di baca melalui browser seperti Google Chrome, Mozilla Firefox dan lain sebagainya. 

Tim Berners-Lee (1990), memperkenalkan website pertama kali dengan menjelaskan tentang tiga teknologi dasar website yaitu “(1) HTML (Hyper Text Markup Language) yang merupakan bahasa markup atau format untuk halaman web. (2) URI (Uniform Resource Identifier) merupakan sebuah alamat unik untuk membuka halaman situs. URI ini berfungsi untuk mengidentifikasi sumber daya yang ada pada web. URI saat ini sering di sebut dengan URL (Uniform Resource Locator). (3) HTTP (Hyper Text Transfer Protocol) yang memungkinkan seseorang untuk mengambil kembali sumber daya yang terkoneksi dengan semua situs web”. 

Yuhefizar, HA Mooduto, dan Rahmat Hidayat (2009) mengelompokkan jenis web, lebih diarahkan berdasarkan pada fungsi, sifat dan Bahasa pemograman yang digunakan, antara lain: 

- _(1)_ Jenis website berdasarkan sifat: _Website Dinamis_ adalah sebuah website yang berisi konten yang selalu berubah setiap saat, contohnya website toko online, website internet banking, dll. _Website Statis_ merupakan website yang kontennya sangat jarang diubah, contohnya website landing page. 

- _(2)_ Jenis website berdasarkan tujuan: _Personal Website_ adalah situs web yang berisi informasi pribadi seseorang. _Corporate web_ , website yang dimiliki oleh perusahaan. _Portal Web_ , website yang memiliki banyak layanan berita, email dan jasa-jasa lainnya. _Website Media Sharing_ , web yang bertujuan untuk berbagi media antar pengguna seperti gambar, video, musik. Contohnya: Flickr, Youtube, Soundcloud. _Forum Website_ adalah website yang digunakan sebagai sarana diskusi pengunjungnya, selain itu juga terdapat beberapa website lain seperti e- government, e-banking, e-payment, e-procurement dan sebagainya. 

- (3) Jenis website berdasarkan bahasa pemrograman: _Server side_ adalah web yang menggunakan bahasa pemrograman yang tergantung pada tersedianya server seperti PHP, ASP dan sebagainya. Jika tidak ada server, maka website yang dibangun menggunakan bahasa pemrograman tidak dapat berfungsi sebagaimana mestinya. _Client side_ adalah website yang tidak membutuhkan server dalam menjalankannya, website ini cukp di akses melalui browser. 

## _C. Visual Studio Code_ 

Visual Studio Code adalah editor source code buatan Microsoft yang dapat digunakan di komputer desktop. Ini mendukung JavaScript, TypeScript, dan Node.js, dan memiliki ekosistem pengembangan yang luas yang mendukung berbagai bahasa pemrograman dan runtime lainnya, seperti C++, C#, Java, Python, PHP, Go, dan.NET. 

Alessandro Del Sole (2021), Visual Studio Code adalah alat pengembangan sumber terbuka dan lintas platform yang berfokus pada pengeditan kode di berbagai skenario pengembangan, termasuk pengembangan web, seluler, dan cloud. Banyak sekali fitur-fitur yang disediakan oleh Visual Studio Code, diantaranya Intellisense, Git Integration, Debugging, dan fitur ekstensi yang menambah kemampuan teks editor. Fitur-fitur tersebut akan terus bertambah seiring dengan bertambahnya versi Visual Studio Code. Pembaruan versi Visual Studio Code ini juga dilakukan berkala setiap bulan, dan inilah yang membedakan VS Code dengan teks editor-teks editor yang lain : 

- (1) _IntelliSense:_ Fitur cerdas untuk menyelesaikan kode yang mempertimbangkan konteks saat mengetik secara otomatis sehingga developer dapat menulis kode lebih cepat dan kurang kesalahan. 

- (2) _Run and Debug:_ Visual Studio Code memiliki fitur bawaan untuk menjalankan dan mendebugging kode untuk berbagai bahasa pemrograman. Untuk menemukan dan memperbaiki masalah, programmer dapat menetapkan breakpoint, memeriksa variabel, dan menelusuri kode. 

- (3) _Built-in Git:_ Fitur Visual Studio Code mengintegrasikan Git sehingga developer dapat mengelola versi kontrol secara langsung di editor. Dengan kata lain, fitur ini memungkinkan developer untuk mengatur dan mengubah repositori tanpa beralih ke client Git yang berbeda. 

- (4) _Extensions:_ Visual Studio Code memiliki ekstensi sangat luas dan dapat diakses di marketplace-nya. ekstensi ini memiliki kemampuan untuk mendukung berbagai bahasa pemrograman, framework, dan alat lainnya, memungkinkan developer untuk menyesuaikan editor dengan kebutuhan yang diinginkan. 

- (5) _Tema yang dapat disesuaikan_ : Editor ini memiliki berbagai tema sehingga dapat mengubah tampilan dan skema warna agar sesuai dengan preferensi dan mengurangi ketegangan mata selama sesi coding yang panjang. 

_D. Arsip_ Menurut Pasal 1 angka 2 Undang-Undang Nomor 43 Tahun 2009 tentang kearsipan, 

210 

(Jurnal Teknologi Informasi) Vol.8, No.2, Desember 2024 

P-ISSN 2580-7927| E-ISSN 2615-2738 



pengertian arsip adalah rekaman kegiatan atau peristiwa dalam berbagai bentuk dan media yang sesuai dengan perkembangan teknologi informasi dan komunikasi yang diterima oleh Lembaga negara, pemerintah daerah, lembaga pendidikan, perusahaan, organisasi politik, organisasi kemasyarakatan, dan perorangan dalam pelaksanaan kehidupan bermasyarakat, berbangsa dan bernegara. 

Basir Barthos (2005), menyebutkan bahwa Arsip adalah setiap catatan tertulis baik dalam bentuk gambar ataupun bagan yang memuat keterangan-keterangan mengenai sesuatu obyek (pokok persoalan) ataupun peristiwa. Arsip tersebut dibuat orang untuk membantu daya ingatan orang itu pula. Menurut Sularso Mulyono (1995), arsip adalah penempatan berbagai kertas dalam suatu tempat penyimpanan yang baik sesuai aturan yang sudah ditentukan terlebih dahulu. Sehingga, setiap kertasnya bisa ditemukan cepat dan mudah ketika waktunya dibutuhkan. Ada beberapa hal yang harus ditangani secara menyeluruh agar pengelolaan arsip menjadi lancar. Salah satunya adalah sistem kearsipan. Selama ini, sistem kearsipan disimpan secara manual, yaitu di filling cabinet atau lemari cabinet, sehingga tidak efisien dan efektif dalam hal ruang, waktu, dan biaya. Peralatan seperti filling cabinet, map, rak, dan lainnya diperlukan untuk ruang arsip manual. Arsip yang dikelola secara manual membutuhkan waktu yang lama untuk ditemukan karena tidak terorganisir dengan baik dan membutuhkan biaya yang tinggi untuk membeli dan membelanjakan peralatan kearsipan mahal. Akibatnya, arsip memerlukan perawatan dan pemeliharaan. 

Ada beberapa hal yang harus ditangani secara menyeluruh agar pengelolaan arsip menjadi lancar. Salah satunya adalah sistem kearsipan. Selama ini, sistem kearsipan disimpan secara manual, yaitu di filling cabinet atau lemari cabinet, sehingga tidak efisien dan efektif dalam hal ruang, waktu, dan biaya. 

organisasi bagian OKH maka pimpinan yang menjadi subyek penelitian adalah Kepala Bagian OKH, Kepala Sub Bagian Kepegawain, dan Kepala Sub Bagian Organisasi dan Hukum. 

Obyek yang menjadi kasus pada bagian OKH adalah pengelolan arsip surat masuk dan surat keluar yang masih konvensional, sehingga perlu dilakukan pengembangan menjadi sistem arsip secara digital atau digitalisasi Arsip. 

Sumber data diperoleh secara langsung (primer) dan secara tidak langsung (sekunder), informasi data primer di peroleh peneliti karena metode wawancara langsung dengan kepala bagian Organisasi, Kepegawaian dan Hukum, dan Kepala Sub Bagian Kepegawaian. Sementara informasi sekunder diperoleh peneliti  melalui metode observasi atau pengamatan dari proses arsip dengan catatan atau kendali surat masuk dan surat keluar, Jenis data sekunder juga di dapat dari sumber data internet melalui jurnal yang terpublikasi online yang memiliki relevansi dengan penelitian ini. 

   - Tahap penelitian sebagai berikut 

1. Tahap Pengumpulan Data: Penelitian ini melakukan pengumpulan data melalui pengamatan (observasi), wawancara, dan studi pustaka. 

2. Tahap Analisa dan Perancangan Sistem: proses penggunaan perangkat lunak (software) seperti XAMPP,  Visual Studi Code, dan Browser, untuk desain sebuah sistem informasi pengelolaan surat masuk dan surat keluar menjadi informasi digital dalam sebuah layanan Digitalisasi Arsip berbasis Website. 

Tahap analisa dan perencanaan sistem dilakukan sebagai berikut : 

- _a) Analisis Kebutuhan Layanan Digital_ 

Arsip adalah catatan aktivitas atau peristiwa yang dibuat dan disimpan oleh suatu organisasi, individu, atau kelompok masyarakat menggunakan kemajuan teknologi informasi dan komunikasi. 

## II. METODE PENELITIAN 

Penelitian ini menggunakan pendekatan penelitian kualitatif dengan metode studi kasus, penelitian ini memperoleh data utama dari pengamatan (observasi) dan wawancara. Setelah itu peneliti akan menganalisis data yang didapat sehingga memungkinkan atau melahirkan rancangan sebuah sistem sampai dengan tahapan implementasi hasil rancangan. Hasil yang ingin di capai dari rancangan ini adalah tercapai sebuah sistem informasi atau sistem digital yang mampu mengelola surat masuk dan surat keluar atau Digitalisasi Arsip Berbasis Web dengan menggunakan visual studio code sebagai editor source. 

- _b) Perangkat Yang Tersedia_ 

- _c) Desain_ 

- _d) Penulisan Kode Program_ 

- _e) Pengujian_ 

## III. HASIL DAN PEMBAHASAN 

A. Analisis Data 

Peneliti telah melakukan Analisis untuk mendapatkan data utama rancangan sistem, yaitu : 

_1. Pengumpulan Data_ 

Peneliti melakukan pengamatan langsung atau survei ke lapangan untuk mengetahui aktivitas kerja pada Bagian Organisasi, Kepegawaian dan Hukum (OKH) IAIN Ambon dengan objek pengamatan pada proses pengarsipan surat masuk maupun surat keluar. Berikut adalah sistem kerja yang saat ini terjadi pada bagian OKH khususnya pengelolaan arsip surat masuk dan surat keluar. 

Subyek penelitian oleh staf dan pimpinan khususnya pada bagian Organisasi, Kepegawain dan Hukum di IAIN Ambon, berdasarkan struktur 

211 

er (Jurnal Teknologi Informasi) Vol.8, No.2, Desember 2024 

P-ISSN 2580-7927| E-ISSN 2615-2738 

_Tabel 1 Sistem Pengelolaan Arsip Surat Masuk Dan Surat Keluar Bagian OKH IAIN Ambon_ 

|Katego<br>ri Surat|Pegawai|Kabag.<br>OKH|Kasubbag<br>. OKH|Pegawai|
|---|---|---|---|---|
|Surat<br>Masuk|1. Surat diterima;<br>2. Diolah dilampiri<br>lembar disposisi<br>ditulis identitas<br>sura dan dicatat<br>dalam Buku<br>kendali surat<br>masuk ditulis<br>kode, tanggal,<br>tujuan, dan<br>perihal surat;<br>3. Surat diteruskan<br>kepada<br>pimpinan/yang<br>dituju.|Disposis<br>i yang<br>diberika<br>n<br>ditindak<br>lanjuti<br>kepada<br>penerim<br>a<br>disposisi|Disposisi<br>yang<br>diberikan<br>ditindakl<br>anjuti<br>kepada<br>pegawai<br>denga<br>mengola<br>h surat<br>sesuai<br>catatan<br>pimpinan|1. Meneri<br>ma<br>surat;<br>2. Mengol<br>ah surat<br>sesuai<br>catatan<br>disposis<br>i;<br>3. Menya<br>mpaika<br>n<br>kepada<br>peneri<br>ma<br>surat;<br>4. Diarsipk<br>an di<br>lemari<br>Arsip.|
|Surat<br>Keluar|1. Menerima Surat<br>masuk sesuai<br>catatan<br>disposisi;;<br>2. Membuat<br>konsep dan<br>diketik sesuai<br>permintaan<br>surat;<br>3. Surat diserahkan<br>kepada pimpinan<br>untuk dikoreksi,<br>di paraf dan di<br>mintakan tanda<br>tangan;<br>4. Setelah<br>ditandatangani,<br>surat dicatat dan<br>diberi nomor|Koreksi<br>dan<br>melakuka<br>n paraf<br>surat<br>balasan|Koreksi<br>surat<br>balasan<br>sesuai<br>disposisi.|satu<br>surat<br>untuk<br>dikirim<br>sebagai<br>balasan<br>satu<br>disimpan<br>dalam<br>filling<br>kabinet<br>sesuai<br>klasifikasi<br>.|



Peneliti melakukan wawancara dengan Hasil keimpulan bahwa pengelolaan arsip surat masuk dan masuk keluar pada bagian OKH masih dilakukan secara manual, berikut hasil kesimpulan dari wawancara : 

- a) Tugas utama bagian organisasi, kepegawaian dan hukum yaitu Membantu Kepala Biro AUAK dalam penataan organisasi, tata laksana, kepegawaian, dan peraturan berdasarkan kebijakan yang ditetapkan oleh Rektor ( _jawaban oleh kepala bagian OKH_ ); 

- b) Bagaimana proses pengarsipan surat masuk/ surat keluar yang diterapkan  selama ini pada bagian OKH IAIN Ambon  : Surat masuk diterima, Diolah dilampiri lembar disposisi (ditulis identitas surat) dan dicatat dalam buku kendali (ditulis kode, tanggal, tujuan, informasi surat) kemudian disimpan dalam lemari arsip _(Jawaban oleh staf OKH);_ 

- c) Surat masuk apa saja yang menjadi tanggung jawab bagian OKH untuk di tindaklanjuti menjadi surat keluar : jenis surat balasan dari bagian OKH adalah Surat Tugas, Surat Izin/cuti, Penerbitan SK Kegiatan, Usul pangkat, usul kenaikan jabatan, SK Kenaikan Jabatan _(Jawaban oleh Kepala Subbagian Kepegawaian)_ . 

- d) kendala yang di hadapi untuk melakukan pencarian atau kegiatan menemukan kembali sebuah dokumen arsip yang di perlukan sewaktu-waktu : Pencarian dokumen penting atau dokumen terdahulu memerlukan waktu lama karena pencarian secara manual pada lemari arsip _(Jawaban oleh Kepala Subbagian Kepegawaian dan Staf Kepegawaian)_ . 

- e) Pola klasifikasi arsip dilakukan oleh bagian OKH khusunya pegawai yang di tugaskan : Klasifikasi berdasarkan jenis surat dengan map masing-masing _(Jawaban Oleh Staf Kepegawaian)._ 

Peneliti menggunakan beberapa literature sebagai penunjang hasil penelitian tentang rancangan sistem digitalisasi arsip berbasis web. Pencarian informasi bersumber dari buku, jurnal atau karya ilmiah terdahulu, dan media jaringan internet. 

Firman Ibrahim, Philip Broos, Candra Mecca Susyana, Muthmainnah. _“Perancangan Sistem Informasi E-Arsip Dokumen di Bappelitbang Kota Bandung Berbasis PHPRAD”_ dalam Jurnal Teknologi Informasi dan Komunikasi. Penulis membuat Aplikasi E-Arsip Dokumen berbasis website serta menggunakan PHPRAD sebagai program aplikasi serta XAMPP Server berupa Apache dan MySQL sebagai server local. 



<!-- Start of picture text -->
Membawa<br>Dokumen<br>Mencatat Nama<br>Dokumen<br>Pegawai<br>degawai Simpan di<br>ruang arsip<br>Bagian Organisasi, Kepegawaian dan<br>Hukum<br>Gambar 2 Sistem sedang berjalan di bagian OKH<br><!-- End of picture text -->

Sedangkan Struktur Navigasi digunakan sebagai alur dari suatu program serta UML dan DFD digunakan untuk merepresentasikan alur proses kerja antar fungsi. Ahmad Nouvel, Sutrisno, Rizkika Indriani _“Informasi Surat Masuk Dan Surat Keluar Berbasis_ 

212 

J (Jurnal Teknologi Informasi) Vol.8, No.2, Desember 2024 

P-ISSN 2580-7927| E-ISSN 2615-2738 

_Web Pada Suatu Instansi”_ termuat pada Indonesian Journal on Software Engineering (IJSE) Universitas Bina sarana informatika, tahun 2021. Dalam pembahasan Pembuatan sistem perangkat lunak ini memakai Atom text editor dan  database yang tersimpan di MySQL, metodologi yang digunakan adalah metode waterfall yaitu pendekatan dalam pengembangan perangkat lunak dengan tahapan analisis kebutuhan, perancangan, implementasi, pengujian, dan pemeliharaan. 

Fauziah, penulis buku _“Konsep Dasar Perancangan WEB”_ Penerbit Mitra Wacana Media, 2013. memperkenalkan Pengertian dasar HTML, sebagai pendukung bahasa Pemrograman web, dimana pendukung dasar dari bahasa pemrograman ini dintegrasikan dengan internet dan pembuatan codingnya menggunakan notepad ; 

Ridho Syawali, Anjeng Puspita Ningrum, Arisantoso, dalam buku _“ Perancangan Aplikasi E- Commerce Berbasis Website Pada Tokomedia”_ penerbit Eureka Media Aksara, 2023. buku ini memberikan informasi tentang konsep dan analisis sistem, kebutuhan fungsional dan non fungsional, pemodelan perangkat lunak, dan perancangan basis data. 

Sumber data yang digunakan oleh peneliti juga adalah media jaringan internet, peneliti melakukan unduh beberapa software pendukung untuk merancang digitalisasi arsip berbasis web, Visual Studion Code version 1.9 sebagai Text editor rancangan layanan, XAMPP for windows  version 7.4  sebagai web server layanan dan mendukung aplikasi Apache, MySQL, dan PHP, 

## 2. _Pemodelan Sistem_ 

Tahapan pemodelan sistem ini peneliti menggunakan _Use Case diagram_ untuk menggambarkan sistem yang sedang berjalan. Berikut ini merupakan _Use Case_ dari sistem yang sedang berjalan. 

Dapat dilihat dari gambar 2 bahwa pegawai pada Bagian Organisasi Kepegawaian, dan Hukum memiliki tugas untuk mencatat nama dokumen, Mengelola dokumen yang masuk, dan membawa dokumen ke ruang arsip. Selain itu, pejabat bagian OKH hanya menerima dokumen dan melakukan disposisi surat masuk atau melakukan paraf surat balasan untuk proses surat keluar. 

## _3. Identifikasi pengguna layanan_ 

Peneliti melakukan jenis pengguna yang akan memakai layanan digitalisasi arsip surat masuk dan surat keluar. 

_Tabel 2 Identifikasi Pengguna Layanan_ 

|Pengguna||Kewenangan|
|---|---|---|
|Admin|(a)|Akses data menu dokumen|
||(b)|Akses data menu disposisi|
||(c)|Akses data menu user (pegawai)|
||(d)|Akses data menu jenis dokumen|
|User|(a)|Akses data menu dokumen|



## B. Desain Sistem 

Tahapan desain ini peneliti akan menggambarkan diagram alur sistem yang digunakan untuk layanan, Use Case Diagram, Class Diagram, dan Activite Diagram. Peneliti juga akan membuat storyboard layanan yang akan menampilkan tampilan layanan digitalisasi arsip. _1. Use case diagram_ 

Berikut adalah use case diagram yang digunakan untuk menggambarkan hubungan interaksi antara sistem yang dibuat dan pengguna layanan, mendeskripsikan tipe interaksi antara pengguna sistem dengan sistemnya. 

Use case diagram ini menggambarkan peran Admin dan User, admin memiliki kewenangn penuh terhadap sistem yang dirancang sementara user diberikan kewenangn terbatas. 



<!-- Start of picture text -->
Šistem Informasi Surat Masuk dan surat Keluar<br>PengguneMenghapus Menccan Megubah<br>(Extend) [Extend} (002<br>Mengelola<br>Pengguna [Extend}<br>{Include}<br>Pengguna<br>Login<br>DokumenMenicari Megubah<br>Extend<br>MengelolaDolumen<br>大<br>Admin MenambahDdkumen3enis User<br>[Extend} (Extend}<br>ceenMenglole<br>Menaimbah<br>Disposisi<br>Dokumen<br>(Extend)(Extend)<br>Mengelola<br>Disposisi<br>Log Out<br><!-- End of picture text -->

_Gambar 3 Use Case Diagram Sistem Digitalisasi Arsip_ 

213 

J (Jurnal Teknologi Informasi) Vol.8, No.2, Desember 2024 

P-ISSN 2580-7927| E-ISSN 2615-2738 

## _2. Class Diagram_ 

Hubungan antara kelas dan aplikasi yang dibangun digambarkan dalam diagram ini. Struktur layanan digitalisasi arsip surat masuk dan surat keluar digambarkan di sini. 



<!-- Start of picture text -->
Dokumen Disposisi<br>+id dokumen +id_disposisi<br>+nama dokumen +jabatan<br>Login Pengguna +no_kop +tambah ()<br>+id_pengguna 1 1.. +file +hapus ()<br>+username +usemame +disposisi +upload()<br>+password +password +keluar masuk +cari()<br>+ma.suk() +e-mail +belum_selesai<br>+admin/user +jenis<br>+ubah()+tambah () +tanggaltenang Jenis<br>+hapus () +halaman +id jenis<br>+cari() +tambah () +jenis<br>+ubah() +tambah()<br>+hapus () +hapus ()<br>+upload () +upload()<br>+cari() +cari()<br><!-- End of picture text -->

_Gambar 4 Class Diagram Layanan Digitalisasi Arsip_ 

## _3. Activite Diagram_ 

Tahapan ini untuk pemodelan berbagai proses setiap aktivitas admin/user dalam sistem yang dibangun dengan menggambarkan secara singkat alur berjalanya layanan digitalisasi arsip surat masuk dan surat keluar berbasis web pada bagian organisai, kepegawaian dan hokum IAIN Ambon. 

Ada beberapa tugas yang dilakukan oleh admin dengan sistem yang dibangun. Pertama, mereka masuk ke sistem dengan memasukkan username dan password yang benar; jika tidak, maka akan kembali ke halaman login dan jika iya, maka akan masuk ke halaman utama. Ada empat menu pada halaman utama: disposisi, dokumen, jenis, dan pengguna. Administrator dapat melihat data dokumen dan menu lainnya. Mereka dapat mengatur dokumen yang masuk dan keluar, serta dokumen lainnya, serta data disposisi, jenis, dan data pengguna. Setelah selesai, mereka dapat keluar dari log out. 



<!-- Start of picture text -->
Login<br>Valid<br>Halaman Utama<br>MenampilkanHalamanDokumen MenampilkanHalamanDsosiS MenampilkanHalamanJeris<br>Menambahkan Melihat Melihat<br>Data Dokumen Dads ois Data Jeris<br>Log Out<br><!-- End of picture text -->

_Gambar 5 Activite Diagram Layanan Digitalisasi Arsip_ 

## _4. Storyboard_ 

Berikut adalah rancangan visualisasi dari layanan digitalisasi arsip surat masuk dan surat keluar yang dibangun 



<!-- Start of picture text -->
Username<br>Password<br>Lap=<br><!-- End of picture text -->

_Gambar 6 Desain Tampilan Login_ 

214 

J (Jurnal Teknologi Informasi) Vol.8, No.2, Desember 2024 

P-ISSN 2580-7927| E-ISSN 2615-2738 

Gambar diatas adalah perancangan t a m p i l a n _login_ dari layanan digitalisasi arsip surat masuk dan surat keluar _._ penjelasan gambar adalah pengguna mengisi Form login berupa _username_ dan _password._ Kemudian Tombol _login_ untuk proses masuk kedashboard aplikasi. 



<!-- Start of picture text -->
L0000 Nama Pengguna<br>Dashboard Dashboard<br>Manajemen Surat<br>Master Data >> Surat Masuk Surat Keluar Pengguna Disposisi<br>Arsip Surat<br>Disposisi<br>Kategori surat<br>Surat Masuk<br>Surat Keluar<br>Pengguna<br>Keluar<br><!-- End of picture text -->

_Gambar 7 Desain Tampilan Dashboard_ 

Gambar diatas adalah perancangan Halaman Utama aplikasi. Penjelasan gambar adalah Dashboard, Menu pada layanan, Tampilan dokumen yang tersimpan, Tombol logout. 



<!-- Start of picture text -->
L0000 Nama Pengguna<br>Dashboard Data Surat Masuk Tambah Data<br>Search<br>Master Data >>Manajemen Surat Masuk No.MasuSurat Lampira Action<br>DisposisiArsip Surat Edit<br>Kategori surat Hapus<br>Surat Masuk<br>Surat Keluar<br>Pengguna<br>Keluar<br><!-- End of picture text -->

_Gambar 8 Desain Halaman Surat Masuk_ 

Gambar 8 adalah desain halaman surat masuk, terdapat menu tambah data dengan form isian Tanggal Surat Masuk, Nomor Agenda, Nomor Surat Masuk Tanggal Surat, Kategori Surat, Pengirim, dan Lampiran dokumen. 



<!-- Start of picture text -->
LO000 Nama Pengguna<br>Dashboard Data Surat Keluar Tabah Data<br>Search<br>Manajemen Surat No i SurstKategor Pengrim Lampi Status Surat Action<br>Master Data >><br>Arsip Surat<br>Kategori suratDisposisi EEt<br>Surat Masuk Hapus<br>Surat Keluar<br>Pengguna<br>Keluar<br><!-- End of picture text -->

_Gambar 9 Desain Halaman Surat Keluar_ 

Gambar 9 adalah desain halaman surat keluar, terdapat menu tambah data dengan form isian Tanggal Surat keluar, Nomor Agenda, Nomor Surat keluar Tanggal Surat, Kategori Surat, Tujuan, dan Lampiran dokumen. 

- C. Implementasi 

_1. Implementasi Database_ Peneliti menulis kode program aplikasi 

menggunakan _visual studio code_ Diantaranya pembuatan database aplikasi, rancangan database dibuat berdasarkan sumber informasi yang diperoleh dari analisis data sebelumnya. 



<!-- Start of picture text -->
file_surat'<br>1_fileInt(11)<br>ENGINE=InnOOS DEFAULT CHARSET=utfBHb4;<br><!-- End of picture text -->

_Gambar 10 Tampilan source code pada visual studio code_ 

Implementasi rancangan database menggunakan modul Apache dan MySQL sesuai storyboard layanan Sistem Informasi Surat Masuk dan Surat Keluar yang dibangun adalah sebagai berikut: 



<!-- Start of picture text -->
Desainer Tengah kolon<br>Tiadalian<br>fite_sunt 1 mo0B attinb4_gerenal_0 16.0 0<br>fit_suntk 4 io08 attnbi gerenl o 16.40<br>D_j 1 mo0B attinb4_gerenl_o16.0 im<br>D_arsio_sast i 1 imo08 attnbi gereni d 16.4<br>1 mo08 attnA geere, o15.0 ig<br>th_kategori 11 ImoOl affnbl geerai_ o<br>1 imo08 attnbl_geerai_o 16.0 i<br>tb_tk I Imo0l attnbl genl_0 16.a sz<br>b_n 1 mo08 attnb4_geneni_d 16.0 x8<br>F20H Jumin 21 InoDB ufTn04_penenl_ci D4.a 1 08<br>t�Pie Senus Dengen piten<br><!-- End of picture text -->



<!-- Start of picture text -->
Gambar 11 Database Sistem Informasi Surat MAsuk dan Surat<br>Keluar<br><!-- End of picture text -->



<!-- Start of picture text -->
Struktur tabel Tampilan hubungan<br>Nama Jenis Penyortiran Atribut Tak Ternilai BawaanKomentar Ekstra Tindakan<br>Id_m int(11) Tidak Tidak ada AUTO_INCREMENTUbah<br>nomor_agenda Tidak Tidak ada<br>kode_sm Tidak Ticdak ada Hepus Lainnya<br>nomor_sm vg (g)d Tidak Tidak ada<br>tgl_surat date Ya NULL<br>tgl_sm date Tidak Tidak ada<br>kategori int(11) Tidak Tidak ada Hapus<br>pengirim Tidak Tidak ads Ubah<br>perihal_surat varchar(50) uttâmb4_general_ci Tidak Tidak ada<br>lampiran Tidak Tidak ada Hepus<br>disposisi varchar(80) uttimb4_general_ci Tida Tidak ada Hapus<br>status in(11) Tidak Tidak ada<br>status_baca in(11) Tidak Tidak ada Ubah Hipus<br>tindakan led utlimb4_general_i Tidak Tidok ado<br>Gambar 12 Struktur Dokumen Surat Masuk<br><!-- End of picture text -->

Gambar 11 diatas adalah rancangan database sistem dengan 9 tabel : tabel file_surat masuk (Arsip surat masuk), tabel file_surat_keluar (arsip surat 

215 

(Jurnal Teknologi Informasi) Vol.8, No.2, Desember 2024 

P-ISSN 2580-7927| E-ISSN 2615-2738 



keluar), tabel ajukan, table arsip surat, table disposisi, table kategori surat, table pengguna, table surat masuk (form submit), table srat keluar (from submit). 



<!-- Start of picture text -->
 Struktur tabel Tampilan hubungan<br>Nama Jenis Penyortiran Atribut Tak Temnilai Bawaan Komentar Ekstra Tindakan<br>id_sk int(11) Tidak Tidak ade AUTO_INCREMENTUbah ▼ Lainnya<br>noae"roda Tidak Tidak ado Ubah<br>kode varchar(50)uftimb4_general_o Tidak Tidak ada<br>nomor_sk varchar(50)utt8mb4_general_a Tidak Tidak ada v Lainnya<br>tgl_keluar date Tidak Tidak ade UbahHapus ▼ Lainnya<br>tgl_sk dalé Tidak Tidak ada<br>penerima_sk varchar(50)utf8mb4_general_à Tidak Tidak ado UbahHepusLainnya<br>perihal_sk varchar(50)ut8mb4_general_ci Tidak Tidak ada<br>lampiran_sk varchar(50)utt8mb4_goneral_à Tidak Tidak ada UbahHapusLainnya<br>status inl(11) Tidak Tidak ade<br>tindakan texd utf8mb4_goneral_à Tidak Tidak ada Ubah Hapus  Lainnya<br>berkas_kesalahan led Tidak Tidak ade Hapus ▼ Lainnya<br>dari_disposisi varchar(80)utf8mb4_general_à Tidak Tidak ada Ubah Hapus Lannya<br>status_arsip int(11) Tidak Tidak ada Ubah Hapus ▼ Lainnya<br> Pilih Semua Dengan pihan Jelajahi Ubah Hapus Utama Unik Indaks  Teks penuh Add to cent<br><!-- End of picture text -->

_Gambar 13 Struktur Dokumen Surat Keluar_ 

## _2. Implementasi Aplikasi_ 

Berikut ini adalah hasil rancangan antarmuka Sistem Informasi Surat Masuk dan Surat Keluar berdasarkan _storyboard_ yang telah dibuat. 



<!-- Start of picture text -->
Sistem Informasi Surat Masuk<br>dan Surat Keluar<br><!-- End of picture text -->

_Gambar 14 Tampilani Halaman Login_ 

Gambar diatas adalah rancangan antarmuka _login_ layanan digitalisasi arsip. Pengguna melakukan pengisian nama user dan password, kemudian menekan tombol login. 



<!-- Start of picture text -->
ADMIN Surat Masuk & Surat Keluar Bagian OKH a 品<br>Dashboard<br>M SURAT IELLUAR 魯 0<br>Ansip Suret<br><!-- End of picture text -->

_Gambar 15 Tampilan Halaman  Dashboard_ 

rekapitulasi data surat masuk, surat keluar, pengguna, dan disposisi. Menu layanan sistem informasi surat masuk dan surat keluar. Tombol logout pada tampilan pengguna. 



<!-- Start of picture text -->
a<br>Data Surat Masuk<br>+ Terteh Dia<br>K<br><!-- End of picture text -->

_Gambar 16 Tampilan  Halaman Surat Masuk_ 



<!-- Start of picture text -->
a<br>Data Surat Keluar<br>2024-00-06<br>Gambar 17 Tampilan Halaman Surat Keluar<br>Dwta Penggure<br>+ Tariahh Dels<br>Foto<br>Gambar 18 Implementasi Halaman Pengguna<br>Data Surat<br>No Agenda No.Sunt Hruk Pergin Tyl Aesip Lolesi Aesip<br>Tgl Anilp Lokasi Anip<br>Ne det aralbls uble<br><!-- End of picture text -->

_Gambar 19 Halaman Arsip Surat Masuk dan Surat Keluar_ 

Gambar diatas adalah hasil rancangan antarmuka halaman dashboard digitalisasi arsip. Terdapat tampilan 

216 

(Jurnal Teknologi Informasi) Vol.8, No.2, Desember 2024 

P-ISSN 2580-7927| E-ISSN 2615-2738 



## IV. KESIMPULAN 

1. Perancangan digitalasisasi arsip surat masuk dan surat keluar berbasis web di implementasikan oleh peneliti dengan sebuah layanan berbasis web yaitu Sistem Informasi Surat Masuk dan Surat Keluar; 

2. Penegelolaan arsip surat masuk dan surat keluar menggunakan layanan Sistem Informasi Surat Masuk dan Surat Keluar membantu kinerja pegawai bagian OKH IAIN Ambon saat pembuatan dan penyimpanan arsip surat. Sehingga pelayanan pegawai dan dosen bisa semakin mudah dan cepat serta menghasilkan informasi yang akurat dan berkualitas; 

3. Layanan digitalisasi arsip memudahkan pegawai dalam memonitoring surat dan memanajemen persuratan dengan lebih baik; 

## DAFTAR PUSTAKA 

- [1] A. Yudi Permana, P. R. (2019, Desember). perancangan sistem informasi penjualan perumahan mengunakan metode Sdlc pada pt. Mandiri land prosperous berbasis mobile. _SIGMA – Jurnal Teknologi Pelita Bangsa, 10_ (2), 163-167. 

- [2] Abdul Kadir, T. C. (2013). _Pengantar Teknologi Informasi Edisi Revisi._ Yogyakarta: Penerbit CV. Andi Offset (Penerbit Andi). 

- [3] Agung Kuswantoro1, T. N. (2018). Pengembangan Aplikasi Elektronik Arsip (E Arsip) Pembelajaran Jurusan Administrasi Perkantoran. _Lentera Pustaka: Jurnal Kajian Ilmu Perpustakaan, Informasi dan Kearsipan, 4_ (1), 17-28. 

- [4] Ahmad Saeroji1, R. A. (2021, Februari). Analisis Efektivitas Aplikasi E-Arsip Sebagai Media Temu Kembali Informasi. _Efisiensi : Kajian Ilmu Administrasi, 18_ (1), 1-14. 

Daerah (BAPPEDA) Kota Pekanbaru. _Jurnal Ilmu Komputer ( Computer Science Journal), 7_ (2), 58-62. 

   - [10] mth. (n.d.). _Kelola Negara Sebesar Indonesia, Digitalisasi Adalah Keniscayaan_ . From https://www.kominfo.go.id/content/detail/6841/ kelola-negara-sebesar-indonesia-digitalisasiadalah-keniscayaan/0/berita 

   - [11] Rima Safitri. (2018, Oktober). Simple Crud Buku Tamu Perpustakaan Berbasis PHP Dan MYSQL :Langkah-Langkah Pembuatan. _Jurnal Tibanndaru, 2_ (2), 40-53. 

   - [12] Robby Yuli Endra, U. R. (2016, Oktober). E- Arsip Berbasis Image Archives Management Process Model Untuk Meningkatkan Efektifitas Pengelolaan Arsip. _Explore – Jurnal Sistem Informasi dan Telematika, 7_ (1), 22-32. 

   - [13] Sri Winiarti, S. U. (2021, November). E-Arsip untuk Sekolah Muhammadiyah Sebagai Upaya Dokumentasi Digital. _Jurnal Pengabdian Untuk Mu Negeri, 5_ (2), 39-44. 

   - [14] Suryawinata, M. (2019). _Buku Ajar Pengembangan Aplikasi Berbasis Web._ Sidoarjo: UMSIDA Press. 

   - [15] Wahyudi Agustiono, I. R. (2021, Desember). Desain Layanan E-Surat Untuk Desa Waru Barat, Pamekasan, Madura Menggunakan Qr Code. _Jurnal Teknologi Informasi dan Ilmu Komputer (JTIIK), 8_ (6), 1127-1136. 

   - [16] Wido Indra Putra1, M. N. (2020). Pengelolaan Arsip Elektronik Di Unit Kerasipan PT Semen Padang. _Ilmu Informasi Perpustakaan dan Kearsipan, 8_ (2), 39-47. 

   - [17] Yuli Syafitri, R. A. (2022). Peningkatan Pengelolaan Arsip Surat Menyurat Melalui Aplikasi Berbasis Web Dengan Metode First In First Out. _Jurnal informasi dan Komputer, 10_ (1), 01-08. 

- [5] Alamsyah, Z. (2005). _Manajemen Kearsipan._ Jakarta: Gramedia Pustaka Utama. 

- [6] Bachtiar S. Bachri. (2010, April). Meyakinkan Validitas Data Melalui Triangulasi Pada Penelitian Kualitatif. _Teknologi Pendidikan, 10_ (1), 46-62. 

- [7] Bayu Febriadi, A. R. (2020). Effectiveness of E- Archives As A Media Of Information Technology Based Data Management In Universitas Lancang Kuning. _International Journal of Information System & Technology, 4_ (1), 502-508. 

- [8] Cholik, C. A. (2021, Mei). Perkembangan Teknologi Informasi Komunikasi / ICT. _Jurnal Fakultas Teknik UNISA Kuningan, 2_ (2), 49-46. 

- [9] Irawan, Y. (2018, Oktober). Aplikasi Pengelolaan Arsip Surat Masuk Dan Surat Keluar Pada Badan Perencanaan Pembangunan 

217 

