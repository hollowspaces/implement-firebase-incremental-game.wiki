# **[Incremental Game]**

# **Content Version History**

| **Time** | **Ver** | **Author** | **Changes** |
| --- | --- | --- | --- |
| 12-09-2021 | 0.1 | Sri Puji Astuti | Pembuatan Incremental Game |
| 30-09-2021 | 0.2 | Sri Puji Astuti | Penambahan fitur: local save dan load |
| 01-10-2021 | 0.3 | Sri Puji Astuti | Pengimplementasian firebase untuk save dan load to cloud & setup analytics|

# **Table of Content**

# **1 Introduction**
Incremental game, juga dikenal sebagai clicker game, game mengklik (di PC) atau tap game (di mobile), adalah video game yang gameplaynya terdiri dari pemain yang melakukan tindakan sederhana seperti mengklik layar berulang kali. Kegiatan mengklik layar tersebut merupakan sistem grinding utama yang akan menghasilkan mata uang dan dapat digunakan pemain untuk meningkatkan tingkat perolehan mata uang. Selain dengan mengklik layer, game ini dilengkapi auto collect system dimana mata uang akan terkumpul secara otomatis 

## ***1.1 Purpose & Objective***
Incremental game ini ditargetkan untuk pemain casual atau pemain yang memiliki kesibukan atau aktivitas yang padat sehingga memiliki waktu yang sedikit untuk bermain, tetapi mereka tetap ingin bermain game. Target utama dalam game ini yaitu untuk mengumpulkan gold sebanyak-banyaknya untuk mengunlock dan mengupgrade resource sehingga gold lebih cepat terkumpul dan pemain bisa mendapatkan achievement.

## ***1.2 Project Scope***
Pada game ini akan diimplementasikan fitur berikut.
1. Auto collect system
2. Incremental tap untuk mendapatkan resource berupa gold
3. Upgrade level 
4. Unlock resource
5. Achievement
6. Local save dan load progress pemain
7. Save dan load ke firebase

# **2 Technical Overview**
## **2.1 Target System Requirements**
**Platform/OS**: Android 4.1 ‘Jelly Bean’ API Level 16
<br>**RAM**: 512MB

## ***2.2 Tools Used***
|**Users**|**Tool**|**Use**|
|-----|----|----|
|Programmer|Java SDK|**jdk_v1.8.0 and jre_v1.8.0**|
|Programmer|Unity|**Ver 2018.3.3f1**|

## ***2.3 Engines & Middleware***
Incremental game dibuat dengan menggunakan Unity2D game engine, dengan mengimplementasikan firebase dan analytics.

## ***2.4 File Format***
|**File Type**|**Extension**|**Description**|
|---|---|---|
|**Sprites**|.png|Image used in game|
|**Code Script**|.cs|Game script|
|**Audio (BGM)**|.mp3|Background music used in game|
|**Audio (SFX)**|.wav|Sound effects used in game|

## ***2.5 Technical Code***
### **2.5.1 Technical Spesification**
|**Type**|**Description**|
|---|---|
|**Platform**|Android Mobile|
|**Programming Language**|C#|

# **3 Technical Feature**
## ***3.1 Fitur Auto Collect System***
Pada game, pengumpulan gold cenderung lama untuk mengupgrade dan mengunlock sebuah resource baru, ini dapat membuat pemain lelah atau bosan karena terlalu perlu waktu lama untuk mentap/mengklik layar.
### **3.1.1 Solution 1**
<p>Membuat fungsi untuk mengaktifkan fitur auto collect pada script GameManager, kemudian memanggil fungsi tersebut pada fungsi Update, sehingga gold akan terkumpul setiap detiknya setiap game dimulai. Namun untuk menyeimbangkan permainan, gold yang terkumpul dikali dengan persentase tertentu.
### **3.1.2 Solution 2**
<p>Dengan menggunakan coroutine dimana parameter yang digunakan adalah fungsi coroutine itu sendiri untuk menambahkan gold setiap detiknya.
### **3.1.3 Selected Implementation**
<p>Solusi yang dipilih adalah solusi 1, karena dengan solusi tersebut lebih memudahkan dalam pengembangan game.

## ***3.2 Fitur Local Save dan Load***
Game tidak memiliki fitur save dan load, ini membuat pemain tidak dapat menyimpan progress permainan mereka dan harus mengulang dari awal dimana posisi gold = 0.
### **3.2.1 Solusi 1**
<p>Dengan membuat sebuah script dengan class yang nantinya digunakan untuk menyimpan progress pemain. Dan script untuk mengatur/memanage data user. Kemudian buat sebuah scene baru di Unity sebagai loading scene, kemudian menghubungkan scene tersebut dengan gameplay scene. Lalu buat juga script LoadingController untuk meload fungsi user data manager. Dan pada setiap variabel _totalGold, diganti menjadi class UserDataManager, sehingga progress gold dapat disimpan.
### **3.2.2 Solusi 2**
<p>Dengan langsung menerapkan cloud save and load pada game.
### **3.2.3 Selected Implementation**
<p>Solusi yang dipilih adalah solusi 1, karena memudahkan untuk pengecekan awal apakah progress permainan user sudah dapat disimpan.

## ***3.3 Fitur Cloud Save dan Load dengan Setup Analytics***
Tidak adanya fitur analytics akan menyulitkan developer untuk memantau aktivitas user dalam bermain seperti memantau event dan properties.
### **3.3.1 Solusi 1**
<p>Dengan mengimplementasikan firebase, maka perlu juga dibuat save dan load ke cloud. Kemudian nantinya dapat diimplementasikan firebase analytics yang dapat memantau aktivitas user ketika memainkan game.
### **3.3.2 Selected Implementation**
<p>Solusi yang dipilih adalah solusi 1, karena firebase sendiri adalah platform yang membantu membangun dan menjalankan aplikasi yang sukses dengan berbagai macam integrasi dan service yang disediakan di dalamnya.

# **4 Technical Design**
## ***4.1 Class Diagram***
<img src="https://github.com/hollowspaces/implement-firebase-incremental-game/blob/master/diagram/class-diagram-incremental-game-fix.png" alt="Class Diagram" width="1080"><br>
## ***4.2 Activity Diagram***
<img src="https://github.com/hollowspaces/implement-firebase-incremental-game/blob/master/diagram/activity-diagram-incremental-game.png" alt="Activity Diagram" width="1080">

# **5 Administrative Data**
## ***5.1 Server***
|**Item**|**Value**|**Note**|
|---|---|---|
|Host IP|||
|Domain Name|||
|Username|||
|Password|||

## ***5.2 Database***
|**Item**|**Value**|**Note**|
|---|---|---|
|Host IP|||
|Domain Name|||
|Server Username|||
|Server Password|||
|DB Username|||
|DB Password|||

## ***5.3 Firebase***
|**Project ID**|**Package**|**App ID**|
|---|---|---|
|incremental-game-puji|com.puji.incrementalgame|1:94128445076:android:9ab75e1df91890adda4681|

# **6 Reusable Codes**
## ***6.1 Modul User Progress Data***
### **6.1.1 Description**
Modul ini digunakan untuk menyimpan progress permainan pengguna dengan menentukan progress apa yang ingin disimpan.
<br>Modul ini terdiri dari class bernama UserProgressData.cs
### **6.1.2 How to Use**
Untuk menggunakan modul ini, perlu ditentukan progress yang ingin disimpan. Kemudian, deklarasi variabel dalam class UserProgressData. Setelah itu, class UserProgressData dapat dipanggil, kemudian buat objek baru dari class tersebut. Objek yang sudah dibuat dapat digunakan sebagai objek yang menampung progress permainan.

## **6.2 Modul User Data Manager**
### ***6.2.1 Description***
Modul ini digunakan untuk mengatur atau memanage data progress user pada script UserProgressData. Modul ini juga yang mengatur bagaimana progress user disimpan ke cloud. 
<br>Modul ini terdiri dari class bernama UserDataManager.cs
### **6.2.2 How to Use**
Untuk menggunakan modul ini, buat sebuah key di dalam class sebagai key data yang disimpan. Kemudian pada modul yang digunakan untuk mengatur gameplay seperti GameManager, ganti variabel progress pemain yang ingin disimpan dengan mengubahnya menjadi nama modul UserDataManager.

## ***6.3 Modul Analytics***
### **6.3.1 Description**
Modul ini digunakan untuk menyimpan history event dan user properties. Event digunakan sebagai data atau history ketika player melakukan suatu hal yang memiliki insight untuk developer. Sedangkan User Properties merupakan properti atau atribut yang melekat pada player selama progress player memainkan game tersebut dan lebih sering ditembakkan, tidak seperti event yang hanya sesekali.
<br>Modul ini terdiri dari class bernama AnalyticsManager.cs
### **6.3.2 How to Use**
Untuk menggunakan modul ini, yaitu dengan menambahkan fungsi event dan properti ke dalam class AnalyticsManager sehingga event dan property tersebut dapat ditembakkan, kemudian tambahkan class AnalyticsManager ke dalam method di class lainnya yang mengandung event dan juga user properties.

# 7 Other Notes
*Notes lain yang perlu dicatat dalam project yang ada.*