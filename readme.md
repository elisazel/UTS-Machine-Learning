UJIAN TENGAH SEMESTER (UTS) MACHINE LEARNING

Mata Kuliah : Machine Learning
Kelas       : IFD12
Prodi       : Informatika PJJ S1
Nama        : Zelda Elisa Hijry
NIM         : 230401010046
Dosen       : Syahid Abdullah, S.Si., M.Kom

DESKRIPSI PROYEK
Repositori ini berisi penyelesaian tugas Ujian Tengah Semester (UTS) mata kuliah Machine Learning. Proyek ini terdiri dari dua modul utama yang menggunakan bahasa pemrograman Python:
1. Regresi Linier Sederhana pada dataset "Social_Network_Ads.csv".
2. Klasifikasi Naive Bayes pada dataset "Iris.csv".

STRUKTUR FILE
- SocialNetworkAds.py              : Kode program untuk Soal Nomor 1 (Regresi Linier).
- Iris.py                          : Kode program untuk Soal Nomor 2 (Naive Bayes).
- Social_Network_Ads.csv           : Dataset input untuk Soal Nomor 1.
- iris.csv                         : Dataset input untuk Soal Nomor 2.
- Result/                          : Folder output untuk grafik hasil Soal 1 dan Soal 2.
- README.md                        : Dokumentasi proyek ini.

PRASYARAT (DEPENDENCIES)
Pastikan Python 3 sudah terinstal. Library yang digunakan adalah:
- pandas
- matplotlib
- seaborn
- scikit-learn

Perintah Instalasi:
pip install pandas matplotlib seaborn scikit-learn

CARA MENJALANKAN PROGRAM

A. Menjalankan Soal 1 (Regresi Linier)
Deskripsi: Menganalisis hubungan antara Umur (Age) dan Estimasi Gaji (EstimatedSalary).
1. Pastikan file 'SocialNetworkAds.py' dan 'Social_Network_Ads.csv' ada di folder yang sama.
2. Jalankan perintah di terminal:
   python SocialNetworkAds.py
3. Output teks (MSE dan R2 Score) akan muncul di terminal.
4. Grafik regresi akan tersimpan otomatis di folder 'Result' dengan nama 'Result_Social_Network_Ads.png'.

B. Menjalankan Soal 2 (Naive Bayes)
Deskripsi: Mengklasifikasikan spesies bunga Iris dan mengevaluasi model.
1. Pastikan file 'Iris.py' dan 'iris.csv' ada di folder yang sama.
2. Jalankan perintah di terminal:
   python Iris.py
3. Output teks (Akurasi, Confusion Matrix, dan Classification Report) akan muncul di terminal.
4. Grafik heatmap Confusion Matrix akan tersimpan otomatis di folder 'Iris' dengan nama 'Result_iris.png'.

CATATAN
Script akan secara otomatis membuat folder 'Result' jika belum tersedia saat program dijalankan.