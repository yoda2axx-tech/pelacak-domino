# Pelacak Domino

Web pelacak domino set **double-6 (28 kartu)** untuk membantu menentukan kartu yang sebaiknya dimainkan.

## Cara Memakai

1. Buka `index.html` di browser (HP atau laptop). Tidak perlu internet.
2. **Pengaturan Permainan** — pilih jumlah pemain (2, 3, atau 4). Setiap pemain memegang 7 kartu; sisanya yang belum dibagikan ditampilkan otomatis (2 pemain: 14 sisa, 3 pemain: 7 sisa, 4 pemain: 0 sisa).
3. **Ujung Papan yang Terbuka** — atur angka ujung kiri dan kanan sesuai papan di meja. Kalau ronde baru dan papan masih kosong, biarkan keduanya "—".
4. **Tandai Kartumu** — pilih mode "🖐 Kartu Saya" lalu ketuk kartu yang kamu pegang (maksimal 7). Pilih mode "✅ Sudah Keluar" lalu ketuk kartu yang sudah dimainkan di meja. Ketuk kartu yang sudah ditandai untuk membatalkan tandanya.
5. **Rekomendasi Giliranmu** — web menampilkan kartu yang sebaiknya kamu mainkan beserta alasannya, dan kartu alternatif lain yang juga bisa dimainkan.
6. **Mainkan** — tekan tombol "Mainkan" pada kartu yang dipilih; kartu otomatis pindah ke "Sudah Keluar" dan ujung papan diperbarui. Kalau kartunya cocok di kedua ujung, kamu akan ditanya mau ditempel di kiri atau kanan.
7. **Urungkan** — membatalkan langkah terakhir. **Ronde Baru** — menghapus semua tanda dan memulai ronde baru.

## Cara Kerja Rekomendasi

Dari kartu di tanganmu yang cocok dengan ujung papan, dipilih yang skornya tertinggi. Skor memperhitungkan:

- **Kartu berat dan balak** — kartu bertotal besar dan balak (ganda) diprioritaskan untuk dibuang lebih awal.
- **Kartu sambungan di tangan sendiri** — kartu yang setelah dimainkan masih menyisakan kartu sambungan untuk ujung papan yang baru dinilai lebih baik.
- **Ujung yang terkunci** — kalau semua kartu suatu angka sudah diketahui keberadaannya, ujung itu terkunci dan tidak ada yang bisa menyambung di sana.
- **Peluang angka dibutuhkan lawan atau masih di tumpukan sisa** — ujung baru yang masih punya banyak kartu belum diketahui dianggap berisiko, karena lawan mungkin memegang angka itu.

## Hitungan Kartu

Bagian "Hitungan Kartu" menampilkan jumlah kartu yang **belum diketahui** (28 dikurangi kartu di tanganmu dan kartu yang sudah keluar) — artinya masih di tangan lawan atau di tumpukan sisa — beserta sisa per angka 0–6.

## Penyimpanan

Kondisi permainan tersimpan otomatis di browser (localStorage), jadi kalau halaman dimuat ulang, tandamu tidak hilang. Tekan "Ronde Baru" untuk memulai dari awal.
