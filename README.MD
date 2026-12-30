# Nutech — UAS DevSecOps (Kelompok 5)

Repository proyek UAS DevSecOps **Kelompok 5** yang mengimplementasikan alur kerja **GitFlow**, CI/CD menggunakan **Jenkins**, SAST **SonarQube**, otomasi infrastruktur **Ansible**, kontainerisasi **Docker**, monitoring **Prometheus & Grafana**, serta logging terpusat **ELK Stack**.

---

## 1. Arsitektur Sistem & Alur Pipeline

```text
[Developer]
     │  (git push / Pull Request ke develop atau main)
     ▼
[GitHub: nutech-kelompok5] ──(GitHub Webhook)──► [Jenkins CI/CD]
                                                       │
                    ┌──────────────────────────────────┴──────────────────────────────────┐
                    ▼                                                                     ▼
         [CI Pipeline (Komponen b)]                                            [CD Pipeline (Komponen d)]
         1. Checkout                                                           6. Deploy Staging (Ansible + Docker)
         2. Build                                                              7. Health Check Staging (/health 200)
         3. Unit Test (Coverage >= 70%)                                        8. Production Gate (Manual Approval)
         4. SAST SonarQube (Quality Gate)                                      9. Deploy Production / Auto Rollback
         5. Archive Artifact
                                                                                          │
                                                                                          ▼
                                                                           [Docker Compose Environment]
                                                                           app • db • nginx • prometheus
                                                                                          │
                                                         ┌────────────────────────────────┴────────────────────────────────┐
                                                         ▼                                                                 ▼
                                            [Monitoring (Komponen f)]                                         [Logging (Komponen g)]
                                            Prometheus + Alertmanager                                         Filebeat -> Logstash
                                            Grafana (8+ Panel YAML)                                           Elasticsearch -> Kibana
```

### Komponen Utama
* **Version Control:** GitHub (`nutech-kelompok5`) dengan GitFlow & Branch Protection.
* **CI/CD & SAST:** Jenkins (`Jenkinsfile`) + SonarQube Quality Gate (0 bug BLOCKER/CRITICAL baru, coverage >= 70%, duplikasi < 15%).
* **Configuration Management:** Ansible (`provision.yml`, `deploy.yml`, Ansible Vault).
* **Container & Reverse Proxy:** Docker (multi-stage `Dockerfile`), Docker Compose (`app`, `db`, `nginx`, `prometheus`), Nginx.
* **Monitoring:** Prometheus (`/metrics`, `node-exporter`, `cAdvisor`, Nginx), Alertmanager, Grafana.
* **Logging:** ELK Stack (Elasticsearch, Logstash, Kibana) + Filebeat autodiscover.
* **Dokumentasi Tambahan:** Tersedia di folder [`docs/`](./docs/).

---

## 2. Cara Menjalankan di Lokal

1. **Clone repository dan pindah ke branch `develop`:**
   ```bash
   git clone [https://github.com/adityadwiprs190/nutech-kelompok5.git](https://github.com/adityadwiprs190/nutech-kelompok5.git)
   cd nutech-kelompok5
   git checkout develop
   ```

2. **Siapkan environment variable:**
   ```bash
   cp .env.example .env
   ```
   *(Sesuaikan nilai konfigurasi di `.env`. Jangan pernah commit `.env` atau file password Ansible Vault ke GitHub).*

3. **Jalankan seluruh stack menggunakan Docker Compose:**
   ```bash
   docker compose up -d --build
   ```

4. **Verifikasi layanan:**
   * Health check aplikasi: `http://localhost/health` (harus mengembalikan HTTP 200)
   * Metrics aplikasi: `http://localhost/metrics`

---

## 3. Alur Kerja GitFlow & Branch Protection

### Struktur Branch
* **`main`** — Branch produksi (stabil & siap rilis).
* **`develop`** — Branch integrasi utama tempat semua fitur digabungkan.
* **`feature/<nama-fitur>`** — Branch kerja tiap anggota (dibuat dari `develop`, PR ke `develop`).
* **`hotfix/<nama-perbaikan>`** — Branch perbaikan darurat (dibuat dari `main`, PR ke `main` dan `develop`).

### Cara Kontribusi Anggota Tim
```bash
git checkout develop
git pull origin develop
git checkout -b feature/nama-fitur
git add .
git commit -m "feat: deskripsi singkat perubahan"
git push -u origin feature/nama-fitur
```
Buka **Pull Request (PR)** di GitHub dari `feature/nama-fitur` menuju `develop`.

### Aturan Branch Protection (`main` & `develop`)
* **No Direct Push:** Dilarang push langsung ke `main` dan `develop`.
* **Wajib Review:** Minimal **1 reviewer** harus menyetujui PR.
* **CI Hijau:** Status build dari **Jenkins** wajib berstatus hijau (passed) sebelum PR bisa di-merge.

---

## 4. Trigger CI/CD Pipeline

* Pipeline **Jenkins** ter-trigger secara otomatis melalui **GitHub Webhook** setiap kali ada **Push** atau **Pull Request** ke branch `develop` dan `main`.
* Tahap **Deploy Production** dilindungi oleh **Production Gate** (membutuhkan *manual approval* di Jenkins) dan dilengkapi **Auto Rollback** jika *health check* gagal.

---

## 5. Pembagian Tim (Kelompok 5)

| No | Peran & Komponen | Nama |
|---|---|---|
| 1 | Repo & Version Control Lead (Komponen a) | Aditya Dwi P |
| 2 | App Dev & Unit Test Lead | Ahmad Afifi |
| 3 | CI Lead: Jenkins & SonarQube (Komponen b) | Rano Alamsyah |
| 4 | Ansible Lead (Komponen c) | Ihsan |
| 5 | CD & Release Lead: Jenkins CD (Komponen d) | *(TBA)* |
| 6 | Docker Lead (Komponen e) | Daffa |
| 7 | Monitoring Lead: Prometheus & Grafana (Komponen f) | *(TBA)* |
| 8 | Logging Lead: ELK Stack (Komponen g) | *(TBA)* |
| 9 | QA, Docs & Demo Coordinator | *(TBA)* |