Network Quality Monitor (Ping-Based)
Program ini merupakan alat monitoring sederhana berbasis Python untuk mengukur kualitas koneksi jaringan menggunakan perintah ping.
Skrip akan menampilkan informasi latency rata-rata (ms), packet loss (%), serta status kualitas jaringan secara real-time dengan pembaruan setiap 5 detik.

🧠 Fitur Utama
🔍 Monitoring otomatis koneksi ke host (default: 8.8.8.8 / Google DNS).
📊 Perhitungan latency rata-rata (ms) dari hasil ping.
📉 Deteksi packet loss untuk menilai kestabilan jaringan.
🧠 Klasifikasi kualitas jaringan berdasarkan latency dan loss:
🟢 Koneksi baik
🟡 Cukup stabil
🟠 Lambat
⚠️ Sangat buruk
❌ Tidak ada koneksi
⚙️ Cara Kerja

Program menjalankan perintah ping ke host target sebanyak 4 kali (count=4).
Dari hasil ping, program mengambil nilai time=XX ms untuk menghitung rata-rata waktu respon.
Jika ada paket hilang, dihitung persentase packet loss.
Berdasarkan hasil tersebut, ditentukan status kualitas koneksi.
Proses akan berulang setiap 5 detik untuk memantau jaringan secara berkelanjutan.

🧩 Persyaratan
Pastikan sistem kamu memenuhi persyaratan berikut:
Sistem operasi Linux / macOS / WSL (karena menggunakan perintah ping -c)
Python 3.8.2 sudah terpasang
Akses ke terminal untuk menjalankan perintah ping

💻 Cara Menjalankan
Jalankan program
python3 network_monitor.py

Hasil output contoh

📶 Monitoring kualitas koneksi ke 8.8.8.8

Latency: 32.5 ms | Packet Loss: 0.0% | Status: 🟢 Koneksi baik
Latency: 55.3 ms | Packet Loss: 0.0% | Status: 🟢 Koneksi baik
Latency: 160.2 ms | Packet Loss: 0.0% | Status: 🟠 Jaringan lambat
