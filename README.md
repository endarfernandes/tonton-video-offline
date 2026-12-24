# Tonton Video Offline — Private

Player video offline pribadi, seperti Gudang PKS: halaman dibuka lewat
GitHub Pages, tetapi player hanya terbuka setelah login dengan akun
GitHub pemilik (lewat Supabase Auth yang sama dengan Gudang PKS;
pendaftaran akun baru dan login email dimatikan).

Paste link file video langsung (.mp4/.webm), video disimpan di cache
browser HP (IndexedDB), bukan di galeri, dan bisa dihapus kapan saja
jika ruang penuh. Login sekali saat ada sinyal; sesudah itu player
tetap terbuka di HP itu tanpa sinyal.

Video yang disimpan tidak diunggah ke GitHub atau server mana pun;
video hanya ada di browser HP yang menyimpannya.
