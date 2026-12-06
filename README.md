# Simulasi Persamaan Pennes Bioheat 1D pada Jaringan Kulit Dua Lapis (FTCS Eksplisit)

Repositori ini berisi implementasi numerik perpindahan panas satu dimensi (1D) pada jaringan kulit dua lapis (Epidermis dan Dermis) menggunakan skema beda hingga eksplisit (*Forward-Time Central-Space*, FTCS) untuk simulasi evolusi suhu ($t_{\text{akhir}} = 300\text{ s}$) serta validasi keadaan tunak ($t = 2000\text{ s}$).

## Deskripsi Masalah

Persamaan Pennes Bioheat 1D yang diselesaikan pada domain spasial $0 \le x \le L$ ($L = 0{,}01\text{ m}$):

$$
\rho c \frac{\partial T}{\partial t} = \frac{\partial}{\partial x}\left(k \frac{\partial T}{\partial x}\right) - \omega_b \rho_b c_b (T - T_a) + q_m
$$

Domain dibagi menjadi dua lapisan dengan batas antarmuka di $x_{\text{epi}} = 0{,}001\text{ m}$ ($1\text{ mm}$):
- **Epidermis** ($0 \le x < 0{,}001\text{ m}$, avaskular): $k_1 = 0{,}24\text{ W/(m}\cdot\text{K)}$, $\rho_1 = 1200\text{ kg/m}^3$, $c_1 = 3590\text{ J/(kg}\cdot\text{K)}$, $\omega_{b,1} = 0\text{ s}^{-1}$, $q_{m,1} = 0\text{ W/m}^3$.
- **Dermis** ($0{,}001\text{ m} \le x \le 0{,}01\text{ m}$, tervaskularisasi): $k_2 = 0{,}45\text{ W/(m}\cdot\text{K)}$, $\rho_2 = 1200\text{ kg/m}^3$, $c_2 = 3300\text{ J/(kg}\cdot\text{K)}$, $\omega_{b,2} = 0{,}00125\text{ s}^{-1}$ (kondisi normal), $q_{m,2} = 368\text{ W/m}^3$.
- **Darah arteri**: $\rho_b = 1060\text{ kg/m}^3$, $c_b = 3770\text{ J/(kg}\cdot\text{K)}$, $T_a = 37{,}0\text{ }^\circ\text{C}$.

| Parameter | Simbol | Nilai | Satuan |
| :--- | :---: | :---: | :---: |
| Panjang domain | $L$ | $0{,}01$ | $\text{m}$ |
| Ketebalan epidermis | $L_{\text{epi}}$ | $0{,}001$ | $\text{m}$ |
| Suhu awal jaringan | $T(x, 0)$ | $37{,}0$ | $^\circ\text{C}$ |
| Kondisi batas permukaan | $T(0, t)$ | $5{,}0$ | $^\circ\text{C}$ |
| Kondisi batas inti | $T(L, t)$ | $37{,}0$ | $^\circ\text{C}$ |
| Jumlah titik grid (simulasi utama) | $N$ | $101$ | titik |
| Langkah ruang (untuk $N = 101$) | $\Delta x$ | $0{,}1$ | $\text{mm}$ |
| Batas waktu stabil maksimum ($N = 101$) | $\Delta t_{\max}$ | $0{,}043998$ | $\text{s}$ |
| Langkah waktu terpakai ($N = 101$, `safety_factor = 0.8`) | $\Delta t$ | $0{,}035195$ | $\text{s}$ |
| Jumlah langkah waktu ($t_{\text{akhir}} = 300\text{ s}$, $N = 101$) | $n_t$ | $8524$ | langkah |
| Durasi simulasi utama | $t_{\text{akhir}}$ | $300$ | $\text{s}$ |
| Durasi uji keadaan tunak | $t_{\text{tunak}}$ | $2000$ | $\text{s}$ |

## Metode Numerik dan Verifikasi

1. **Diskretisasi FDM**: Skema eksplisit FTCS tervektorisasi dengan konduktivitas pada antarmuka sel (`k_face`) dan perlakuan rata-rata parameter pada titik grid yang berimpit dengan $x_{\text{epi}} = 0{,}001\text{ m}$.
2. **Verifikasi Kestabilan Numerik**: Batas langkah waktu stabil $\Delta t_{\max}$ dihitung dari kontribusi difusi dan perfusi darah. Pada $N = 101$ diperoleh $\Delta t_{\max} \approx 0{,}04400\text{ s}$ dan $\Delta t \approx 0{,}03519\text{ s}$ (`8524` langkah untuk $300\text{ s}$).
3. **Uji Konvergensi Grid ($L_2$)**: Galat relatif $L_2$-norm terhadap solusi analitik keadaan tunak ($t = 2000\text{ s}$) diuji untuk tiga grid:
   - $N = 51$: galat relatif $L_2 = 6{,}759311 \times 10^{-6}$
   - $N = 101$: galat relatif $L_2 = 1{,}697087 \times 10^{-6}$
   - $N = 201$: galat relatif $L_2 = 4{,}254275 \times 10^{-7}$
   Orde konvergensi teramati berada di sekitar orde ke-2 (`1.9938` dan `1.9961`).

## Struktur Repositori

```text
.
├── .gitignore
├── README.md
├── requirements.txt
├── [NAMA_FILE_SCRIPT_ATAU_NOTEBOOK]
├── gambar1_evolusi_suhu.png
├── gambar2_validasi_konvergensi.png
├── gambar3_sensitivitas_perfusi.png
└── animasi_bioheat_kulit.gif
```

*(Sesuaikan lokasi file gambar dan `.gif` jika Anda menyimpannya di dalam subfolder tertentu, serta ganti `[NAMA_FILE_SCRIPT_ATAU_NOTEBOOK]` dengan nama file kode Anda.)*

## Hasil Visualisasi

### 1. Evolusi Distribusi Suhu (`gambar1_evolusi_suhu.png`)
Menampilkan profil suhu jaringan kulit dua lapis pada beberapa waktu (`t = 0, 5, 20, 60, 150, 300 s`) untuk terapi kompres dingin.

### 2. Validasi Keadaan Tunak dan Konvergensi Grid (`gambar2_validasi_konvergensi.png`)
Memuat perbandingan suhu keadaan tunak numerik ($N = 101$) terhadap solusi analitik eksak (panel kiri) serta plot log-log galat relatif $L_2$ terhadap $\Delta x$ dengan garis referensi orde-2 $O(\Delta x^2)$ (panel kanan).

### 3. Analisis Sensitivitas Perfusi Darah (`gambar3_sensitivitas_perfusi.png`)
Membandingkan profil suhu pada $t = 300\text{ s}$ untuk perfusi rendah ($\omega_b = 0{,}00025\text{ s}^{-1}$), kondisi normal ($\omega_b = 0{,}00125\text{ s}^{-1}$), dan perfusi tinggi ($\omega_b = 0{,}00500\text{ s}^{-1}$).

### 4. Animasi Pendinginan Jaringan Kulit (`animasi_bioheat_kulit.gif`)
Animasi evolusi profil suhu $T(x, t)$ selama $300\text{ s}$ pada $15\text{ fps}$.

## Cara Menjalankan

### Prasyarat
- Python `[DATA_REAL: versi Python, misalnya 3.10+]`
- Pustaka: `numpy`, `matplotlib`, `pillow`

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
3. Jalankan skrip atau notebook simulasi:
   ```bash
   python [NAMA_FILE_SCRIPT].py
   ```
   atau buka file `.ipynb` di Jupyter Notebook / JupyterLab lalu jalankan seluruh sel (*Run All*).

## Penulis dan Lisensi

- **Penulis**: `[NAMA_ANDA]`
- **Lisensi**: `[NAMA_LISENSI, atau hapus bagian ini jika tidak menggunakan lisensi]`