
<div align="center">

# VIRTUAL ASSISTIVE WHEELCHAIR

### ROS 2-Based Virtual Wheelchair Control and Hospital Simulation

**Proyek Ujian Akhir Semester (UAS)**
**Mata Kuliah Robotika Medis (BM25-41203)**

Program Studi Teknik Biomedis
Institut Teknologi Sumatera (ITERA)

[![ROS 2](https://img.shields.io/badge/ROS_2-Jazzy-22314E?logo=ros)](https://docs.ros.org/en/jazzy/index.html)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420?logo=ubuntu)](https://ubuntu.com/)
[![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)](https://www.python.org/)
[![Pygame](https://img.shields.io/badge/GUI-Pygame-green)](https://www.pygame.org/)

**Keyboard Control | ROS 2 Publisher–Subscriber | Pygame Simulation**

</div>

---

# DAFTAR ISI

1. Profil Kelompok
2. Pendahuluan
3. Deskripsi Proyek
4. Perangkat dan Software
5. Arsitektur Sistem
6. Implementasi ROS 2
7. Desain dan Implementasi GUI
8. Instalasi dan Persiapan Sistem
9. Pembuatan Workspace dan Package
10. Implementasi Source Code
11. Cara Menjalankan Sistem
12. Pengujian Sistem
13. STRUKTUR FOLDER PACKAGE
14. RQT Graph
15. Kendala dan Troubleshooting
16. Keterbatasan dan Pengembangan
17. Video Demonstrasi
18. DOWNLOAD FILE PROJECT ROS 2
19. Kesimpulan
20. Referensi

---

# 1. PROFIL KELOMPOK

Proyek ini disusun secara berkelompok oleh mahasiswa Program Studi Teknik Biomedis, Institut Teknologi Sumatera.

| No. | Nama Anggota | NIM |
|---|---|---|
| 1 | Fitriah Ramadhani Aulia Rasyidin | 123430045 |
| 2 | Tasya Adinda Putri | 123430129 |
| 3 | Mutiarasari Lilinantri Nainggolan | 123430123 |

**Mata Kuliah:** Robotika Medis  
**Kode Mata Kuliah:** BM25-41203  
**Program Studi:** Teknik Biomedis  
**Institusi:** Institut Teknologi Sumatera

**Dosen Pengampu:**
- Amir Faisal, Ph.D.
- Ir. Yusuf Maulana, S.T., M.Sc.
- Muhammad Wildan Gifari, Ph.D.

---

# 2. PENDAHULUAN

## 2.1 Latar Belakang

Perkembangan teknologi dalam bidang teknik biomedis telah mendorong pemanfaatan sistem robotika dan teknologi asistif untuk mendukung aktivitas serta mobilitas manusia. Salah satu perangkat asistif yang banyak digunakan adalah kursi roda, termasuk kursi roda elektrik yang memanfaatkan sistem kendali untuk membantu pengguna melakukan perpindahan tempat.

Dalam pengembangan sistem robotika, komunikasi antara perangkat input, sistem pemrosesan, dan perangkat output menjadi salah satu aspek penting. Robot Operating System 2 (ROS 2) menyediakan framework yang memungkinkan program dibagi menjadi beberapa komponen yang disebut Node. Setiap Node dapat saling berkomunikasi menggunakan mekanisme Publisher dan Subscriber melalui suatu Topic.

Berdasarkan hal tersebut, dikembangkan proyek **Virtual Assistive Wheelchair**, yaitu sistem simulasi kendali kursi roda asistif menggunakan ROS 2. Proyek ini menggunakan keyboard laptop sebagai perangkat input untuk memberikan perintah gerakan, sedangkan layar komputer digunakan sebagai perangkat output untuk menampilkan visualisasi kursi roda virtual.

Sistem dikembangkan menggunakan Python dan Pygame untuk menghasilkan antarmuka grafis berupa lingkungan simulasi rumah sakit yang terdiri atas beberapa ruangan, sekat, pintu, dan koridor. Perintah gerakan dikirimkan melalui komunikasi antar-Node ROS 2 sehingga perubahan input dapat ditampilkan pada simulasi secara langsung.

## 2.2 Rumusan Masalah

1. Bagaimana menerapkan komunikasi Publisher dan Subscriber pada ROS 2 untuk sistem kendali kursi roda virtual?
2. Bagaimana mengolah input keyboard menjadi perintah gerakan menggunakan ROS 2?
3. Bagaimana mengirimkan data pergerakan melalui Topic ROS 2?
4. Bagaimana menampilkan pergerakan kursi roda virtual menggunakan GUI berbasis Python dan Pygame?

## 2.3 Tujuan Proyek

1. Mengimplementasikan sistem berbasis ROS 2 dengan minimal dua Node, yaitu Publisher dan Subscriber.
2. Menggunakan keyboard sebagai perangkat input untuk memberikan perintah gerakan.
3. Mengimplementasikan komunikasi antar-Node melalui Topic ROS 2.
4. Mengembangkan visualisasi kursi roda virtual menggunakan Pygame.
5. Memahami penerapan sistem komunikasi modular dalam bidang robotika medis.

## 2.4 Manfaat Proyek

- Memahami konsep dasar ROS 2, Node, Topic, Publisher, dan Subscriber.
- Mempelajari integrasi ROS 2 dengan Python dan Pygame.
- Memahami proses pengiriman serta penerimaan pesan dalam sistem robotika.
- Mengembangkan simulasi sederhana yang berkaitan dengan teknologi asistif.

---

# 3. DESKRIPSI PROYEK

**Virtual Assistive Wheelchair** merupakan sistem simulasi kendali kursi roda virtual berbasis ROS 2 yang memungkinkan pengguna mengendalikan pergerakan objek kursi roda melalui keyboard laptop.

Sistem terdiri atas dua Node utama, yaitu `keyboard_publisher` sebagai Publisher dan `wheelchair_subscriber` sebagai Subscriber.

Node Publisher bertugas membaca input keyboard dan mengirimkan perintah gerakan melalui Topic `/wheelchair/cmd_vel`. Selanjutnya, Node Subscriber menerima pesan tersebut dan memprosesnya untuk memperbarui posisi serta arah pergerakan kursi roda pada lingkungan simulasi.

Visualisasi dibuat menggunakan Pygame dengan menampilkan lingkungan rumah sakit dalam bentuk denah dua dimensi yang memiliki beberapa ruangan, sekat, pintu penghubung, dan koridor utama.

## Fitur Sistem

1. Kendali kursi roda virtual menggunakan keyboard.
2. Pergerakan maju dan mundur.
3. Pergerakan belok kiri dan kanan.
4. Fitur Emergency Stop.
5. Visualisasi lingkungan rumah sakit.
6. Tampilan sekat, ruangan, pintu, dan koridor.
7. Panel informasi status pergerakan.
8. Informasi kecepatan linear dan angular.
9. Komunikasi antar-Node melalui ROS 2 Topic.

---

# 4. PERANGKAT DAN SOFTWARE

## 4.1 Hardware

   | No. | Komponen | Jumlah | Fungsi |
   |---|---|---|---|
   | 1 | Laptop/PC | 1 | Menjalankan ROS 2, program Python, dan simulasi GUI |
   | 2 | Keyboard laptop | 1 | Memberikan input perintah gerakan kursi roda |
   | 3 | Mouse | 1 | Membantu pengoperasian dan interaksi dengan GUI |
   | 4 | Monitor/Layar | 1 | Menampilkan simulasi pergerakan kursi roda virtual |

Proyek ini tidak menggunakan sensor, Arduino, ESP32, motor DC, buzzer, ataupun joystick tambahan.

## 4.2 Software dan Library
   | No. | Komponen | Fungsi |
   |---|---|---|
   | 1 | Windows | Sistem operasi komputer |
   | 2 | ROS 2 Jazzy | Framework komunikasi antar-node |
   | 3 | Python 3 | Pengelolaan environment dan dependency ROS 2 |
   | 4 | Pixi | Menampilkan simulasi pergerakan kursi roda virtual |
   | 5 | Pygame | Membuat tampilan GUI dan simulasi kursi roda virtual |
   | 6 | Visual Studio Code | Membuat dan mengedit program Python |
   | 7 | Ubuntu 24.04 LTS | Lingkungan pengembangan ROS 2 |
   | 8 | rclpy | Library Python untuk ROS 2 |
   | 9 | geometry_msgs | Menyediakan tipe pesan Twist |
   | 10 | Colcon | Membangun package ROS 2 |
   | 10 | RQT Graph | Memvisualisasikan komunikasi antar-Node |

---

# 5. ARSITEKTUR SISTEM

## 5.1 Diagram Blok

```mermaid
flowchart TD
    A[Keyboard Laptop] --> B[Node Publisher]
    B --> C[Topic: /wheelchair/cmd_vel]
    C --> D[Node Subscriber]
    D --> E[GUI Pygame]
    E --> F[Virtual Wheelchair Simulation]
```

## 5.2 Alur Kerja Sistem

1. Pengguna memberikan perintah menggunakan keyboard laptop.
2. Node `keyboard_publisher` membaca tombol yang ditekan.
3. Publisher membuat pesan menggunakan tipe `geometry_msgs/msg/Twist`.
4. Pesan dikirim melalui Topic `/wheelchair/cmd_vel`.
5. Node `wheelchair_subscriber` menerima pesan melalui callback.
6. Subscriber memproses nilai kecepatan linear dan angular.
7. Posisi serta orientasi kursi roda diperbarui.
8. GUI Pygame menampilkan hasil pergerakan pada layar komputer.

## 5.3 Komunikasi Antar-Node

Sistem menggunakan satu Topic utama:

**Nama Topic:** `/wheelchair/cmd_vel`

**Message Type:** `geometry_msgs/msg/Twist`

| Parameter | Fungsi |
|---|---|
| `linear.x` | Mengatur gerakan maju dan mundur |
| `angular.z` | Mengatur gerakan belok kiri dan kanan |

---

# 6. IMPLEMENTASI ROS 2

## 6.1 Node Publisher

**Nama Node:** `keyboard_publisher`

Node Publisher berfungsi menerima input dari keyboard melalui library Pygame. Input yang diterima kemudian diterjemahkan menjadi pesan ROS 2 bertipe `Twist`.

Pemetaan tombol keyboard:

| Tombol | Perintah | Nilai |
|---|---|---|
| W / Up | Maju | linear.x = 0.6 |
| S / Down | Mundur | linear.x = -0.3 |
| A / Left | Belok kiri | angular.z = 0.8 |
| D / Right | Belok kanan | angular.z = -0.8 |
| Space | Berhenti | Semua nilai nol |

Publisher mengirimkan pesan secara berulang selama program berjalan, sehingga perubahan input dapat dikirimkan melalui Topic ROS 2.

## 6.2 Node Subscriber

**Nama Node:** `wheelchair_subscriber`

Node Subscriber bertugas menerima pesan yang dikirimkan oleh Publisher melalui Topic `/wheelchair/cmd_vel`.

Pesan yang diterima diproses untuk memperbarui:
- Kecepatan linear.
- Kecepatan angular.
- Posisi kursi roda virtual.
- Orientasi atau arah kursi roda.

Subscriber juga menjalankan GUI Pygame untuk menampilkan hasil simulasi.

## 6.3 Struktur Komunikasi

```text
/keyboard_publisher
        |
        v
/wheelchair/cmd_vel
        |
        v
/wheelchair_subscriber
```

---

# 7. DESAIN DAN IMPLEMENTASI GUI

GUI dikembangkan menggunakan library Pygame dengan dua tampilan utama.

## 7.1 Controller Interface

Controller merupakan antarmuka untuk menerima input keyboard.

Tampilan ini menyediakan:
- Tombol kontrol W, A, S, dan D.
- Tombol Emergency Stop.
- Informasi status perintah.
- Indikator input yang sedang digunakan.

## 7.2 Hospital Simulation Interface

Simulator merupakan tampilan lingkungan rumah sakit dua dimensi.

Terdapat enam area utama:

1. Pharmacy.
2. Consultation Room.
3. Nurse Station.
4. Rehab Room.
5. Patient Room A.
6. Patient Room B.

Selain itu, terdapat:
- Sekat atau dinding antar-ruangan.
- Pintu penghubung.
- Koridor utama.
- Objek kursi roda virtual.
- Indikator arah pergerakan.
- Jejak pergerakan.
- Dashboard informasi pergerakan.

## 7.3 Tampilan Hasil Proyek

![Virtual Assistive Wheelchair](./Virtual%20Assistive%20Wheelchair.png)

*Gambar 1. Tampilan Controller dan Hospital Simulation.*
---

# 8. INSTALASI DAN PERSIAPAN SISTEM

## 8.1 Persiapan ROS 2

Pastikan ROS 2 Jazzy telah terpasang pada Ubuntu 24.04.

Aktifkan ROS 2:

```bash
source /opt/ros/jazzy/setup.bash
```

Periksa distribusi ROS 2:

```bash
echo $ROS_DISTRO
```

Output yang diharapkan:

```text
jazzy
```

## 8.2 Instalasi Dependensi

Jalankan:

```bash
sudo apt update
```

Kemudian:

```bash
sudo apt install python3-pygame python3-colcon-common-extensions ros-jazzy-geometry-msgs ros-jazzy-rqt-graph tree -y
```

Keterangan:
- Pygame digunakan untuk membuat GUI.
- Colcon digunakan untuk membangun workspace.
- Geometry Messages menyediakan tipe pesan Twist.
- RQT Graph digunakan untuk menampilkan hubungan antar-Node.
- Tree digunakan untuk menampilkan struktur folder.

---

# 9. PEMBUATAN WORKSPACE DAN PACKAGE

## 9.1 Membuat Workspace

```bash
mkdir -p ~/virtual_wheelchair_ws/src
```

Masuk ke folder src:

```bash
cd ~/virtual_wheelchair_ws/src
```

## 9.2 Membuat Package ROS 2

```bash
ros2 pkg create virtual_wheelchair --build-type ament_python --license Apache-2.0 --dependencies rclpy geometry_msgs
```

Package yang dibuat bernama `virtual_wheelchair`.

## 9.3 Menyiapkan Source Code

Di dalam folder Python package dibuat dua file utama:

```text
keyboard_publisher.py
wheelchair_subscriber.py
```

Kedua file tersebut merupakan implementasi utama sistem ROS 2.

## 9.4 Mengatur setup.py

Kedua Node didaftarkan melalui bagian `entry_points`:

```python
entry_points={
    'console_scripts': [
        'keyboard_publisher = virtual_wheelchair.keyboard_publisher:main',
        'wheelchair_subscriber = virtual_wheelchair.wheelchair_subscriber:main',
    ],
},
```

Pendaftaran tersebut memungkinkan kedua program dijalankan menggunakan perintah `ros2 run`.

## 9.5 Build Package

Masuk ke workspace:

```bash
cd ~/virtual_wheelchair_ws
```

Build package:

```bash
colcon build --symlink-install
```

Aktifkan workspace:

```bash
source ~/virtual_wheelchair_ws/install/setup.bash
```

Periksa executable:

```bash
ros2 pkg executables virtual_wheelchair
```

Output:

```text
virtual_wheelchair keyboard_publisher
virtual_wheelchair wheelchair_subscriber
```

---

# 10. IMPLEMENTASI SOURCE CODE

Bagian ini menjelaskan kode program yang digunakan dalam pembuatan sistem.

**Kode lengkap disimpan dalam folder package ROS 2**, sehingga dapat dibuka secara langsung melalui GitHub.

## 10.1 Source Code Publisher

Lokasi file:

`ros2_ws/src/virtual_wheelchair/virtual_wheelchair/keyboard_publisher.py`

Publisher menggunakan library `rclpy`, `pygame`, dan `geometry_msgs`.

Contoh implementasi pembuatan Publisher:

```python
self.publisher = self.create_publisher(
    Twist,
    '/wheelchair/cmd_vel',
    10
)
```

Kode tersebut membuat Publisher yang mengirimkan pesan bertipe `Twist` melalui Topic `/wheelchair/cmd_vel`.

Contoh pembacaan input keyboard:

```python
keys = pygame.key.get_pressed()

msg = Twist()

if keys[pygame.K_w]:
    msg.linear.x = 0.6

elif keys[pygame.K_s]:
    msg.linear.x = -0.3

if keys[pygame.K_a]:
    msg.angular.z = 0.8

elif keys[pygame.K_d]:
    msg.angular.z = -0.8

if keys[pygame.K_SPACE]:
    msg = Twist()

self.publisher.publish(msg)
```

Kode tersebut membaca tombol keyboard dan mengubahnya menjadi perintah gerakan menggunakan pesan `Twist`.

## 10.2 Source Code Subscriber

Lokasi file:

`ros2_ws/src/virtual_wheelchair/virtual_wheelchair/wheelchair_subscriber.py`

Subscriber dibuat menggunakan `rclpy` dan `geometry_msgs`.

Contoh implementasi Subscriber:

```python
self.subscription = self.create_subscription(
    Twist,
    '/wheelchair/cmd_vel',
    self.command_callback,
    10
)
```

Subscriber menerima pesan melalui fungsi callback.

```python
def command_callback(self, msg):
    with self.lock:
        self._cmd_linear = float(msg.linear.x)
        self._cmd_angular = float(msg.angular.z)
        self.last_message_time = time.monotonic()
```

Pesan yang diterima disimpan untuk kemudian diproses pada sistem simulasi.

## 10.3 Implementasi GUI Pygame

GUI dibuat menggunakan Pygame untuk menggambarkan objek serta lingkungan simulasi.

Inisialisasi tampilan:

```python
pygame.init()

self.screen = pygame.display.set_mode((1180, 800))

pygame.display.set_caption(
    'Virtual Assistive Wheelchair - Hospital Simulator'
)
```

Contoh pembuatan objek kursi roda:

```python
pygame.draw.circle(
    self.screen,
    (35, 45, 55),
    pos,
    19
)

pygame.draw.polygon(
    self.screen,
    (40, 115, 190),
    body
)
```

Kode tersebut digunakan untuk menggambar roda dan badan kursi roda menggunakan bentuk geometris.

## 10.4 Implementasi Pergerakan

Pergerakan kursi roda dihitung berdasarkan nilai kecepatan linear, angular, dan waktu pembaruan.

Contoh perhitungan posisi:

```python
next_theta = self.theta + angular * dt

next_x = self.x + (
    linear * 115.0 * math.cos(next_theta) * dt
)

next_y = self.y - (
    linear * 115.0 * math.sin(next_theta) * dt
)
```

Nilai posisi yang diperoleh digunakan untuk memperbarui lokasi objek kursi roda pada layar.

**Source code lengkap:** dapat ditemukan pada folder:

`ros2_ws/src/virtual_wheelchair/virtual_wheelchair/`

File yang tersedia:
- `keyboard_publisher.py`
- `wheelchair_subscriber.py`

Seluruh kode program, termasuk fungsi penggambaran denah rumah sakit, pembuatan sekat, objek kursi roda, dashboard, callback, dan loop simulasi, disimpan pada kedua file tersebut.

---

# 11. CARA MENJALANKAN SISTEM

Kedua Node dijalankan secara bersamaan menggunakan dua terminal Ubuntu.

## 11.1 Terminal 1 — Publisher

Aktifkan ROS 2:

```bash
source /opt/ros/jazzy/setup.bash
```

Aktifkan workspace:

```bash
source ~/virtual_wheelchair_ws/install/setup.bash
```

Jalankan Publisher:

```bash
ros2 run virtual_wheelchair keyboard_publisher
```

Jendela Controller akan muncul dan siap menerima input keyboard.

## 11.2 Terminal 2 — Subscriber

Buka terminal Ubuntu baru.

Aktifkan ROS 2 dan workspace:

```bash
source /opt/ros/jazzy/setup.bash
source ~/virtual_wheelchair_ws/install/setup.bash
```

Jalankan Subscriber:

```bash
ros2 run virtual_wheelchair wheelchair_subscriber
```

Jendela Hospital Simulator akan muncul dan menampilkan kursi roda virtual.

## 11.3 Pengoperasian

Klik jendela Controller terlebih dahulu.

| Tombol | Fungsi |
|---|---|
| W | Maju |
| S | Mundur |
| A | Belok kiri |
| D | Belok kanan |
| Space | Emergency Stop |

Untuk menghentikan program, tekan Ctrl+C pada terminal masing-masing Node.

---

# 12. PENGUJIAN SISTEM

Pengujian dilakukan untuk memastikan setiap Node berfungsi dan dapat berkomunikasi melalui Topic ROS 2.

## 12.1 Pemeriksaan Node

```bash
ros2 node list
```

Hasil yang diharapkan:

```text
/keyboard_publisher
/wheelchair_subscriber
```

## 12.2 Pemeriksaan Topic

```bash
ros2 topic list
```

Pastikan terdapat:

```text
/wheelchair/cmd_vel
```

## 12.3 Pengujian Pesan

```bash
ros2 topic echo /wheelchair/cmd_vel
```

Ketika tombol W ditekan, nilai `linear.x` akan berubah menjadi positif.

Ketika tombol S ditekan, nilai `linear.x` akan bernilai negatif.

Ketika tombol A atau D ditekan, nilai `angular.z` akan berubah sesuai arah putaran.

## 12.4 Pemeriksaan Publisher dan Subscriber

```bash
ros2 topic info /wheelchair/cmd_vel --verbose
```

Ketika kedua Node aktif, hasil yang diharapkan adalah:

```text
Publisher count: 1
Subscription count: 1
```

## 12.5 Hasil Visualisasi

![Hasil Visualisasi Virtual Assistive Wheelchair](./Visualisasi%20Virtual%20Assistive%20Wheelchair.png)

*Gambar 2. Hasil visualisasi Controller dan Hospital Simulator.*
---

## 13. STRUKTUR FOLDER PACKAGE

Package ROS 2 yang digunakan dalam proyek Virtual Assistive Wheelchair bernama `virtual_wheelchair`. Package ini dikembangkan menggunakan build system `ament_python`.

Struktur package terdiri atas konfigurasi package, resource marker, file pengujian, serta dua program utama, yaitu `keyboard_publisher.py` dan `wheelchair_subscriber.py`.

Kedua file tersebut merupakan implementasi Node Publisher dan Subscriber yang digunakan dalam sistem simulasi kursi roda virtual.

### Screenshot Tree Folder Package

![Tree Folder Package](./tree%20folder%20package_ROS2.png)

*Gambar 3. Struktur folder package virtual_wheelchair pada workspace ROS 2 Jazzy.*
---

# 14. RQT GRAPH

RQT Graph merupakan tools ROS 2 yang digunakan untuk memvisualisasikan hubungan komunikasi antar-Node dan Topic.

Pada proyek Virtual Assistive Wheelchair, terdapat dua Node utama yang saling terhubung melalui Topic `/wheelchair/cmd_vel`.

## 14.1 Menjalankan RQT Graph

Pastikan kedua Node Publisher dan Subscriber sedang berjalan.

Buka terminal ketiga:

```bash
source /opt/ros/jazzy/setup.bash
source ~/virtual_wheelchair_ws/install/setup.bash
```

Jalankan:

```bash
ros2 run rqt_graph rqt_graph
```

Pada jendela RQT Graph:
1. Pilih tampilan Nodes/Topics (active).
2. Tekan Refresh jika diperlukan.
3. Pastikan kedua Node dan Topic terlihat.

## 14.2 Hasil RQT Graph

![Hasil RQT Graph](./RQT_graph_ROS2.png)

*Gambar 4. Hasil RQT Graph yang memperlihatkan hubungan komunikasi antar-Node.*

Struktur komunikasi yang ditampilkan:

```text
/keyboard_publisher
        |
        v
/wheelchair/cmd_vel
        |
        v
/wheelchair_subscriber
```

Keterangan:
- `/keyboard_publisher`: Node Publisher.
- `/wheelchair/cmd_vel`: Topic komunikasi.
- `/wheelchair_subscriber`: Node Subscriber.

## 14.3 Dokumentasi Pengujian RQT Graph

![Hasil RQT Graph](RQT%20graph_ROS2.png)

*Gambar 5. RQT Graph yang dijalankan pada lingkungan Ubuntu 24.04.*

Pada tampilan RQT Graph, namespace `/wheelchair` merupakan pengelompokan Topic dan bukan Node tambahan.

---

# 15. KENDALA DAN TROUBLESHOOTING

Selama proses pengembangan, terdapat beberapa kendala teknis yang ditemui.

| Kendala | Solusi |
|---|---|
| Perintah ROS 2 tidak dikenali pada terminal baru | Menjalankan `source /opt/ros/jazzy/setup.bash` |
| Package tidak ditemukan | Melakukan build dengan `colcon build` dan mengaktifkan workspace |
| Executable tidak terdaftar | Memperbaiki bagian `entry_points` pada setup.py |
| Kode terminal masuk ke file Python | Memisahkan perintah terminal dan kode Python ketika menggunakan Nano |
| GUI tidak langsung muncul | Memeriksa jendela Pygame, fokus aplikasi, dan WSLg |
| Publisher dan Subscriber tidak menampilkan gerakan yang sama | Memeriksa Topic menggunakan `ros2 topic echo` dan `ros2 topic info --verbose` |
| Node muncul lebih dari satu kali | Menghentikan proses sebelumnya sebelum menjalankan ulang Node |
| Peringatan AVX2 dari Pygame | Memastikan program tetap berjalan karena peringatan tersebut bukan error fatal |

## Catatan Debugging

Selama tahap pengujian, pernah ditemukan kondisi ketika Controller sudah membaca input keyboard, tetapi tampilan Simulator belum memperbarui status gerakan.

Pemeriksaan dilakukan menggunakan:
- `ros2 node list`
- `ros2 topic list`
- `ros2 topic echo`
- `ros2 topic info --verbose`
- `ros2 node info`

Pemeriksaan tersebut membantu mengidentifikasi apakah permasalahan berasal dari pengiriman pesan, penerimaan pesan, atau pemrosesan pada GUI.

![Dokumentasi Debugging](debugging-topic-check.png)

*Gambar 6. Dokumentasi proses debugging dan pemeriksaan komunikasi antara Node Publisher dan Subscriber melalui ROS 2 Topic.*

---

# 16. KETERBATASAN DAN PENGEMBANGAN

## 16.1 Keterbatasan Sistem

1. Sistem masih berupa simulasi 2D dan belum terhubung dengan kursi roda fisik.
2. Input utama masih menggunakan keyboard.
3. Gerakan kursi roda menggunakan perhitungan simulasi dan belum dikalibrasi terhadap aktuator nyata.
4. Denah rumah sakit merupakan lingkungan virtual sederhana.
5. Sistem belum menggunakan navigasi otonom maupun sensor pendeteksi rintangan.
6. Sistem belum diuji sebagai perangkat medis untuk penggunaan klinis.

## 16.2 Pengembangan Selanjutnya

Beberapa pengembangan yang dapat dilakukan:
- Penambahan joystick sebagai alternatif input device.
- Penambahan sensor virtual untuk deteksi rintangan.
- Pengembangan lingkungan simulasi tiga dimensi.
- Integrasi dengan perangkat keras setelah perancangan keselamatan dan validasi.
- Penambahan fitur navigasi otomatis.

---

# 17. VIDEO DEMONSTRASI

Video berikut menampilkan penjelasan dan demonstrasi proyek Virtual Assistive Wheelchair.

<div align="center">

[![Video Demonstrasi Virtual Assistive Wheelchair](https://img.youtube.com/vi/83OUulbL4V4/hqdefault.jpg)](https://youtu.be/83OUulbL4V4)

**[TONTON VIDEO DEMONSTRASI DI YOUTUBE](https://youtu.be/83OUulbL4V4)**

</div>

Video ini memperlihatkan penggunaan keyboard sebagai input device, komunikasi antar-Node ROS 2, serta visualisasi kursi roda virtual menggunakan GUI Pygame.

---

## 18. DOWNLOAD FILE PROJECT ROS 2

Source code lengkap proyek Virtual Assistive Wheelchair
juga disediakan dalam bentuk file ZIP agar dapat diunduh
dan digunakan kembali untuk proses pembelajaran maupun
pengembangan lebih lanjut.

File ZIP mencakup package ROS 2 beserta konfigurasi,
source code Node Publisher dan Subscriber, serta file
pendukung lainnya.

**Download Project:**

[Download Virtual Assistive Wheelchair ROS 2 Package (.ZIP)](./virtual_wheelchair_ros2_package.zip)

Setelah diunduh, ekstrak package ke dalam folder `src`
pada workspace ROS 2, kemudian lakukan build menggunakan
perintah `colcon build --symlink-install`.

# 19. KESIMPULAN

Proyek Virtual Assistive Wheelchair merupakan implementasi simulasi sistem kendali kursi roda virtual menggunakan ROS 2. Sistem menggunakan dua Node utama, yaitu `keyboard_publisher` dan `wheelchair_subscriber`, yang berkomunikasi melalui Topic `/wheelchair/cmd_vel` menggunakan tipe pesan `geometry_msgs/msg/Twist`.

Keyboard digunakan sebagai perangkat input untuk memberikan perintah gerakan, sedangkan layar komputer berfungsi sebagai perangkat output yang menampilkan pergerakan kursi roda virtual melalui GUI berbasis Pygame.

Melalui proyek ini, konsep komunikasi Publisher dan Subscriber, pembuatan package ROS 2, penggunaan Topic, serta integrasi sistem ROS 2 dengan visualisasi grafis dapat dipelajari dan diterapkan dalam konteks teknologi asistif bidang teknik biomedis.

---

# 20. REFERENSI

1. ROS 2 Documentation — Jazzy: https://docs.ros.org/en/jazzy/index.html
2. ROS 2 — Creating a Package: https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html
3. ROS 2 — Understanding Topics: https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html
4. Pygame Documentation: https://www.pygame.org/docs/

Repository contoh digunakan sebagai referensi struktur dan penyusunan dokumentasi. Implementasi sistem dalam repository ini disesuaikan dengan proyek Virtual Assistive Wheelchair.

---

<div align="center">

**VIRTUAL ASSISTIVE WHEELCHAIR**

*ROS 2-Based Virtual Wheelchair Control and Simulation*

**Robotika Medis — Teknik Biomedis — ITERA**

</div>
