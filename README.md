# Event Kampus Locator
Aplikasi Flutter untuk praktikum layanan lokasi, tracking, Google Maps, dan OpenStreetMap.  
Aplikasi ini menampilkan posisi pengguna, memungkinkan tracking lokasi real-time, menampilkan alamat dengan reverse geocoding, serta menyediakan tampilan peta Google Maps dan OSM.

---

## 🚀 Fitur Aplikasi

### ✔ 1. Get Current Location
- Mengambil lokasi pengguna satu kali (one-time).
- Menampilkan:
  - Latitude & Longitude
  - Accuracy
  - Speed (km/h)
  - Heading
  - Timestamp

### ✔ 2. Start / Stop Tracking
- Melacak lokasi pengguna secara real-time.
- Menggunakan `getPositionStream()`.
- Menggunakan `distanceFilter: 10 meter`.
- Akurasi dapat diatur (Low / Medium / High).

### ✔ 3. Reverse Geocoding
- Mengubah koordinat menjadi alamat.
- Menampilkan:
  - Nama jalan
  - Kecamatan
  - Kota

### ✔ 4. Event Kampus Terdekat
- Menampilkan 3 event kampus:
  - Seminar AI
  - Job Fair
  - Expo UKM
- Menghitung jarak event ke posisi pengguna (meter).

### ✔ 5. Google Maps
- Menampilkan peta Google Maps.
- Menampilkan marker posisi pengguna.
- Kamera otomatis bergerak ke lokasi Anda.

### ✔ 6. OpenStreetMap (OSM)
- Menampilkan peta OSM melalui `flutter_map`.
- Marker posisi pengguna ditampilkan secara manual.

---

## 📦 Dependencies
