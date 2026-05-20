# Flight Network Analysis

Analisis jejaring penerbangan global berbasis data `ourairports.com` dan `openflights.org`. Proyek ini membangun graf penerbangan, menghitung metrik jaringan, lalu membandingkannya dengan beberapa model jejaring ideal.

## Ringkasan

- Notebook utama: `flight_network_analysis.ipynb`
- Data sumber: bandara dari OurAirports dan rute dari OpenFlights
- Output utama: visualisasi metrik jaringan dan ringkasan perbandingan model

## Fitur Analisis

- Konstruksi graf penerbangan tak berarah dari rute langsung
- Perhitungan metrik jaringan nyata:
  - jumlah node dan edge
  - average degree
  - clustering coefficient
  - average path length
  - degree assortativity
  - modularity
  - scaling exponent
- Pembandingan dengan model jaringan:
  - Erdos-Renyi
  - Watts-Strogatz
  - Barabasi-Albert
  - Xulvi-Brunet-Sokolov
  - LFR benchmark
- Visualisasi distribusi degree, small-world properties, scaling behavior, assortativity, modularity, dan dashboard ringkasan

## Persyaratan

Gunakan Python 3.10+ dengan dependensi pada `requirements.txt`:

- pandas
- numpy
- networkx
- matplotlib
- seaborn
- requests
- scipy
- powerlaw
- jupyter
- ipykernel
- python-louvain / community

## Instalasi

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

## Menjalankan Notebook

1. Buka `flight_network_analysis.ipynb` di VS Code atau Jupyter.
2. Jalankan sel dari atas ke bawah.
3. Notebook akan mengunduh data, membangun graf, menghitung metrik, dan menyimpan gambar hasil analisis ke folder root.

## Output

Notebook menghasilkan beberapa file PNG, misalnya:

- `01_degree_distribution_ER.png`
- `02_watts_strogatz_clustering_path.png`
- `03_barabasi_albert_scaling_exponent.png`
- `04_xulvi_brunet_sokolov_assortativity.png`
- `05_lfr_modularity.png`
- `06_dashboard_comparison.png`
- `07_network_visualization.png`

## Struktur Repo

- `flight_network_analysis.ipynb` - notebook utama analisis
- `requirements.txt` - daftar dependensi Python
- `README.md` - dokumentasi proyek

## Catatan

- Notebook mengunduh data langsung dari sumber publik, jadi koneksi internet diperlukan.
- Jika paket komunitas Louvain tidak tersedia, notebook memakai metode modularity alternatif.