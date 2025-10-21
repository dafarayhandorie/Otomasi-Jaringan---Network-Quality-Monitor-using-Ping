# Otomasi-Jaringan---Network-Quality-Monitor-using-Ping
Ping ke target (misalnya Google DNS 8.8.8.8 atau situs web yang lain) secara berkala untuk Mengukur latency rata-rata, Menghitung packet loss percentage, dan Menampilkan status koneksi (baik, lambat, atau tidak stabil).

import os
import time
import statistics
import subprocess

def ping_host(host="8.8.8.8", count=4):
    """Melakukan ping ke host dan mengembalikan waktu respon (ms)."""
    try:
        output = subprocess.check_output(
            ["ping", "-c", str(count), host],
            stderr=subprocess.STDOUT,
            universal_newlines=True
        )

        # Ambil waktu respon (time=XX ms)
        times = []
        for line in output.splitlines():
            if "time=" in line:
                time_ms = float(line.split("time=")[1].split()[0])
                times.append(time_ms)

        if not times:
            return None, 100  # Semua packet hilang

        avg_time = statistics.mean(times)
        loss = 100 - (len(times) / count * 100)
        return avg_time, loss

    except subprocess.CalledProcessError:
        return None, 100  # Tidak ada koneksi


def check_connection_quality(latency, loss):
    """Menentukan kualitas jaringan berdasarkan latency dan packet loss."""
    if latency is None:
        return "❌ Tidak ada koneksi"
    elif loss > 50:
        return "⚠️ Jaringan sangat buruk"
    elif latency > 150:
        return "🟠 Jaringan lambat"
    elif latency <= 80 and loss <= 10:
        return "🟢 Koneksi baik"
    else:
        return "🟡 Koneksi cukup stabil"


def main():
    host = "8.8.8.8"
    print(f"📶 Monitoring kualitas koneksi ke {host}\n")

    while True:
        avg_latency, packet_loss = ping_host(host)
        status = check_connection_quality(avg_latency, packet_loss)

        print(f"Latency: {avg_latency} ms | Packet Loss: {packet_loss}% | Status: {status}")
        time.sleep(5)  # Interval setiap 5 detik


if __name__ == "__main__":
    main()
