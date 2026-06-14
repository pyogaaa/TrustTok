# TrustTok Project

Repositori ini adalah aplikasi sistem berbasis web yang menggabungkan **Laravel** untuk manajemen *frontend* & *backend* serta **FastAPI** sebagai *microservice* pendukung untuk pemrosesan data yang cepat.

## 📂 Struktur Proyek
- `capstone_project/`: Direktori utama Laravel (Backend & Frontend dengan Bootstrap).
- `FastAPI/`: Direktori untuk layanan microservice pendukung.

---

## 🛠 Panduan Instalasi & Menjalankan

Silakan buka dua terminal berbeda untuk menjalankan kedua servis ini secara bersamaan:

### 1. Setup Proyek Laravel (capstone_project)
```bash
cd capstone_project


# Install dependensi PHP
composer install

# Salin file environment dan setup database
cp .env.example .env
php artisan key:generate

# Lakukan migrasi database (Pastikan database sudah dibuat di MySQL)
php artisan migrate

# Jalankan server Laravel
php artisan serve
```

### 2. Setup FastAPI (Microservice)
```bash
cd FastAPI

# Buat virtual environment (Disarankan)
python -m venv venv
# Aktifkan venv: 
# Windows: venv\Scripts\activate 
# Mac/Linux: source venv/bin/activate

# Install library yang dibutuhkan
pip install -r requirements.txt

# Jalankan server (Gunakan port 8001 jika port 8000 sudah dipakai Laravel)
uvicorn main:app --reload --port 8001
```