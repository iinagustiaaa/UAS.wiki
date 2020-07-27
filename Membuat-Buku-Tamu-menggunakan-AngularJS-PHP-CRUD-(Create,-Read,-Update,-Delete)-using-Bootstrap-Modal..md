## AngularJS 
adalah kerangka pengembangan web sisi Berorientasi Objek atau sisi klien yang telah sepenuhnya ditulis dalam JavaScript murni dan dengan menggunakan AngularJS kita dapat dengan mudah mengembangkan aplikasi web satu halaman.

## Ikhtisar Tutorial
* Daftar semua data dalam plugin Jquery Datatables menggunakan AngularJS
* Tambahkan atau Sisipkan Data baru di Mysql menggunakan AngularJS dengan PHP & Bootstrap Modal
* Baca Data dari Mysql Database menggunakan AngularJS dengan PHP
* Edit atau Perbarui data Mysql yang ada menggunakan PHP dengan AngularJS
* Hapus data tabel Mysql menggunakan AngularJS dengan PHP


## Cara menggunakan AngularJS dengan PHP untuk Operasi Crud
di sini saya telah membuat aplikasi halaman tunggal sederhana untuk Sisipkan, Perbarui dan Hapus nama depan dan data tabel mysql nama belakang dengan menggunakan AngularJS dengan modal PHP & Bootstrap. Sekarang mari kita selangkah demi selangkah mengembangkan AngularJS PHP Crud Application.

# Langkah 1 - Buat Database & Koneksi dengan Aplikasi

Di sini Pertama-tama kita telah membuat tabel tbl_sample sederhana dalam database dan kemudian setelah membuat koneksi database dengan Aplikasi PHP AngularJS.

![1](https://user-images.githubusercontent.com/62319228/88526387-16518f80-d026-11ea-8b9e-1466b8bfec60.png)

Untuk Tampilan di PHPMYADMINYA.

![2](https://user-images.githubusercontent.com/62319228/88526391-1782bc80-d026-11ea-937c-67ed0ca9edfb.png)

Setelah membuat tabel dalam database Mysql dengan menulis kode berikut di database_connection.php kita dapat membuat koneksi database mysql dengan aplikasi PHP AngularJS.

![3](https://user-images.githubusercontent.com/62319228/88526400-194c8000-d026-11ea-85df-b3c5f920a04b.png)

# Langkah 2 - Struktur File Aplikasi AngularJS PHP Crud

Di bawah ini saya dapat menemukan ikhtisar cepat File yang telah saya gunakan untuk membuat aplikasi AngularJS PHP Crud. Mengikuti semua file diperlukan untuk membuat aplikasi ini.
* b> angular-php-crud-application
* angular-datatables.min.js (Ini adalah perpustakaan JavaScript AngularJS)
* bootstrap.min.css (Ini adalah perpustakaan Bootstrap Stylesheet)
* bootstrap.min.js (Ini adalah perpustakaan Bootstrap Javascript)
* database_connection.php (file PHP untuk koneksi Database)
* datatables.bootstrap.css (Ini adalah pustaka lembar gaya Datatables Bootstrap)
* fetch_data.php (file PHP ini untuk Select All data from Mysql Database)
* index.html (Ini adalah halaman Root Aplikasi AngularJS Crud kami)
* insert.php (File ini untuk Operasi Sisipkan, Perbarui & Hapus data)
* jquery.dataTables.min.css (Ini adalah perpustakaan stylesheet Jquery Datatables)
* jquery.dataTables.min.js (Ini adalah perpustakaan Javascript JQuery Datatables)
* jquery.min.js (perpustakaan JavaScript Jquery ini)


# Langkah 3 - Atur halaman Indeks

Sekarang saya telah melanjutkan untuk mengembangkan aplikasi PHP Crud AngularJS. Jadi, dalam hal ini pertama-tama saya ingin mengatur halaman indeks untuk aplikasi ini. Di halaman indeks pertama saya, ingin mengimpor file javascript dan css di atas di halaman indeks. Dalam header halaman indeks  harus menulis kode html berikut untuk mengimpor file javascript dan css.

![4](https://user-images.githubusercontent.com/62319228/88526403-19e51680-d026-11ea-8abf-13b3f8edeb0e.png)

Di sini, di dalam tag tubuh kita dapat melihat dua petunjuk ng-app dan ng-controller dari AngularJS. Dengan menggunakan ng-app direktif, kami telah mendefinisikan nama aplikasi dan dengan menggunakan ng-controller directive saya telah menambahkan controller ke aplikasi.

# Langkah 4 - Muat Data Mysql ke Jquery Datatables menggunakan AngularJS dengan PHP

Untuk membuat aplikasi CRUD terlebih dahulu saya ingin Mendaftar semua data database mysql di halaman web. Di sini saya telah menggunakan plugin Jquery Datatables untuk menampilkan data tabel Mysql dalam format grid. Dengan menggunakan ini saya dapat dengan mudah mencari dan mengurutkan data. Saya telah menggunakan AngularJS dengan PHP untuk pemrosesan sisi server dan memuat data ke dalam plugin Jquery Datatables. Untuk ini, pertama saya memiliki satu tabel di index.html

![5](https://user-images.githubusercontent.com/62319228/88526405-1a7dad00-d026-11ea-9a3c-0046d67b0693.png)

Dalam kode tabel HTML di atas kita dapat melihat beberapa modul datatables sudut seperti datatable dan dt-options untuk Jquery Datatables. Setelah ini saya harus menulis kode Javascript Angular untuk modul register dan membuat controller.

![6](https://user-images.githubusercontent.com/62319228/88526410-1b164380-d026-11ea-9683-499cf086f1be.png)

Setelah ini saya telah membuat satu fungsi AngularJS yang mengirimkan permintaan ke halaman fetch_data.php untuk memilih semua data dari tabel tbl_sample mysql dan ditampilkan di bawah plugin tabel tabel Jquery dengan menggunakan arahan ng-repeat ini.

![7](https://user-images.githubusercontent.com/62319228/88526412-1baeda00-d026-11ea-8b3d-09da44a7310f.png)

Fungsi ini menyimpan data dalam objek $ scope.names Data dan dari objek ini saya dapat menampilkan data di bawah tabel dengan menggunakan arahan ng-repeat yang dapat temukan di bawah definisi tabel html. Fungsi ini memiliki permintaan kirim ke file php dan dalam file PHP  harus menulis kode serveride berikut untuk mengambil semua data dari tabel mysql dan mengirim ke fungsi AngularJS fetchData.

![8](https://user-images.githubusercontent.com/62319228/88526413-1baeda00-d026-11ea-9486-2bc6cdb56327.png)

Skrip Server PHP ini akan mengambil semua data dari tabel Mysql dan mengirim kembali ke fungsi AngularJS dalam format string JSON dengan menggunakan fungsi json_encode (). Ini adalah proses untuk menampilkan data di bawah plugin JQuery Datatables dengan menggunakan AngularJS dengan PHP.


# Langkah 5 - Masukkan atau Tambahkan data dalam Mysql menggunakan AngularJS dengan PHP & Bootstrap Modal

Sekarang kita sudah mulai membahas. Bagaimana kita bisa menggunakan Bootstrap Modal dengan AngularJS untuk Sisipkan atau Tambahkan data ke dalam tabel Mysql dengan menggunakan PHP. Jadi pertama-tama pada halaman index.html pertama saya harus menulis kode peringatan Bootstrap berikut untuk menampilkan pesan sukses di halaman web.

![9](https://user-images.githubusercontent.com/62319228/88526416-1c477080-d026-11ea-9139-00122441a6ec.png)

Kode html ini akan membantu saya menampilkan pesan peringatan di halaman web. Dalam hal ini saya menggunakan ng-show direktif, arahan ini akan membantu untuk menampilkan dan menyembunyikan elemen HTML di halaman web. Dan dalam hal ini saya telah menulis successMessage di bawah braket ganda, nilai ini akan ditampilkan dari model.

Setelah ini kita harus menulis kode HTML untuk modal Bootstrap. Karena saya dalam modal, saya akan membuat formulir untuk memasukkan atau memperbarui data yang ada. Jadi kita harus membuat form di modal Bootstrap. Untuk itu kita harus menulis kode berikut.

![10](https://user-images.githubusercontent.com/62319228/88526421-1ce00700-d026-11ea-8a69-3cd56bbc320e.png)

Mari kita memahami kode modal bootstrap ini, di sini saya telah menggunakan modal Bootstrap untuk operasi form. Di bawah form defination, saya telah menggunakan arahan ng-submit dan di dalamnya telah mendefinisikan fungsi submitFrom ( ). Dengan menggunakan arahan ini ketika data formulir telah dikirimkan maka akan disebut fungsi submForm ( ) ini untuk mengirimkan data formulir ke skrip PHP.

Di bawah tag tubuh Bootstrap saya telah menggunakan kode validasi tampilan kode peringatan Bootstrap. Dalam kode ini saya juga menggunakan ng-show directive untuk menyembunyikan dan menampilkan elemen HTML pada modal.

Di sini modal judul data telah diikat dari model Angular. Jadi di sini teks judul modal akan dinamis dan akan berubah pada operasi yang berbeda.

Untuk mengambil data formulir, jadi di sini saya telah menggunakan direktif model ng, dengan menggunakan direktif ini kita dapat mengambil data elemen html di AngularJS.
Terakhir, dalam modal Bootstrap di sini tag tersembunyi dan nilai tombol kirim akan ditentukan dengan menggunakan metode pengikatan data.

![11](https://user-images.githubusercontent.com/62319228/88526425-1e113400-d026-11ea-8438-4d94aa706060.png)

Kode ini akan menyembunyikan keberhasilan peringatan dan pesan kesalahan, kode html dari halaman web ketika telah dimuat ke dalam browser. Setelah ini kita harus membuat fungsi AngularJS untuk membuka dan menutup modal Bootstrap. Untuk ini saya harus menulis kode javascript berikut.

![12](https://user-images.githubusercontent.com/62319228/88526429-1e113400-d026-11ea-8ea4-c0ff4d2f4fbf.png)

Setelah ini kita harus membuat satu tombol Tambah dalam kode HTML kita, jadi kita harus menulis kode berikut.

![13](https://user-images.githubusercontent.com/62319228/88526431-1ea9ca80-d026-11ea-9574-b6f7c421e54c.png)

Pada tag tombol kita telah menggunakan arahan ng-klik dan di sini saya telah mendefinisikan satu fungsi addData (), jadi ketika saya klik pada tombol ini maka ia akan menjalankan fungsi addData ( ). Jadi, kita harus menulis kode berikut untuk fungsi addData ( ).

![14](https://user-images.githubusercontent.com/62319228/88526435-1f426100-d026-11ea-853c-7c677fd43367.png)

Sekarang harus membuat fungsi submitForm ( ) yang akan dipanggil ketika formulir telah dikirimkan. Dalam fungsi ini, saya telah mengirim permintaan untuk menyisipkan halaman.php dengan data formulir telah lulus dengan permintaan. Fungsi ini akan digunakan untuk memasukkan dan memperbarui data yang ada juga. Dalam operasi boh, ia akan menggunakan fungsi ini.

![15](https://user-images.githubusercontent.com/62319228/88526438-1fdaf780-d026-11ea-968c-a62a54d3d606.png)

Fungsi ini memiliki permintaan kirim untuk memasukkan skrip server php. Jadi, di bawah ini kita dapat menemukan skrip PHP untuk memasukkan data ke tabel mysql menggunakan AngularJS dengan PHP. Dalam file ini saya telah menggunakan fungsi file_get_contents ( ) untuk data yang diterima dari fungsi AngularJS yang saya telah ubah dalam format string JSON. Jadi dengan menggunakan json_decode ( ) kita telah mengkonversi ke format array PHP. Dalam kode ini kami juga menulis beberapa kode validasi sisi server. Ketika data telah berhasil dimasukkan maka kode ini telah mengirim respons ke fungsi AngularJS dalam format string JSON dengan menggunakan fungsi json_encode ( ).

![16](https://user-images.githubusercontent.com/62319228/88526440-20738e00-d026-11ea-8910-fa792827eb8a.png)

![17](https://user-images.githubusercontent.com/62319228/88526442-210c2480-d026-11ea-84a7-c59af5cbe4ad.png)

# Langkah 6 - Edit atau Perbarui Data Mysql menggunakan AngularJS dengan PHP & Bootstrap Modal

Setelah menyelesaikan proses langkah demi langkah untuk memasukkan atau menambahkan data. Sekarang kita harus pindah untuk membahas cara Mengedit atau Memperbarui data tabel Mysql yang ada dengan menggunakan AngularJS dengan PHP dan modal Bootstrap. Saya telah menulis kode modal Bootstrap, jadi sekarang saya tidak ingin membuat modal baru, tetapi akan menggunakan modal Bootstrap yang ada untuk mengedit data. Pertama, saya telah menulis fungsi fetchSingleData ( ). Fungsi ini akan mengambil data tertentu berdasarkan nilai argumen id. Di bawah ini saya dapat menemukan kode fungsi AngularJS ini.

![18](https://user-images.githubusercontent.com/62319228/88526443-223d5180-d026-11ea-96ac-3a33608d5325.png)

Fungsi ini telah mengirim permintaan untuk memasukkan file.php untuk mengambil data dari data baris tertentu berdasarkan nilai argumen id. Setelah berhasil menerima data, fungsi ini memiliki nilai yang ditetapkan untuk bidang formulir masing-masing. Fungsi ini juga menetapkan nilai id tag tersembunyi, judul modal, dan juga teks tombol kirim. Di bawah fungsi ini terakhir kita telah memanggil fungsi openModal ( ) yang akan memunculkan modal Bootstrap dengan menggunakan AngularJS.

![19](https://user-images.githubusercontent.com/62319228/88526445-22d5e800-d026-11ea-901a-fe7bd56dbcca.png)

Di sini saya telah menambahkan satu kolom lagi dalam tabel untuk menampilkan tombol Edit di setiap baris. Di setiap tombol edit baris saya telah menambahkan ng-klik = fetchSingleData (name.id), ini akan menghasilkan nilai argumen id dinamis di setiap fungsi baris dan ketika kita klik pada tombol edit maka akan menjalankan fungsi fetchSingleData ( ) dan itu akan mengambil data berdasarkan nilai argumen id dan akan menampilkan data itu dalam modal Bootstrap dengan formulir yang diisi.

![20](https://user-images.githubusercontent.com/62319228/88526449-24071500-d026-11ea-8cab-439ea6dfb834.png)

Ini adalah skrip PHP untuk mengambil baris data tertentu dan di sini saya menyimpan data dalam variabel $ output dalam bentuk array dan mengirim ke fungsi AngularJS dalam format string json.

Dalam fungsi AngularJS memunculkan modal dan formulir Bootstrap yang sama yang kami gunakan untuk menyisipkan data, jadi di sini kami tidak ingin menulis kode tambahan untuk mengirimkan formulir data pembaruan. Kita hanya perlu menulis kode PHP untuk memperbarui data yang dapat ditemukan di bawah.

![21](https://user-images.githubusercontent.com/62319228/88526451-249fab80-d026-11ea-964e-4f7f4f421ed6.png)

# Langkah 7 - Hapus atau Hapus Data Mysql menggunakan AngularJS dengan PHP

Ini adalah operasi CRUD terakhir dengan menggunakan AngularJS dan PHP. Di sini saya akan melihat bagaimana saya dapat menggunakan AngularJS untuk menghapus, atau menghapus data tabel mysql dengan menggunakan PHP. Untuk yang pertama ini saya harus membuat satu fungsi deleteData ( ) AngularJS. Fungsi ini akan kita panggil ketika kita klik tombol delete. Fungsi ini akan mengirimkan skrip permintaan PHP untuk menghapus data berdasarkan nilai argumen id. Di bawah ini kita dapat menemukan kode fungsi AngularJS dan kode html untuk menambahkan satu kolom tabel lagi untuk menampilkan tombol hapus dinamis pada setiap baris dan pada tombol hapus saya telah menulis arahan klik-klik untuk fungsi deleteData ( ).

![23](https://user-images.githubusercontent.com/62319228/88526457-25384200-d026-11ea-9017-33c49d878c4e.png)

![24](https://user-images.githubusercontent.com/62319228/88526458-25d0d880-d026-11ea-9801-363ba0fefeb4.png)

Sekarang kita telah menulis skrip php untuk menghapus data tabel mysql. Fungsi di atas telah mengirim permintaan penghapusan data untuk memasukkan file.php. File ini akan menghapus atau menghapus baris data tertentu berdasarkan nilai argumen id.

![25](https://user-images.githubusercontent.com/62319228/88526461-26696f00-d026-11ea-83dc-cb1d097f4d33.png)

Jadi, di sini kita telah membahas proses langkah demi langkah untuk membuat Aplikasi AngularJS Crud dengan menggunakan PHP dengan modal Bootstrap. Di sini pertama-tama kita memuat semua data tabel mysql dalam plugin Jquery Datatables dengan menggunakan AngularJS dengan PHP. Kemudian setelah ini kita telah membahas bagaimana memasukkan atau menambahkan data ke dalam database Mysql dengan menggunakan AngularJS PHP dan modal Bootstrap. Setelah memasukkan data, kita juga telah melihat cara memperbarui atau mengedit data mysql yang ada dengan menggunakan AngularJS dengan PHP dan modal Bootstrap dan terakhir kita telah melihat bagaimana kita bisa menghapus, atau menghapus data menggunakan PHP dengan angularjs. Aplikasi crud satu halaman lengkap ini dengan menggunakan modal AngularJS, PHP dan Bootstrap karena dalam hal ini kita tidak hanya dapat menyisipkan, memperbarui atau menghapus data ke dalam database mysql tetapi juga kita dapat mencari, mengurutkan dan membuat data paginasi. Jadi, Jika Anda ingin mendapatkan kode sumber Aplikasi AngularJS PHP Crud,

# OUTPUT//TESTING.

![26](https://user-images.githubusercontent.com/62319228/88526464-27020580-d026-11ea-8d9b-04b25aba2573.png)

Edit Data Nama Perseta/Undangan.

![27](https://user-images.githubusercontent.com/62319228/88526466-28333280-d026-11ea-9af7-8fc753edfd1f.png)

Data yang sudah diperbaruhi/Edit.

![28](https://user-images.githubusercontent.com/62319228/88526469-28cbc900-d026-11ea-926a-11357aadf385.png)

Menghapus data Perserta/Undangan.

Data yang akan dihapus yaitu Peter Parker.

![29](https://user-images.githubusercontent.com/62319228/88526471-29645f80-d026-11ea-97e3-f84822165db2.png)

![30](https://user-images.githubusercontent.com/62319228/88526474-29fcf600-d026-11ea-9fa0-606a7051a51f.png)

Makan data yang bernama Peter Parker sudah di delete dari daftar buku.

![31](https://user-images.githubusercontent.com/62319228/88526373-12be0880-d026-11ea-8702-bc24dabec3d8.png)

Menambahakan data baru, atau perseta baru.

Kali ini saya ingin menambahkan data Bagas Priambudi. Pada daftar buku.

![32](https://user-images.githubusercontent.com/62319228/88526378-1487cc00-d026-11ea-80d3-67953230382a.png)

![33](https://user-images.githubusercontent.com/62319228/88526384-15b8f900-d026-11ea-90c4-ea0ad603b74b.png)

Dan data yang bernama Bagas Priambudi sudah masuk kedalam list daftar buku.

# Cara Push ke Github

git init
git status
git commit –m “crud-buku-tamu”
git remote add origin https://github.com/iinagustiaaa/UAS.git
git push –u origin master

![01](https://user-images.githubusercontent.com/62319228/88536307-d397b380-d035-11ea-8f3e-2b95927b39e2.png)

![02](https://user-images.githubusercontent.com/62319228/88536323-d692a400-d035-11ea-9a49-04e819ab5e4b.png)
