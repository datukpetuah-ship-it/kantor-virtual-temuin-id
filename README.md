# Kantor Virtual TEMUIN.ID

Versi publik lihat-saja. Pengunjung hanya bisa melihat aktivitas kantor;
tidak ada perintah dan tidak ada yang bisa diubah dari halaman ini.

Status divisi diambil dari `status.json` (data tersaring: nama divisi,
status, aktivitas umum, jumlah tim) dan diperbarui berkala mendekati
realtime. Data internal tidak diterbitkan di repo ini.

## Uji karakter 3D skeletal

Satu karakter (Gita) memakai model glTF skeletal orisinal
`models/karyawan-gita.gltf` (animasi idle, walking, sitting, typing)
yang mengikuti state aktivitas kantor yang sudah ada. Karakter
prosedural lama tidak dihapus: ia menjadi fallback bila model gagal
dimuat, dan uji ini bisa dimatikan dengan membuka halaman memakai
parameter `?glb=off`. Varian pria `models/karyawan-pria.gltf` sudah
disiapkan dari rig yang sama tetapi belum diterapkan ke karyawan lain.
Generator asetnya ada di `models/generate_karakter.py`.

Penyempurnaan karakter uji Gita (21 Des 2026): outfit ungu kontras
kursi/sofa, wajah lebih terbaca, kepala mengetik tegak, sofa
ergonomis dan posisi duduk disesuaikan, pencahayaan lebih merata,
crossfade animasi lebih halus, draw call keyboard dan shadow pass
dikurangi. Karakter lain belum diganti, menunggu persetujuan akhir.
