## Technical Feature
### 1. Sistem Auto Collect Resource
Game secara otomatis akan menghasilkan koin setiap satu detik yang jumlahnya adalah total koin dari 0.1x output maksimal dari masing-masing resource.

**1.1 Solution 1**

Menggunakan Time.unscaledDeltaTime untuk mengecek apakah sudah lewat satu detik lalu di-reset kembali sebelum update frame selanjutnya.

**1.2 Solution 2**

Menggunakan nextActionTime untuk mengecek apakah sudah lewat satu detik dari Time.time lalu menambah nextActionTime dengan periode yang diinginkan yaitu satu detik.

**1.3 Selected Implementation**

Memanfaatkan Game Manager untuk melakukan update untuk mengecek apakah sudah lewat satu detik lalu menjalankan fungsi untuk menambah koin sejumlah yang didefinisikan sebelumnya. Solusi yang akan digunakan adalah yang pertama karena jumlah nextActionTime akan terus bertambah hingga tak-terhingga semakin lama permainan dijalankan.

###  2. Fungsi Tap untuk collect resource
Pemain dapat melakukan tap pada layar untuk menghasilkan koin yang jumlahnya sebesar total output maksimum dari masing-masing resource yang dimiliki.

**2.1 Solution 1**
 
Memanfaatkan objek UI sehingga pemain bisa melakukan tap di mana saja dalam layar game. 

**2.2 Solution 2**

Memanfaatkan gameobject tertentu seperti sprite koin untuk di-tap lalu menambah jumlah koin.

**2.3 Selected Implementation**

Menggunakan image UI dengan method OnPointerDown sebagai event untuk menambah jumlah koin pemain. Solusi 1 dipilih karena pemain akan lebih leluasa dalam mengumpulkan koin bahkan tanpa melihat layar sekalipun.

### 3. Fitur Unlock dan Upgrade Resource

Pemain dapat membuka resource yang masih terkunci atau melakukan upgrade pada resource yang sudah terbuka. Koin pemain akan berkurang sesuai dengan cost yang dimiliki oleh resource yang dipilih.

**3.1 Solution 1**

Menampilkan seluruh resource yang bisa di-unlock sehingga Game Manager hanya akan menampung resource apa saja yang ada dan menampilkan seluruhnya di awal permainan.

**3.2 Solution 2**

Memanfaatkan Game Manager untuk mengelola resource mana yang terlebih dahulu akan ditampilkan sehingga pemain tidak bisa membuka atau melakukan upgrade pada resource lebih tinggi sebelum yang lebih rendah dibuka.

**3.3 Selected Implementation**

Memanfaatkan Game Manager untuk mengatur resource apa saja yang ditampilkan dan mana yang bisa di-upgrade. Kelas resource digunakan untuk menambah event onClick yang isinya adalah mengecek berapa total koin yang dimiliki dibandingkan dengan cost resource yang dipilih dan  apakah resource sudah di-unlock atau belum. Jika sudah, resource akan di-upgrade. Solusi dua dipilih supaya pemain merasakan progress yang menjadi poin penting dalam sebuah idle game.

### 4. Achievement
Pemain mendapatkan pop-up achievement ketika menyelesaikan sebuah milestone dalam permainan dalam hal ini adalah saat pemain membuka resource baru. 

**4.1 Solution 1**
 
Membuat UI object baru untuk setiap achievement yang muncul.

**4.2 Solution 2**
Hanya membuat satu UI object yang muncul dan disembunyikan lalu mengganti value dari text-nya untuk setiap achievement yang berbeda.

**4.3 Selected Implementation**

Membuat AchievementController sebagai sebuah singleton supaya bisa diakses dalam fungsi UnlockResource. Pop-up hanya berupa text panel yang akan muncul dan keluar layar setelah beberapa detik. Yang benar-benar diganti hanyalah value dari text-nya supaya menghemat komputasi daripada harus melakukan destroy dan membuat ulang objek.

### 5. Save and Load 
Progress pemain dapat tersimpan setiap membuka atau melakukan upgrade pada sebuah resource. Pemain juga bisa melakukan load dari progress yang sudah tersimpan sebelumnya.

**5.1 Solution 1**

Menggunakan local save untuk menyimpan data progress dalam storage lokal pemain.

**5.2 Solution 2**

Memanfaatkan cloud storage untuk menyimpan data progress melalui internet.

**5.3 Selected Implementation**

Memanfaatkan Firebase Unity untuk menyimpan dan memuat data dari cloud storage sehingga pemain tidak bisa merubah data secara mudah jika disimpan secara lokal. Namun, pilihan ini membuat permainan membutuhkan koneksi internet untuk meng-upload data ke cloud.

