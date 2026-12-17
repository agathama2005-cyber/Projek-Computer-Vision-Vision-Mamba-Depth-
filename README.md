# Vision Mamba-Depth

Estimasi kedalaman monokular ringan berbasis LMDepth pada dataset NYU Depth V2.
Proyek mata kuliah Computer Vision, Teknik Komputer, Universitas Brawijaya (2026).

![Arsitektur](assets/arsitektur.png)

## Tentang
- Implementasi ulang LMDepth dalam PyTorch dengan encoder MobileNetV2.
- Decoder hibrida: 2 blok SSM dua arah dan 2 blok ConvMixer.
- Empat varian: baseline, +refinement head, +attention (CBAMLite), dan refine tuned.
- Demo kamera untuk estimasi jarak; YOLOv8n hanya dipakai untuk menentukan lokasi objek.

## Hasil (290 citra uji, bobot AbsRel terbaik)
| Model | Parameter (juta) | δ1 | AbsRel | RMSE (m) |
|---|---|---|---|---|
| Baseline | 2,66 | 0,680 | 0,202 | 0,644 |
| + Refine | 2,67 | 0,685 | 0,199 | 0,638 |
| + Attention | 2,66 | 0,678 | 0,205 | 0,657 |
| Refine tuned | 2,67 | 0,694 | 0,196 | 0,633 |

![Perbandingan prediksi](assets/perbandingan.png)
![Kurva training](assets/kurva-training.png)
![Peta galat](assets/peta-galat.png)

## Keterbatasan
- Akurasi masih di bawah LMDepth di makalah (δ1 0,833; AbsRel 0,134). Protokol evaluasinya berbeda, jadi tidak bisa dibandingkan langsung.
- Selisih antar varian kecil, sehingga belum ada yang terbukti lebih unggul.
- Bobot terbaik dipilih pada data uji (tanpa validation set) dan hanya satu seed.
- Belum diuji di perangkat embedded.

## Cara menjalankan
Buka `vision_mamba_depth.ipynb` di Google Colab (GPU T4). Dataset diunduh dari
[situs NYU Depth V2](https://cs.nyu.edu/~fergus/datasets/nyu_depth_v2) oleh notebook.
Bobot model tidak disertakan, jadi cell evaluasi dan demo perlu pelatihan terlebih dahulu (±55 menit per model).

## Tim
- **Agatha Triotama**: depth head, pipeline data, pelatihan dan evaluasi empat varian, demo kamera.
- **Siti Nur Azzahra Sabilla**: kajian Vision Mamba, loss dan optimizer, verifikasi dimensi, analisis hasil, laporan.

## Referensi
- Long & Zhou (2025), LMDepth.
