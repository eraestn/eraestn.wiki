Running Time
-Jumlah pengecekan maksimum akan sama dengan jumlah elemen yang terdapat dalam list hal ini seringkali di sebut sebagai linear time binary seacrh akan menerapkan logarithmic time atau lock time jika dalam simple seacrh jumlah itemnya 100 maka jumlah tebakannya juga 100 sedangkan dalam binary seacrh jika ada 100 item maka jumlah tebakan sebanyak 7. simple seacrh menerapkan linear time sedangkan dalam binary seacrh menerapkan logarithmic time.

Big O Notation
- Big O Notation merupakan notasi khusus  yang bisa digunakan untuk mendeskripsikan seberapa cepat suatu algoritma akan membahas bagaimana implementasi  big o notation.

Algorithm Running Times Grow At Different Rates
-Suatu kasus yaitu dalam kasus ini ada seseorang yang namanya Bob dan Bob ini diminta untuk menuliskan suatu algoritma yang akan digunakan oleh NASA, algoritma ini akan dijalankan sewaktu melakukan pendataan roket di bulan dimana algoritma ini digunakan untuk membantu proses perhitungan terkait lokasi pendaratan dan untuk kasus ini Bob hanya membutuhkan waktu 10 detik saja. 
-Bob dihadapkan pada 2 algoritma yaitu simple seacrh dan binary seacrh. algoritma yang akan dipilih Bob harus cepat dan tepat. Binary seacrh jauh lebih cepat dibandingkan simple seacrh tetapi disisi lain simple seacrh jauh lebih mudah untuk diimplementasikan artinya sewaktu Bob menuliskan algrotima simple seacrh ini maka sangat kecil kemungkinan untuk membuat suatu kesalahan atau menghasilkan suatu  bugs dalam kode programnya dan tentunya Bob tidak menginginkan adanya bugs pada kode program yang ditulis untuk mendatangkan roket di bulan 
-Secara realistis jumlah elemen yang perlu dicari sejumlah 1miliar elemen artinya kalau Bob menjalankan 1 miliar elemen dengan binary seacrh maka Bob membutuhkan waktu 30ms karena log basis 2 dari 1 miliar itu berkisar 30 dan dari kasus sebelumnya bisa diliat bahwa binary seacrh 15 kali lebih cepat jika dibandingkan simple seacrh. jika binary seacrh membutuhkan waktu 30ms maka simple seacrh akan membutuhkan waktu 450ms artinya nilai ini masih di bawah threshold yaitu 10 second. Ternyata Bob salah besar, jika menggunakan simple seacrh untuk melakukan pencarian pada 1 miliar item  maka akan dibutuhkan 1 miliar second atau kata lain 11 hari. permasalahan disini adalah run time binary seacrh dan simple seacrh keduanya tidak berkembang dengan rate yang sama atau kecepatan yang sama . jika 100 elemen simple seacrh membutuhkan 100ms sedangkan binary seacrh membutuhkan 7ms, dalam 10.000 elemen simple seacrh membutuhkan 10 second sedangkan binary seacrh membutuhkan 14 ms, 1.000.000.000 elemen simple seacrh membutuhkan 11 hari sedangkan binary seacrh membutuhkan 32ms, dikondisi ini binary seacrh tidak lagi 15 kali lebih cepat dibandingkan simple seacrh tetapi sudah jauh diatas itu. 
Big O Notation Explained
-Big o notation mengekspresikan bagaimana kecepatan suatu algoritma. Dihadapkan pada suatu list dengan jumlah elemen n simbol. simple seacrh membutuhkan melakukan pengecekan setiap elemennya oleh karenanya ini akan membutuhkan sejumlah n operations, sehingga penulisan notasinya adalah O(n). big O tidak mengekspresikan kecepatan suatu algoritma dalam satuan detik, big o notation memberikan kita untuk membandingkan jumlah operasi dimana big o akan mengekspresikan bagaimana kecepatan suatu algoritma berkembang
-Binary seacrh membutuhkan sejumlah log n operations untuk memeriksa list dengan ukuran n. running time dalam big o notation adalah O(logn). big O Notation disebut istilah seperti itu karena kita menempatkan huruf O besar sebelum menuliskan jumlah operasinya.

Visualizing Different Big O Run Times(Another Simple Case Study) 
-Studi kasus sederhana dengan kertas dan pensil, untuk menggambarkan 16 kotak.

Algorithm 1
-Menggambar 16 box ini satu per satu, menggambarkan 1 box disini berarti satu operasi,  jika harus menggambar 16 box maka akan ada 16 operasi. Berapa running time untuk algoritma ini, running timenya adalah linear karena jumlah operasinya akan berbanding lurus dengan jumlah box yang perlu digambarkan.

Algorithm 2
Menggambarkan boxnya dengan cara melihat kertasnya. melipat kertas satu kali akan dipandang sebagai satu operasi, 1 operasi bisa menghasilkan 2 box. Selanjutnya akan coba lipat kertasnya berulang kali dan setelah kita menyentuh liputan ke empat akan buka kertasnya dan kita akan mendapatkan 16 grid yang dibutuhkan setiap kali melempar kertas maka jumlah box yang terbentuk adalah 2 kali lipat dari box sebelumnya. Untuk algoritma pertama adalah O(n) atau linear time sedangkan algoritma kedua dikenalnya adalah O(logn). 

Big O Establishes A Worst Case Run Time
-Kasus disini unik yaitu berbicara implementasi simple seacrh untuk mencari seseorang pada buku telepon kita. simple seacrh membutuhkan O(n) time atau pada kondisi terburuk mengecek satu per satu setiap entri dari phonebook.

Big O Notation (recap)
-Kecepatan algoritma itu tidak diukur dalam satuan detik melainkan diukur berdasarkan pertumbuhan dari jumlah operasinya. Mencari tau seberapa cepat peningkatan dari rantai dari suatu item algoritma seiring dengan meningkatnya jumlah input rantai dari algoritma itu diekspresikan dengan menggunakan big o notation O(logn) lebih cepat dari O(n) dan perbedaan kecepatan ini semakin signifikan seiring dengan meningkatnya jumlah item.
