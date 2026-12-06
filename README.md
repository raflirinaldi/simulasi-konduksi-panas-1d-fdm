# Simulasi Konduksi Panas 1D pada Batang Kuningan (Metode Beda Hingga / FDM)

Repositori ini berisi implementasi numerik perpindahan panas konduksi satu dimensi (1D) pada batang kuningan menggunakan metode beda hingga (*Finite Difference Method*, FDM) hingga mencapai keadaan tunak pada $t = 2000\text{ s}$.

## Deskripsi Masalah

Persamaan difusi panas 1D yang diselesaikan:

$$\frac{\partial T}{\partial t} = \alpha \frac{\partial^2 T}{\partial x^2}$$

Parameter simulasi dan kondisi batas yang digunakan dalam notebook:

| Parameter | Simbol | Nilai | Satuan |
| :--- | :---: | :---: | :---: |
| Panjang batang | $L$ | `[DATA_REAL: panjang batang]` | m |
| Difusivitas termal kuningan | $\alpha$ | `[DATA_REAL: nilai alfa]` | $\text{m}^2/\text{s}$ |
| Temperatur awal | $T(x, 0)$ | `[DATA_REAL: temperatur awal]` | `[DATA_REAL: °C atau K]` |
| Kondisi batas kiri | $T(0, t)$ | `[DATA_REAL: batas kiri]` | `[DATA_REAL: °C atau K]` |
| Kondisi batas kanan | $T(L, t)$ | `[DATA_REAL: batas kanan]` | `[DATA_REAL: °C atau K]` |
| Jumlah titik grid | $N$ | `[DATA_REAL: jumlah grid]` | - |
| Langkah waktu | $\Delta t$ | `[DATA_REAL: langkah waktu]` | s |
| Durasi simulasi | $t_{\text{akhir}}$ | $2000$ | s |

## Metode Numerik dan Verifikasi

1. **Diskretisasi FDM**: `[DATA_REAL: sebutkan skema yang dipakai, misalnya FTCS eksplisit atau Crank-Nicolson]`.
2. **Verifikasi Kestabilan Numerik**: `[DATA_REAL: cantumkan syarat kestabilan dan nilai aktual bilangan Fourier / CFL yang dihitung di notebook]`.
3. **Uji Konvergensi Grid ($L_2$)**: Galat norm $L_2$ dihitung untuk beberapa variasi resolusi grid (`[DATA_REAL: daftar N yang diuji]`), dengan hasil orde konvergensi sebesar `[DATA_REAL: nilai orde konvergensi]` dan galat minimum `[DATA_REAL: nilai galat L2]`.

## Struktur Repositori

```text
.
├── .gitignore
├── README.md
├── requirements.txt
├── [NAMA_FILE_NOTEBOOK].ipynb
└── outputs/
    ├── [distribusi_temperatur].png
    ├── [evolusi_temperatur].png
    ├── [konvergensi_grid].png
    ├── [kontur_spasiotemporal].png
    └── [animasi_panas].gif
```

*(Sesuaikan nama file di atas dengan nama file aktual di repositori Anda. Hapus baris `.gif` jika file animasi tidak di-push ke Git.)*

## Hasil Visualisasi

### 1. Distribusi Temperatur
![Distribusi temperatur sepanjang batang kuningan](outputs/[distribusi_temperatur].png)

### 2. Evolusi Profil Temperatur
![Evolusi profil temperatur terhadap waktu hingga 2000 detik](outputs/[evolusi_temperatur].png)

### 3. Kurva Konvergensi Grid ($L_2$)
![Kurva konvergensi grid menggunakan galat norm L2](outputs/[konvergensi_grid].png)

### 4. Peta Kontur Spasio-Temporal
![Peta kontur temperatur terhadap posisi dan waktu](outputs/[kontur_spasiotemporal].png)

### 5. Animasi Perubahan Temperatur (Opsional)
![Animasi evolusi temperatur batang kuningan](outputs/[animasi_panas].gif)

## Cara Menjalankan

### Prasyarat
- Python `[DATA_REAL: versi Python, misalnya 3.10+]`
- Pustaka yang terdaftar pada `requirements.txt`

### Langkah Instalasi dan Eksekusi

1. Kloning repositori:
   ```bash
   git clone <URL-REPOSITORI-ANDA>
   cd <NAMA-FOLDER-REPOSITORI>
   ```
2. Pasang dependensi:
   ```bash
   pip install -r requirements.txt
   ```
3. Jalankan Jupyter Notebook:
   ```bash
   jupyter notebook [NAMA_FILE_NOTEBOOK].ipynb
   ```
4. Jalankan seluruh sel dari atas ke bawah (*Run All*) untuk mereproduksi perhitungan, verifikasi, grafik `.png`, dan animasi `.gif`.

## Penulis dan Lisensi

- **Penulis**: `[NAMA_ANDA]`
- **Lisensi**: `[NAMA_LISENSI, atau hapus bagian ini jika tidak menggunakan lisensi]`