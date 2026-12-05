RANCANG BANGUN SISTEM INFORMASI PENERIMAAN MURID BARU (SPMB) DAN PENGELOLAAN DATA PESERTA DIDIK BARU BERBASIS WEBSITE MENGGUNAKAN METODE WATERFALL PADA 
MIS MIFTAHUL HUDA




SKRIPSI
















OLEH
FAIZ ILYAS ZULKARNAEN
NPM 23430082





PROGRAM STUDI ILMU KOMPUTER FAKULTAS ILMU KOMPUTER UNIVERSITAS MUHAMMADIYAH METRO 2026























	









 
DAFTAR ISI
 
BAB I 
PENDAHULUAN
A.	Latar Belakang Masalah
Rancang bangun terdiri dari dua pekerjaan yang berurutan, yaitu merancang dan membangun. Merancang berarti menyusun gambaran sistem sebelum ada kode program, sedangkan membangun berarti menerjemahkan gambaran itu menjadi sistem yang berjalan. Dalam penelitian ini, rancang bangun berlaku pada sistem informasi penerimaan murid baru (SPMB) dan pengelolaan data peserta didik, yaitu sistem yang mengatur alur pendaftaran calon murid, pengisian formulir, unggah berkas, verifikasi kelengkapan, pembentukan data peserta didik baru dan usulan pembagian kelas. Peneliti merancang struktur basis data, alur sistem, dan tampilan halaman, lalu membangun rancangan itu menjadi website dengan Next.js, Supabase, dan Vercel.
Wahyu pertama yang diterima Nabi Muhammad SAW dibuka dengan perintah membaca:  
ٱقْرَأْ بِٱسْمِ رَبِّكَ ٱلَّذِى خَلَقَ ﴿١﴾ خَلَقَ ٱلْإِنسَٰنَ مِنْ عَلَقٍ ﴿٢﴾ ٱقْرَأْ وَرَبُّكَ ٱلْأَكْرَمُ ﴿٣﴾ ٱلَّذِى عَلَّمَ بِٱلْقَلَمِ ﴿٤﴾
عَلَّمَ ٱلْإِنسَٰنَ مَا لَمْ يَعْلَمْ ﴿٥﴾
(Q.S. Al-‘Alaq: 1-5)
Artinya: “Bacalah dengan (menyebut) nama Tuhanmu yang menciptakan! ﴿١﴾ Dia menciptakan manusia dari segumpal darah. ﴿٢﴾Bacalah! Tuhanmulah Yang Mahamulia, ﴿٣﴾yang mengajar (manusia) dengan pena. ﴿٤﴾Dia mengajarkan manusia apa yang tidak diketahuinya. ﴿٥﴾”

Madrasah ibtidaiyah menjalankan perintah belajar itu bagi anak usia sekolah dasar, dan anak masuk madrasah melalui penerimaan murid baru. Enam tahun belajar anak di madrasah dimulai dari pendaftaran itu. Sekolah mencatat setiap calon murid yang mendaftar, dan catatan tersebut menjadi data peserta didik yang sekolah kelola selama anak belajar di sana. Penelitian ini membahas cara sekolah mencatat pendaftar dan mengelola data mereka setelah diterima. 
MIS Miftahul Huda, madrasah ibtidaiyah swasta, berada di Desa Tunggul Pawenang, Kecamatan Adiluwih, Kabupaten Pringsewu, Lampung. Menurut Bapak Akhmad Syahidi selaku panitia pendaftaran (20 November 2026), sekolah menerima 60 pendaftar pada penerimaan 2026-2027. Pendaftar masuk lewat dua jalur, 15 pendaftar mengisi formulir pada halaman pendaftaran di blog sekolah, sedangkan 45 pendaftar datang langsung ke sekolah. Pengamatan peneliti menunjukkan bahwa halaman pendaftaran di blog memuat daftar persyaratan dan formulir data calon murid serta orang tua atau wali. Menurut A. Syahidi (20 November 2026), data dari formulir itu masuk ke server madrasah, dan panitia dapat mengunduh atau menyalinnya ke Excel. Setelah pendaftar mengirim formulir, blog menampilkan ucapan selamat dan bukti pendaftaran yang dapat dicetak. Halaman itu tidak menyediakan fitur unggah berkas, sehingga 15 pendaftar jalur blog tetap menyerahkan berkasnya langsung ke sekolah. 
Jalur langsung menjadi pilihan 45 dari 60 pendaftar. Mereka datang ke sekolah untuk meminta formulir dan mengumpulkan berkas, sehingga sebagian besar pendaftar masih mendaftar dengan cara manual. Menurut A. Syahidi (20 November 2026), orang tua memilih cara ini karena pengumpulan berkas dan pengisian data calon murid serta orang tua selesai dalam sekali datang. Semua pendaftar, baik dari blog maupun yang datang langsung, menyerahkan berkas fisik ke sekolah fotokopi ijazah, kartu keluarga, akta kelahiran, KTP orang tua atau wali, dan kartu lain seperti PKH, KIS, dan KKS. Panitia memindai berkas itu lalu mengarsipkannya. A. Syahidi menyebut pengumpulan berkas sebagai hambatan utama bagi panitia. Orang tua atau wali kadang lupa membawa berkas atau beralasan berkasnya tertinggal Bila data atau berkas calon murid kurang, panitia harus menghubungi orang tua melalui WhatsApp langsung atau melalui wali kelas A. Syahidi (2 Desember 2026). Orang tua dapat menitipkan berkas yang kurang kepada anak, sehingga tidak perlu bolak-balik ke madrasah. sehingga penginputan data pendaftar terhambat, dan sebagian fotokopi yang masuk tidak jelas atau buram. 
Setelah berkas terarsip, panitia memasukkan data pendaftar ke Excel. Akibatnya, data pendaftar tersebar di tiga tempat blog, berkas fisik, dan Excel. Panitia mengunduh atau menyalin data dari blog ke Excel, lalu menginput data dari berkas fisik ke file yang sama. Sekolah membagi murid ke dalam kelas setelah data pendaftar masuk dan semua berkas lengkap. Panitia membagi kelas di Excel dengan cara manual dan menyebar murid dari tiap TK/RA ke dua atau tiga kelas sesuai jumlah murid seluruhnya, sehingga murid satu TK/RA tidak menumpuk di satu kelas. Pembagian itu juga menjaga jumlah murid dan komposisi laki-laki dan perempuan tetap merata antarkelas, dengan batas 30 murid per kelas, dan memakan satu hari jam kerja A. Syahidi (2 Desember 2026). Pada penerimaan 2026-2027, sekolah membagi 60 murid ke dalam 2 kelas.
Pengamatan dan wawancara menunjukkan empat kelemahan pada pendaftaran yang berjalan di MIS Miftahul Huda. Pertama, halaman pendaftaran di blog tidak menyediakan unggah berkas, sehingga pendaftaran daring belum tuntas dan pendaftar tetap harus ke sekolah. Kedua, 45 dari 60 pendaftar mendaftar dengan cara manual dan datang ke sekolah untuk mengambil formulir. Ketiga, kelengkapan berkas bergantung pada orang tua yang membawa fotokopi fisik, dan sebagian fotokopi yang masuk tidak jelas. Keempat, data pendaftar tersebar di tiga tempat dan panitia memindahkannya ke Excel, sedangkan sekolah belum memiliki sistem informasi penerimaan murid baru dan pengelolaan data peserta didik baru yang terintegrasi. Kelemahan itu berdampak pada panitia dan orang tua. Penginputan data peserta terhambat ketika orang tua atau wali tidak membawa berkas, dan panitia memindahkan data dari dua sumber ke satu file Excel. Orang tua harus datang ke sekolah untuk menyerahkan berkas, termasuk orang tua dari 15 pendaftar yang sudah mengisi formulir di blog.
Sistem informasi penerimaan murid baru dan pengelolaan data peserta didik baru berbasis website menyatukan pendaftaran dari kedua jalur dalam satu sistem, sehingga panitia mencatat semua pendaftar di satu tempat. Orang tua mengisi formulir dan mengunggah berkas dari rumah, sedangkan admin mencatat pendaftar yang datang ke sekolah ke sistem yang sama. Admin memeriksa kelengkapan berkas di satu dashboard, dan orang tua mendapat informasi melalui pesan WhatsApp. Sistem menyimpan data pendaftar yang sudah diverifikasi di basis data dan menampilkannya pada halaman data peserta didik baru di dashboard admin. Admin dapat mengekspor data tersebut ke Excel atau CSV. Sistem juga menyusun usulan pembagian kelas dengan menyebar murid dari tiap TK/RA ke beberapa kelas, dengan komposisi laki-laki dan perempuan yang seimbang dan maksimal 30 murid per kelas. Admin dapat memindahkan murid antarkelas bila usulan itu perlu diubah.
Berdasarkan situasi tersebut, peneliti mengangkat penelitian berjudul “Rancang Bangun Sistem Informasi Penerimaan Murid Baru (SPMB) dan Pengelolaan Data Peserta Didik Baru Berbasis Website Menggunakan Metode Waterfall Pada MIS Miftahul Huda”. 
B.	Perumusan Masalah
Bagaimana merancang dan membangun sistem informasi penerimaan murid baru (SPMB) dan pengelolaan data peserta didik baru berbasis website pada MIS Miftahul Huda?
C.	Pembatasan Masalah 
Batasan masalah dalam penelitian ini sebagai berikut:
1.	Sistem melayani calon murid baru MIS Miftahul Huda, baik dari TK/RA maupun yang belum bersekolah, dengan orang tua atau wali sebagai pendaftar dan panitia sebagai admin. Sistem tidak mencakup murid lama dan murid pindahan dari sekolah lain.
2.	Peneliti membangun sistem berbasis website dengan bahasa pemrograman TypeScript, Next.js sebagai framework, Supabase sebagai basis data, layanan autentikasi login, dan penyimpanan berkas, Vercel sebagai hosting, GitHub sebagai repositori kode dan pemicu agar layanan Supabase dan Vercel tetap aktif melalui GitHub Actions, Visual Studio Code sebagai IDE, Playwright sebagai alat pengujian black box, dan WhatsApp API sebagai saluran notifikasi ke orang tua.
3.	Pendaftaran berlangsung daring oleh orang tua dan luring melalui admin, yang memasukkan data pendaftar ke sistem. Sistem mencakup login, pendaftaran daring, pendaftaran luring oleh admin, unggah berkas, verifikasi kelengkapan, notifikasi WhatsApp, status pendaftaran, pembentukan data peserta didik baru, ekspor data per kelas ke Excel atau CSV. Sistem menyusun usulan pembagian kelas berdasarkan asal TK/RA dan jenis kelamin dengan maksimal 30 murid per kelas, dan admin dapat memindahkan murid antarkelas.
4.	Sistem tidak memuat pembayaran karena sekolah tidak memungut biaya pendaftaran dan tidak mengadakan daftar ulang, Sekolah menerima semua pendaftar, dan verifikasi admin hanya memeriksa kelengkapan berkas.
D.	Tujuan Penelitian
Tujuan peneliti dalam penelitian ini adalah merancang dan membangun sistem informasi penerimaan murid baru (SPMB) dan pengelolaan data peserta didik baru berbasis website.
E.	Kegunaan Penelitian 
1.	Bagi MIS Miftahul Huda, penelitian ini diharapkan membantu panitia pendaftaran mengumpulkan data pendaftar dari pendaftaran daring maupun luring dalam satu sistem, menyusun usulan pembagian kelas, dan mengekspor data peserta didik ke Excel atau CSV.
2.	Bagi orang tua calon murid, penelitian ini diharapkan memudahkan orang tua mengunggah berkas pendaftaran melalui website dan memantau status pendaftaran hingga berkas dinyatakan lengkap.
3.	Bagi peneliti, penelitian ini diharapkan membantu peneliti mengerti tahapan metode Waterfall, yaitu analisis, perancangan, implementasi, pengujian, dan pemeliharaan, melalui pembangunan sistem yang menjawab rumusan masalah.
F.	Metodologi Penelitian
1.	Jenis Penelitian 
Penelitian ini menerapkan jenis penelitian kualitatif deskriptif. Anggraenita dkk. (2026: 202)  menyatakan bahwa metode deskriptif digunakan untuk "menggambarkan kondisi nyata di lapangan secara sistematis dan faktual". Berdasarkan pendapat tersebut, penelitian kualitatif deskriptif menguraikan kondisi yang diteliti dalam bentuk penerimaan murid baru di MIS Miftahul Huda melalui pengamatan langsung dan wawancara dengan A. Syahidi, selaku panitia pendaftaran. Hasilnya menjadi dasar peneliti merumuskan kebutuhan sistem SPMB.
2.	Metode Penelitian 
Peneliti mengembangkan sistem dengan Software Development Life Cycle (SDLC) metode Waterfall. Pengembang sistem informasi biasa menggunakan metodologi Software Development Life Cycle (SDLC). Metodologi ini membagi pekerjaan ke dalam beberapa tahap, dimulai dari analisis kebutuhan, perancangan desain, implementasi, dan pengujian, lalu berakhir pada pemeliharaan sistem (Azis & Voutama, 2025:2074).  
Waterfall termasuk pendekatan linier atau sekuensial dalam SDLC. Pengembang masuk ke fase berikutnya hanya setelah fase yang sedang berjalan tuntas, dan aturan itu berlaku dari fase pertama sampai terakhir(Nopem dkk., 2026: 2558) . Peneliti memakai model ini untuk membangun sistem informasi penerimaan murid baru dan pengelolaan data peserta didik baru berbasis website pada MIS Miftahul Huda. Gambar 1 menunjukkan tahapan metode Waterfall yang peneliti terapkan.


	















	
Asyahadi ([2025]: [5])
 	
Tahapan pengembangan sistem dalam penelitian ini: 
a.	Analisis (Analysis) 
Peneliti mengidentifikasi kebutuhan sistem lewat pengamatan dan wawancara dengan A. Syahidi selaku panitia pendaftaran, tentang alur pendaftaran murid baru yang berjalan. Hasilnya berupa kebutuhan sistem: login, pendaftaran daring, pendaftaran luring oleh admin, unggah berkas, verifikasi kelengkapan, notifikasi WhatsApp, status pendaftaran, pembentukan data peserta didik baru, usulan pembagian kelas, pemindahan murid antarkelas, dan ekspor data per kelas ke Excel atau CSV.
b.	Perancangan (Design)
Peneliti menyusun desain sistem berdasarkan hasil analisis, yaitu struktur basis data dengan Entity Relationship Diagram (ERD), alur sistem dengan flowchart dan Unified Modeling Language (UML) berupa diagram aktivitas, use case diagram serta tampilan antarmuka dengan rancangan halaman (mockup). Desain ini memberi gambaran sistem yang akan dibangun sebelum peneliti menulis kode.
c.	Implementasi (Coding) 
Peneliti menerjemahkan hasil perancangan ke dalam kode program. Peneliti membangun antarmuka dan fitur sistem dengan Next.js, menyimpan data dan dokumen di Supabase, dan menayangkan website melalui Vercel. Hasil tahap ini adalah website SPMB yang berjalan dan memenuhi kebutuhan pada tahap analisis.
d.	Pengujian (Testing)
Peneliti menguji seluruh fitur dengan black box testing, yaitu pengujian yang memeriksa fungsi sistem dari masukan dan keluarannya tanpa melihat kode program, dengan Playwright sebagai alat pengujiannya. Peneliti menguji login, pendaftaran daring, pendaftaran luring oleh admin, unggah berkas, verifikasi kelengkapan, notifikasi WhatsApp, status pendaftaran, pembentukan data peserta didik baru, usulan pembagian kelas, pemindahan murid antarkelas, dan ekspor data per kelas ke Excel atau CSV, lalu mencatat hasil tiap fitur sebagai sesuai atau tidak sesuai.
e.	Pemeliharaan (Maintenance) 
Pemeliharaan adalah tahap terakhir metode Waterfall, yang dikerjakan setelah sistem selesai diuji. Peneliti memperbaiki kesalahan yang muncul saat sistem dipakai dan menyesuaikan sistem bila kebutuhan sekolah berubah, misalnya perubahan persyaratan atau alur pendaftaran. Peneliti mencatat setiap perbaikan dan menguji ulang bagian yang diubah sebelum sistem dipakai kembali.
G.	Teknik Pengumpulan Data 
1.	Studi Lapangan 
Studi lapangan (field research) ialah pengumpulan data yang dilakukan di lapangan dengan teknik seperti observasi, wawancara, dan dokumentasi (Ahmad & Laha, 2020:65). Dalam pelaksanaannya, teknik ini dilakukan dengan menggunakan beberapa pendekatan tertentu: 
a.	Observasi
Observasi merupakan salah satu metode pengumpulan data kualitatif, yaitu peneliti mengamati fenomena yang terjadi lalu mencatat apa yang ditemukan (Utami dkk., 2025: 134).  Dalam penelitian ini, peneliti melihat sistem pendaftaran yang sudah berjalan di MIS Miftahul Huda dan mencatat proses penginputan data murid baru. 
b.	Wawancara 
Wawancara adalah setiap situasi percakapan antara dua orang, umumnya seorang pewawancara dan seorang yang diwawancarai, yang bertujuan saling memperoleh informasi (Yusuf, 2014, dalam Sari dkk., 2025: 540). Dalam penelitian ini, peneliti mewawancarai A. Syahidi selaku panitia pendaftaran untuk mendapatkan informasi tentang permasalahan dalam proses pendaftaran murid di MIS Miftahul Huda 
c.	Dokumentasi
Dokumentasi adalah metode pengumpulan data dengan cara mendapatkan data tentang peristiwa yang sudah berlalu (Haki & Afriyadi, 2026: 119). Dalam penelitian ini, peneliti memakai file CSV data peserta didik tahun 2026-2027 yang dikumpulkan di MIS Miftahul Huda untuk menganalisis dan merancang sistem pendaftaran murid.
2.	Studi Pustaka 
Studi pustaka dikerjakan lewat kegiatan mempelajari beragam sumber rujukan, misalnya buku dan jurnal ilmiah (Anisa dkk., 2026:1446) . Dalam penelitian ini, peneliti juga mempelajari dokumentasi resmi Next.js, TypeScript, Supabase, Vercel, GitHub, WhatsApp API, Visual Studio Code, dan Playwright, serta penelitian terdahulu tentang sistem informasi penerimaan murid baru berbasis website dan metode Waterfall.
Data yang diperoleh dari studi pustaka mencakup teori tentang rancang bangun, sistem informasi, penerimaan murid baru, dan pengelolaan data peserta didik. Teori teknologi yang dipelajari meliputi website, TypeScript sebagai bahasa pemrograman, Next.js sebagai kerangka kerja, Supabase sebagai basis data, Vercel sebagai platform penayangan, WhatsApp API sebagai saluran notifikasi, GitHub sebagai repositori kode, dan Visual Studio Code sebagai IDE. Teori lainnya mencakup metode pengembangan Waterfall, flowchart, ERD, UML termasuk diagram aktivitas dan use case diagram, mockup, serta black box testing dengan Playwright.
H.	Sistematika Penulisan 
Peneliti menyusun skripsi ini dalam lima bab agar pembahasan tetap terarah dan tidak keluar dari permasalahan yang dibatasi. Susunannya sebagai berikut.
BAB I PENDAHULUAN
Bab I memuat latar belakang masalah, perumusan masalah, pembatasan masalah, tujuan penelitian, kegunaan penelitian, metodologi penelitian, teknik pengumpulan data, dan sistematika penulisan.
BAB II TINJAUAN PUSTAKA
Bab II memuat kajian teori yang relevan dengan permasalahan penelitian dan penelitian terdahulu yang relevan. Kajian teori mencakup rancang bangun, sistem informasi, penerimaan murid baru (SPMB), pengelolaan data peserta didik, website, TypeScript, Next.js, Supabase, Vercel, WhatsApp API, GitHub beserta GitHub Actions, Visual Studio Code, metode pengembangan Waterfall, flowchart,  ERD, UML termasuk diagram aktivitas dan use case diagram, mockup, serta black box testing dengan Playwright. Peneliti mengambil uraian ini dari jurnal, buku, dan informasi di situs web. 
BAB III GAMBARAN UMUM ORGANISASI
Bab III menguraikan sejarah singkat, lokasi, struktur organisasi, dan manajemen organisasi MIS Miftahul Huda, kemudian analisis sistem yang berjalan, kebutuhan sistem, dan analisis dokumen.
BAB IV HASIL PENELITIAN DAN PEMBAHASAN
Bab IV menjadi bab inti. Peneliti memaparkan hasil tiap tahap Waterfall, yaitu analisis, perancangan, implementasi, pengujian, pemeliharaan. Perancangan sistem yang diusulkan mencakup aliran informasi, flowchart, ERD, mockup, UML, diagram aktivitas, use case diagram, rancangan database, analisis kebutuhan sumber daya, serta rancangan input dan output. Implementasi memuat tampilan website SPMB yang sudah dibangun, dan pengujian memuat hasil black box testing dengan Playwright. Pembahasan program yang diusulkan menutup bab ini.
BAB V KESIMPULAN DAN SARAN
Bab V berisi simpulan dari hasil penelitian yang sudah dirancang dan dibangun, serta saran bagi peneliti dan pembaca agar penelitian berikutnya lebih baik.
DAFTAR PUSTAKA
LAMPIRAN

