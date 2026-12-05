BAB II
KAJIAN LITERATUR
A.	Kajian Teori Yang Relevan 
1.	Rancang Bangun
Prayoga dkk. (2024: 1249) menyatakan bahwa perancangan merupakan tahapan penting dalam pembuatan program untuk memberikan gambaran yang jelas dan lengkap kepada pihak maupun ahli teknis yang terlibat. Dalam pengembangan situs web SPMB di MIS Miftahul Huda, peneliti memerlukan tahap perancangan sebelum masuk ke tahap pembuatan. 
Pada jurnal yang sama, Rahmanto dkk. (2021) sebagaimana dikutip dalam Prayoga dkk. (2024: 1249) menjelaskan bahwa perancangan menjadi rangkaian tahap untuk mengarahkan hasil analisis dan pengamatan sistem menjadi rincian komponen teknis yang akan diimplementasikan ke dalam kode program. Dengan begitu, peneliti merumuskan hasil analisis kebutuhan situs web SPMB di MIS Miftahul Huda menjadi rancangan sistem, fitur pendaftaran, serta pengelolaan data murid baru yang terstruktur. 
2.	Sistem Informasi
Sistem Informasi merupakan suatu kesatuan sistem yang terintegrasi untuk menghimpun, menyimpan, mengolah, serta menyajikan data yang relevan menjadi informasi yang bermanfaat bagi penggunanya (Putri & Pasaribu, 2025: 505). Pada situs web SPMB di MIS Miftahul Huda, mekanisme tersebut diterapkan untuk menghimpun, menyimpan, dan mengelola data pendaftaran murid baru secara terpusat. 
Akbar & Nasution (2023: 2) menjelaskan bahwa sistem informasi berperan dalam mengatur serta mengendalikan berbagai aktivitas di dalam organisasi agar tujuan lembaga tercapai dan kebutuhan informasi para penggunanya dapat terpenuhi. Melalui pengelolaan yang terkendali ini, orang tua calon siswa juga dapat mengakses informasi terkait status pendaftaran putra-putrinya dengan lebih mudah.
3.	Sistem Penerimaan Murid Baru (SPMB)
Pemerintah Indonesia mengubah kebijakan penerimaan peserta didik baru dari PPDB menjadi SPMB berbasis domisili untuk mendorong mutu pendidikan (Shofwani dkk., 2025: 539). Di MIS Miftahul Huda, peralihan dari PPDB ke SPMB berlaku bagi calon murid baru asal TK/RA maupun yang belum bersekolah. Antoni dkk. (2026: 8493) merumuskan sistem penerimaan murid baru (SPMB) sebagai mekanisme pengaturan alur penerimaan siswa baru di satuan pendidikan demi mengelola input peserta didik. 
Mengikuti alur tersebut, sistem SPMB MIS Miftahul Huda menerima pendaftaran luring melalui admin dan pendaftaran daring dari orang tua, mengunggah berkas, memverifikasi kelengkapan, mengirim notifikasi WhatsApp, memantau status pendaftaran, membentuk data peserta didik baru, lalu mengekspor data per kelas ke format Excel atau CSV. Sistem ini menyusun usulan pembagian kelas berdasar asal TK/RA dan jenis kelamin, dengan kapasitas tiap kelas paling banyak 30 murid.
4.	Pengelolaan Data Peserta Didik
Pengelolaan data siswa merupakan aspek penting di lingkungan sekolah karena memuat informasi serta identitas peserta didik yang diperlukan dalam kegiatan administrasi (Sugiarti dkk., 2025: 6429). Sejalan dengan hal tersebut, pengelolaan peserta didik berperan sebagai layanan yang terpusat pada pengaturan, pengawasan, dan pelayanan siswa baik di dalam maupun di luar kelas, termasuk proses pendaftaran (Kodarasi dkk., 2023: 225) 
Di MIS Miftahul Huda, pengelolaan peserta didik berfokus pada data murid yang telah diterima oleh sekolah. Data tersebut digunakan pihak sekolah untuk ditampilkan di dalam website sebagai informasi peserta didik yang diterima, diekspor ke format Excel atau CSV untuk kebutuhan lanjutan, serta dimanfaatkan dalam menyusun usulan pembagian kelas berdasarkan jenis kelamin dengan kapasitas maksimal 30 murid per kelas.
5.	Website
Website sekolah memiliki peran strategis dalam menyampaikan profil lembaga, program pendidikan, hingga menyediakan layanan pendaftaran dan pengumuman akademik (Suri dkk., 2025: 18). MIS Miftahul Huda menerapkan fungsi itu dengan mengalihkan proses pendaftaran ke layanan website penerimaan murid baru dan pengelolaan peserta didik baru. Dalam proses penerimaan peserta didik baru, website berperan sebagai media akses untuk menyajikan informasi pendaftaran, registrasi daring, pengunggahan berkas persyaratan, pemantauan status pendaftaran, serta penyampaian informasi hasil seleksi (Huzaini dkk., 2026: 8658-8659). 
Pada website MIS Miftahul Huda, layanan ini mencakup pengunggahan berkas secara daring, pengiriman notifikasi WhatsApp langsung ke ponsel orang tua, dan penayangan informasi peserta didik yang diterima.
6.	TypeScript
TypeScript merupakan bahasa pemrograman yang dikembangkan oleh Microsoft guna mempermudah proses pengembangan aplikasi berskala lebih besar dan kompleks (Putu Mita Pramesti dkk., 2025: 1130). Keunggulannya dalam menjaga kualitas kode juga didukung oleh temuan sebelumnya yang menunjukkan bahwa proyek dengan TypeScript memiliki struktur kode yang lebih teratur serta lebih mudah dikelola dibandingkan proyek yang hanya mengandalkan JavaScript (Wijaya, 2025: 22). 
Dalam rancang bangun sistem informasi SPMB dan pengelolaan data peserta didik baru berbasis website, pemanfaatan TypeScript sebagai basis kode dipilih karena struktur kode yang rapi mendukung kemudahan pemeliharaan sistem ke depannya. Selain itu, dukungan komunitas serta ekosistem yang luas turut memudahkan pencarian referensi dan dokumentasi selama proses pengembangan berlangsung.










7.	Next.js 
"NextJS ialah suatu kerangka kerja yang diproduksi oleh Vercel dan kerap dimanfaatkan untuk konstruksi aplikasi web" (Putra dkk., 2024: 79). Peneliti memilih kerangka kerja ini saat mengembangkan situs web SPMB dan pengelolaan data peserta didik baru di MIS Miftahul Huda karena sistem mengelola identitas calon peserta didik, orang tua, Kartu Keluarga, serta dokumen persyaratan lain yang perlu dijaga keamanannya. 
Melalui Next.js, proses komunikasi data dapat diarahkan melalui jalur backend internal tanpa mengekspos endpoint secara terbuka kepada pengguna, sekaligus mendukung perenderan halaman dan data di sisi server sebelum dikirim ke klien (Wahyu & Khamal, 2026: 219). Di MIS Miftahul Huda, perenderan sisi server tersebut mempercepat pemunculan tampilan awal dan menjaga kinerja tetap ringan pada perangkat dengan spesifikasi terbatas. 






8.	Supabase 
"Supabase,platformBackend-as-a-Service (BaaS) berbasis open-source yang menyediakan basis data PostgreSQL, autentikasi, dan penyimpanan berkas dalam satu platform terintegrasi (Supabase, 2025)" (Rifandi dkk., 2026: 1796). Platform ini memudahkan pengelolaan backend tanpa perlu mengatur server secara manual, mendukung integrasi REST dan GraphQL API, serta menawarkan API otomatis, sinkronisasi real-time, dan Row-Level Security (RLS) berbasis JWT yang sesuai untuk kebutuhan multi-pengguna (Putra Widnyana dkk., 2026: 2444).  
Pada website penerimaan murid baru dan pengelolaan peserta didik baru di MIS Miftahul Huda, Supabase digunakan karena kemudahan konfigurasi backend tanpa pengaturan server manual membantu mempercepat proses pengembangan sistem. Selain itu, fitur sinkronisasi real-time mendukung penyajian data peserta didik baru secara langsung, sedangkan layanan penyimpanan berkas terpusat memudahkan panitia atau admin dalam memeriksa dokumen pendaftar daring.




 



9.	Vercel 
Vercel merupakan layanan hosting yang mendukung uptime tinggi, sertifikat SSL otomatis, serta distribusi konten global melalui jaringan CDN tanpa biaya hosting berbayar(Rezy dkk., 2026: 16964). Peneliti memakai layanan ini untuk situs web penerimaan murid baru dan pengelolaan peserta didik baru di MIS Miftahul Huda agar biaya operasional madrasah tetap rendah dan proses deployment tidak menuntut konfigurasi server yang rumit. 
Sebagai solusi serverless, platform ini memungkinkan pengembang memusatkan perhatian pada pengembangan kode aplikasi, sementara urusan deployment, skalabilitas, dan keamanan infrastruktur ditangani platform serta selaras dengan praktik DevOps dan CI/CD (Sinlae dkk., 2024: 99). Pengembang pun tetap fokus pada kode aplikasi di MIS Miftahul Huda, didukung fitur keamanan bawaan pada platform deployment yang melengkapi pengamanan sistem.  






10.	WhatsApp API
WhatsApp merupakan aplikasi perpesanan instan lintas platform (multiplatform) yang memungkinkan pengguna mengirim dan menerima pesan layaknya Short Messaging Service (SMS) melalui koneksi internet tanpa pulsa SMS reguler ke sesama pengguna WhatsApp di seluruh dunia (Anjasmara dkk., 2024: 1). Sementara itu, WhatsApp API menjadi saluran penyebarluasan informasi berbasis WhatsApp yang dapat mengirimkan pesan secara otomatis dan cepat ke ratusan nomor pengguna langsung dari database tanpa perlu mengetik ulang melalui smartphone (Anjasmara dkk., 2024: 2).
Pada website Penerimaan Murid Baru (SPMB) dan Pengelolaan Data Peserta Didik Baru di MIS Miftahul Huda, pemanfaatan WhatsApp API berfungsi sebagai media penyampaian informasi kepada orang tua calon murid yang telah mendaftar. Melalui fitur ini, panitia dapat mengirimkan informasi kelengkapan berkas maupun pemberitahuan kelulusan secara serentak kepada seluruh orang tua pendaftar atau kepada kelompok orang tua tertentu sesuai kebutuhan. 
 






11.	Github 
GitHub merupakan platform pengelolaan repositori kode sumber yang luas digunakan dalam pengembangan perangkat lunak modern (Prayatman dkk., 2026: 3523). Peneliti memakai layanan ini untuk menyimpan kode sumber situs web penerimaan murid baru dan pengelolaan peserta didik baru di MIS Miftahul Huda. 
Selain berfungsi sebagai manajemen kode, GitHub juga menyediakan fitur GitHub Actions yang memungkinkan pengembang mengotomatisasi alur kerja perangkat lunak, seperti pengujian, proses build, hingga deployment secara otomatis (Prayatman dkk., 2026 : 3523). Lewat otomatisasi tersebut, proses build dan pengujian aplikasi di MIS Miftahul Huda berjalan lancar, sementara jadwal pemicu otomatis menjaga layanan Supabase dan Vercel tetap aktif tanpa langkah manual.






	

12.	Visual Studio Code 
Visual Studio Code merupakan editor kode gratis dari Microsoft yang bersifat ringan namun andal serta mendukung beragam bahasa pemrograman (Ani Murani dkk., 2025: 2). Berbagai fitur utama tersedia di dalamnya, seperti IntelliSense, integrasi Git, debugging, dan ekstensi yang memperluas kemampuan editor teks (Huraira Kaplale, 2024: 210).
Dalam pengembangan website penerimaan murid baru dan pengelolaan peserta didik baru di MIS Miftahul Huda, VS Code digunakan oleh pengembang karena sifatnya yang ringan dan mendukung banyak bahasa pemrograman, termasuk TypeScript. Fitur-fitur pendukung di dalamnya juga membantu pengembang menjaga kerapihan penulisan kode, mempermudah pemeliharaan kode, serta mendukung kelancaran proses deployment.










13.	Waterfall
"Metode Waterfall adalah salah satu model pengembangan perangkat lunak yang mengalir secara linear dan berurutan, di mana setiap tahap harus diselesaikan sebelum tahap berikutnya dimulai" (Yusmah Sari dkk., 2023: 211). Pendekatan ini sesuai diterapkan pada sistem generik yang kebutuhannya mampu dirumuskan sejak awal dengan spesifikasi umum sampai produk melalui tahap pengujian (Syakurrahman & Noviana, 2022: 603–604). 
Pengembangan website penerimaan murid baru dan pengelolaan peserta didik baru di MIS Miftahul Huda menggunakan metode Waterfall karena alurnya dimulai dari analisis kebutuhan panitia atau admin penerimaan murid baru di MIS Miftahul Huda, dilanjutkan dengan perancangan dasar sistem seperti desain antarmuka dan fitur-fitur utama. Rancangan tersebut kemudian diimplementasikan ke kode program menggunakan TypeScript dan framework Next.js, lalu masuk ke tahap pengujian kelayakan website serta fitur-fiturnya, diikuti pemeliharaan berkala untuk menangani gangguan, ancaman keamanan dari luar, maupun penyesuaian sistem sesuai kebutuhan pihak madrasah.  
Tahapan metode waterfall pada website penerimaan murid baru dan pengelolaan peserta didik baru di MIS Miftahul Huda diuraikan sebagai berikut.
a.	Tahap pertama adalah analisis kebutuhan. Pengembang mengidentifikasi dan mengumpulkan kebutuhan sistem website MIS Miftahul Huda serta panitia pendaftaran. Tahap ini menghasilkan spesifikasi kebutuhan sistem yang jelas dan terstruktur sebagai dasar tahap berikutnya.
b.	Tahap kedua adalah perancangan. Pengembang mengubah spesifikasi kebutuhan menjadi rancangan sistem yang mencakup arsitektur sistem website, desain basis data, antarmuka pengguna, dan alur proses penerimaan murid baru serta pengelolaan peserta didik baru. Tahap ini memberi gambaran menyeluruh mengenai pembangunan dan pengoperasian sistem.
c.	Tahap ketiga adalah implementasi. Pengembang menerjemahkan rancangan sistem website penerimaan murid baru dan pengelolaan peserta didik baru MIS Miftahul Huda ke dalam kode program memakai bahasa pemrograman dan teknologi yang ditentukan.
d.	Tahap keempat adalah pengujian. Pengembang menjalankan pengujian pada website penerimaan murid baru dan pengelolaan peserta didik baru MIS Miftahul Huda untuk memastikan kesesuaian sistem dengan spesifikasi kebutuhan serta menemukan kesalahan.
e.	Tahap kelima adalah pemeliharaan. Pihak madrasah merawat website penerimaan murid baru dan pengelolaan peserta didik baru setelah sistem selesai dibangun dan dipakai di MIS Miftahul Huda. Kegiatan pada tahap ini meliputi perbaikan kesalahan yang ditemukan setelah sistem berjalan, penyesuaian fitur atau kinerja, serta perubahan untuk kebutuhan baru yang bersifat minor.















14.	Flowchart
"Flowchart merupakan bagan yang menunjukkan alir di dalam program atau prosedur sistem secara logika" (Mila dkk., 2023: 1419). Pada proses penerimaan peserta didik baru, flowchart mempermudah pendaftaran dan dapat menggambarkan langkah-langkah seperti pendaftaran online, verifikasi dokumen, wawancara, serta pengumuman hasil (Maulana dkk., 2025: 200)  
Pada sistem pendaftaran online MIS Miftahul Huda, flowchart membantu pengembang memetakan proses pendaftaran daring dan luring, unggah berkas, verifikasi kelengkapan, notifikasi WhatsApp, dan pembentukan data peserta didik baru, sekaligus membantu pengembang dalam tahap perancangan, pengkodean, dan pengujian pada website Penerimaan Murid Baru (SPMB) dan Pengelolaan Data Peserta Didik Baru di MIS Miftahul Huda.

Table 1. Simbol-simbol Flowchart 
Simbol 	Nama 	Fungsi 
  	Flow Direction 	Digunakan untuk menghubungkan antara simbol yang satu dengan simbol yang lain. 
  	Terminator 	Untuk permulaan (start) atau akhir (stop) dari suatu kegiatan atau aktivitas. 
  	Connector 	Digunakan untuk keluar-masuk atau penyambungan proses pada lembar/halaman yang sama. 
  	Connector 	Digunakan untuk keluar-masuk atau penyambungan proses pada lembar/halaman yang berbeda. 
  	Processing 	Untuk menunjukkan pengolahan yang dilakukan oleh komputer. 
  	Manual Operation 	Simbol yang menunjukkan pengolahan yang tidak dilakukan oleh komputer. 
  	Decision 	Simbol pemilihan proses berdasarkan kondisi yang ada. 
  	Input-Output 	Simbol yang menyatakan proses input dan output tanpa tergantung dengan jenis peralatannya. 
  	Manual Input 	Simbol untuk pemasukan data secara manual on-line keyboard. 
  	Preparation 	Simbol untuk mempersiapkan penyimpanan yang akan digunakan sebagai tempat pengolahan di dalam storage. 
  	Predefined Process 	Simbol untuk pelaksanaan suatu bagian prosedure. 
  	Display 	Simbol yang menyatakan peralatan output yang digunakan yaitu layar, plotter, printer dan sebagainya. 
  	Disk and Online Storage 	Simbol yang menyatakan input yang berasal dari disk atau disimpan ke disk. 
  	Magnetic Tape Unit 	Simbol yang menyatakan input berasal dari pita magnetik atau output disimpan ke pita magnetik. 
  	Punch Card 	Simbol yang menyatakan bahwa input berasal dari kartu atau output ditulis ke kartu. 
  	Dokumen 	Simbol yang menyatakan input berasal dari dokumen dalam bentuk kertas atau output dicetak ke kertas. 
	
15.	 Entity Relationship Diagram (ERD) 
	Entity Relationship Diagram (ERD) merupakan diagram struktural yang dimanfaatkan untuk merancang basis data dengan mendeskripsikan data yang disimpan beserta batasannya pada suatu sistem (Josepto Berylian dkk., 2025: 305). Saat merancang basis data sistem informasi Penerimaan Murid Baru (SPMB) dan Pengelolaan Data Peserta Didik Baru di MIS Miftahul Huda, peneliti menggunakan ERD untuk memetakan struktur data yang dikelola, mulai dari data calon murid, orang tua, hingga berkas pendaftaran. 
Selain itu, ERD memodelkan struktur data melalui entitas dan relasi antarentitas, yang dapat disajikan lengkap beserta atributnya maupun tanpa atribut pada sistem berskala luas dan kompleks, rincian atribut dapat dipisahkan dan dicantumkan dalam kamus data (Aulia dkk., 2025: 101). Pemetaan tersebut memperjelas hubungan antarbagian data dan penamaan atribut atau kolom di dalam basis data agar rancangan sistem lebih terstruktur.
16.	Unified Modessling Language (UML)
Unified Modeling Language (UML) banyak dimanfaatkan di industri perangkat lunak untuk mendukung perancangan sistem, terutama pada pengembangan perangkat lunak berorientasi objek (Pratiwi dkk., 2026: 18). Sebagai bahasa pemodelan visual dengan notasi standar, UML membantu pengembang, analis, maupun arsitek sistem memvisualisasikan struktur data, alur kerja, serta interaksi antarkomponen melalui berbagai diagram seperti use case, kelas, aktivitas, dan urutan guna menggambarkan kebutuhan sistem dari beragam sudut pandang (Fadli dkk., 2025: 13–14) 
Dalam perancangan sistem informasi Penerimaan Murid Baru (SPMB) dan Pengelolaan Data Peserta Didik Baru berbasis website di MIS Miftahul Huda, pemodelan UML membantu merumuskan kebutuhan fitur bagi pengguna dan pihak madrasah sekaligus memperjelas alur proses serta interaksi fitur sistem secara terstruktur.
a.	Activity Diagram
Activity Diagram menggambarkan alur aktivitas dalam suatu sistem dari awal hingga akhir melalui urutan proses yang dilakukan oleh masing-masing aktor sesuai perannya (Pratiwi dkk., 2026: 21). Pada sistem informasi Penerimaan Murid Baru (SPMB) dan Pengelolaan Data Peserta Didik Baru berbasis website di MIS Miftahul Huda, activity diagram membantu memetakan urutan proses dari sisi orang tua maupun admin. Dari sisi orang tua, alurnya mencakup proses login, pengisian formulir pendaftaran, pengunggahan berkas, hingga pemantauan informasi peserta yang diterima melalui website. Sementara itu, dari sisi admin, alurnya meliputi verifikasi berkas, pengiriman pesan melalui WhatsApp API, serta pengelolaan daftar murid baru yang diterima untuk pembagian rombongan belajar (rombel) kelas.
Simbol 	Nama 	Deskripsi 
  	Initial 	Menunjukkan di mana  aliran kerja dimulai. 
  	Final 	Menunjukkan di mana aliran kerja berakhir. 
  	Action 	Langkah-langkah  dalam sebuah activity. 
  	Decision 	Menunjukkan di mana  keputusan akan dibuat. 
 	Swimlane 	Mengelompokkan activity berdasarkan actor. 

b.	Use Case Diagram 
Use Case Diagram menggambarkan interaksi antara pengguna dan sistem, bagaimana sistem merespons setiap tindakan, serta hubungan antarelemen pembentuk sistem dengan aktor sebagai pemicu jalannya proses (Pratiwi dkk., 2026: 21). Pada sistem informasi Penerimaan Murid Baru (SPMB) dan Pengelolaan Data Peserta Didik Baru berbasis website di MIS Miftahul Huda, use case diagram berfungsi memetakan interaksi antara aktor pengguna yaitu orang tua calon murid dan admin dengan sistem website, sekaligus memperjelas bagaimana setiap tindakan pengguna memicu alur kerja serta respons di dalam sistem. 
Simbol 	Nama 	Deskripsi 
  	Actor 	Digunakan untuk menjelaskan sesuatu atau seseorang yang sedang berinteraksi dengan sistem. 
  	Use Case 	Menggambarkan suatu perilaku dari sistem tanpa mengungkapkan struktur internal dari sistem tersebut. 
  	Assosiation 	Jalur komunikasi antar actor dengan use case yang saling berpartisipasi. 
  	Extend 	Penambahan perilaku ke dalam use case dasar yang tidak tahu tentang hal tersebut. 
  	Use case generalization 	Hubungan antara use case umum dengan use case yang lebih spesifik, yang mewarisi dan menambah fitur terhadapnya. 
  	Include 	Penambahan perilaku ke dalam use case dasar yang secara eksplisit 	menjelaskan penambahannya. 


17.	Mockup 
“Mockup adalah representasi visual yang lebih menyeluruh dan mendetail dibandingkan wireframe, karena sudah mencakup elemen-elemen desain seperti warna, tipografi, dan ikon” (Rizki dkk., 2026: 8833). Selain itu, mockup membantu pengguna melihat tampilan sistem secara lebih nyata sebelum tahap implementasi dimulai, sehingga penyesuaian desain bisa dilakukan lebih awal dengan biaya yang lebih hemat (Rizki dkk., 2026: 8833)  
Pada sistem informasi Penerimaan Murid Baru (SPMB) dan Pengelolaan Data Peserta Didik Baru berbasis website di MIS Miftahul Huda, mockup berfungsi sebagai rancangan visual yang menunjukkan gambaran tampilan website kepada pengguna—dalam hal ini kepala sekolah maupun admin panitia—sebelum masuk ke tahap pengkodean, sehingga potensi revisi di tengah maupun setelah proses pengkodean dapat ditekan sejak awal.
18.	Black Box Testing
Peneliti menguji situs web penerimaan murid baru dan pengelolaan peserta didik baru di MIS Miftahul Huda. Pengujian dilakukan ke seluruh fitur situs web mulai dari batas atas sampai batas bawah. Terkait pendekatan pengujian, Hardiansyah dkk. (2022: 2211) menjelaskan bahwa metode black box testing memakai batas bawah dan batas atas dari data yang diharapkan, menghitung jumlah data uji dari jumlah kolom entri data yang akan diuji serta aturan entri dan batas atas serta bawah yang dipenuhi, dan membantu melihat apakah fungsionalitas aplikasi masih bisa menerima masukan data yang tidak diinginkan. Sementara itu, Ginting & Lubis (2024: 42) menyatakan bahwa "Pengujian Black Box bertujuan untuk memverifikasi bahwa setiap proses beroperasi sesuai dengan kebutuhan yang diinginkan." Untuk menjalankan pengujian, peneliti memakai Playwright pada situs web penerimaan murid baru dan pengelolaan peserta didik baru di MIS Miftahul Huda. Penggunaan framework tersebut sejalan dengan penjelasan Tymoshchuk (dalam Tambunan & Butsianto, 2025: 813) bahwa “Playwright merupakan salah satu framework pengujian modern yang dapat digunakan untuk menguji aplikasi web dinamis.” Peneliti menerapkan pengujian ini untuk memeriksa sistem yang dibangun bagi kebutuhan madrasah dan mengidentifikasi persyaratan dan kemampuan sistem yaitu menentukan.
Berikut adalah tahapan yang perlu dilakukan pada pengujian blackbox
testing:
f.	Fitur atau kemampuan yang perlu diuji sesuai dengan dokumen spesifikasi perangkat lunak.
g.	Merancang skenario dan kasus pengujian yaitu mengembangkan berbagai situasi uji yang meliputi masukan, langkah-langkah, dan hasil yang diantisipasi dari sistem.
h.	Menyiapkan data pengujian yaitu mengumpulkan data input yang akan diterapkan pada setiap kasus uji, baik yang sah maupun yang tidak sah.
i.	Melaksanakan pengujian yaitu menjalankan masing-masing kasus uji terhadap sistem untuk memeriksa apakah output yang dihasilkan cocok dengan ekspektasi.
j.	Mencatat temuan pengujian yaitu mengarsipkan hasil dari setiap uji, termasuk perbandingan antara output sebenarnya dan yang diinginkan.
k.	Mengevaluasi dan menyampaikan temuan yaitu mengkaji hasil uji untuk
mendeteksi bug atau kelemahan sistem, kemudian menyusun laporan sebagai dasar untuk perbaikan
B.	Penelitian Terdahulu Yang Relevan
Beberapa penelitian sebelumnya yang memiliki keterkaitan dengan topik
penelitian ini antara lain:

 

