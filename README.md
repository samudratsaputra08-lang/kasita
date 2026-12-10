# Kasita — Aplikasi Web Tabungan Bersama

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Firebase](https://img.shields.io/badge/Firebase-Auth%20%26%20Firestore-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com/)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-000000?logo=vercel&logoColor=white)](https://kasita-five.vercel.app)

Aplikasi web **nabung bersama** berbasis React, TypeScript, Vite, Firebase Firestore real-time, visualisasi grafik Recharts, dan integrasi Gemini API.

- **Live Demo:** [kasita-five.vercel.app](https://kasita-five.vercel.app)

## Alur Aplikasi & Skema Data

```mermaid
flowchart LR
    Auth["AuthScreen (Firebase Auth)"] --> Room{"Cek roomId User"}
    Room -->|"Belum ada"| Setup["SetupScreen (Buat / Gabung Ruang Tabungan)"]
    Setup --> Dash["DashboardScreen (Ringkasan & Grafik Recharts)"]
    Room -->|"Sudah ada"| Dash
    Dash --> Modal["AddTransactionModal (Catat Pemasukan / Pengeluaran)"]
    Modal --> FS["Cloud Firestore (Real-time Subscription)"]
    FS --> Dash
```

```mermaid
erDiagram
    USERS ||--o{ SPACES : "mengakses via roomId"
    SPACES ||--o{ TRANSACTIONS : "memiliki subcollection"
    USERS {
        string uid
        string roomId
    }
    SPACES {
        string id
    }
    TRANSACTIONS {
        string id
        string type
    }
```

## Fitur Utama

- **Autentikasi & Ruang Bersama (`roomId`):** Pengguna masuk via Firebase Auth lalu membuat atau bergabung ke ruang tabungan bersama.
- **Pencatatan Real-Time:** Tambah dan hapus transaksi pemasukan/pengeluaran (`AddTransactionModal`) yang langsung tersinkronisasi melalui Firestore.
- **Visualisasi Progres:** Grafik interaktif menggunakan `recharts` dengan ikon `lucide-react` dan styling Tailwind CSS v4.

## Menjalankan Secara Lokal

Prasyarat: **Node.js 18+**.

```bash
git clone https://github.com/samudratsaputra08-lang/kasita.git
cd kasita
npm install
```

Salin `.env.example` menjadi `.env` dan isi variabel lingkungan yang diperlukan (`GEMINI_API_KEY`, `APP_URL`), lalu jalankan server pengembangan:

```bash
npm run dev
```

Skrip lainnya:
- `npm run build` — build aplikasi produksi via Vite
- `npm run lint` — pengecekan tipe TypeScript (`tsc --noEmit`)
