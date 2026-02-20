# Monitoring Stack

Stack monitoring berbasis Prometheus + Grafana yang berjalan di Docker, dilengkapi node-exporter dan cAdvisor untuk metrics server dan container.

## Komponen

| Service | Image | Fungsi |
|---|---|---|
| **Prometheus** | `prom/prometheus` | Scraping & penyimpanan metrics |
| **Grafana** | `grafana/grafana-oss` | Dashboard visualisasi |
| **Node Exporter** | `prom/node-exporter` | Metrics server (CPU, RAM, disk) |
| **cAdvisor** | `gcr.io/cadvisor/cadvisor` | Metrics Docker container |

## Struktur Folder

```
monitoring/
├── docker-compose.yml
├── .env                          ← variabel domain & credentials
├── prometheus/
│   └── prometheus.yml            ← scrape config
├── prometheus-data/              ← data TSDB (diabaikan git)
└── grafana/
    ├── data/                     ← data Grafana
    └── provisioning/             ← datasource & dashboard otomatis
```

## Konfigurasi `.env`

Buat file `.env` dari template:

```env
DOMAIN=namadomain.com
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=rahasia
```

## Setup Awal

Folder berikut **tidak ikut di-commit** (ada di `.gitignore`) dan perlu dibuat manual setelah clone:

```bash
mkdir -p prometheus-data
mkdir -p grafana/data
mkdir -p grafana/provisioning/dashboards
mkdir -p grafana/provisioning/datasources
```

Sesuaikan permission agar bisa ditulis oleh container Grafana (UID 472):

```bash
sudo chown -R 472:472 grafana/data
```

Buat file `.env` dari template di atas, lalu lanjutkan ke langkah berikutnya.

## Menjalankan


```bash
# Start semua service
sudo docker compose up -d

# Stop
sudo docker compose down

# Lihat log semua service
sudo docker compose logs -f

# Lihat log service tertentu
sudo docker logs grafana -f
sudo docker logs prometheus -f
```

## Akses Dashboard

| Service | URL |
|---|---|
| **Grafana** | `https://namadomain.com/grafana` |
| **Prometheus** | `https://namadomain.com/prometheus` |

Login Grafana: gunakan `GRAFANA_ADMIN_USER` dan `GRAFANA_ADMIN_PASSWORD` dari `.env`.

## Scrape Targets (`prometheus/prometheus.yml`)

| Job | Target | Metrics |
|---|---|---|
| `prometheus` | `prometheus:9090` | Self-monitoring |
| `node-exporter` | `node-exporter:9100` | CPU, RAM, disk, network |
| `container-portal` | `cadvisor:8080` | Docker container stats |

Tambahkan target baru di `prometheus/prometheus.yml` lalu:

```bash
# Reload config tanpa restart (jika config berubah)
sudo docker exec prometheus kill -HUP 1

# Atau restart
sudo docker compose restart prometheus
```

## Retensi Data

Prometheus menyimpan data selama **15 hari** (konfigurasi `--storage.tsdb.retention.time=15d`).
Ubah di `docker-compose.yml` sesuai kebutuhan.
