<div align="center">

<img src="https://user-images.githubusercontent.com/95546174/173563025-5f610607-2f2f-4e56-a9a3-7f93a810d026.PNG" alt="MoviesApp Banner" width="100%" />

# MoviesApp | منصة أفلام للشبكات المحلية

**منصة بث أفلام محلية لشبكات MikroTik بدون إنترنت — Offline LAN Media Streaming Platform Built with Laravel**

[![Laravel](https://img.shields.io/badge/Laravel-PHP_Framework-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-Blade_%2B_MVC-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net)
[![Spatie RBAC](https://img.shields.io/badge/Auth-Spatie_Permissions-197593?style=for-the-badge&logo=laravel&logoColor=white)](https://spatie.be/docs/laravel-permission)
[![GetID3](https://img.shields.io/badge/Media-Laravel_GetID3-1A6B54?style=for-the-badge&logo=vlcmediaplayer&logoColor=white)](https://github.com/owen-oj/laravel-getid3)

[✨ Features](#-about-moviesapp-عن-المنصة) · [🎬 App Showcase](#-platform-showcase--screens) · [🏗️ Tech Stack](#-architecture--tech-stack) · [🚀 Getting Started](#-getting-started)

</div>

---

## ✨ About MoviesApp (عن المنصة)

**MoviesApp** is a self-hosted Laravel web application designed to run as a high-speed local media streaming server on **MikroTik LAN/Hotspot networks**, allowing network users to browse, search, and stream movies offline with zero external internet bandwidth usage.

- 🎬 **Local Network Media Streaming:** Serves high-definition video catalogs directly over LAN / MikroTik local networks.
- 📊 **Automated Media Metadata Extraction:** Integrates `owen-oj/laravel-getid3` to automatically read video duration, codecs, resolution, and file metadata on upload.
- 🔐 **Role-Based Access Control (RBAC):** Powered by `spatie/laravel-permission` for granular Admin, Content Manager, and Viewer roles.
- 🎨 **Responsive Blade UI:** Clean, cinema-inspired browsing experience with categories, detail pages, search, and admin management views.

---

## 🎬 Platform Showcase — Screens

### 1. Browse, Discovery & Streaming Views

| Home & Featured Catalog | Movie Discovery Grid |
| :---: | :---: |
| <img src="https://user-images.githubusercontent.com/95546174/173563139-7b931133-e671-4b0d-bd7a-da12f546ad48.PNG" width="440" /> | <img src="https://user-images.githubusercontent.com/95546174/173563361-eab71507-a684-4a4e-9a2c-6d14b34c9464.PNG" width="440" /> |

| Movie Detail & Playback | Categories & Filtering |
| :---: | :---: |
| <img src="https://user-images.githubusercontent.com/95546174/173564036-4c376a2c-6c84-4270-9270-7ec0040e8dbc.PNG" width="440" /> | <img src="https://user-images.githubusercontent.com/95546174/173564334-6b587008-33ca-4b6a-bd79-7488a7dbd6f6.PNG" width="440" /> |

### 2. Admin Dashboard, Media Upload & Role Management

| Admin Control Panel | Media Library Management |
| :---: | :---: |
| <img src="https://user-images.githubusercontent.com/95546174/173564628-ef8d7c63-b0f1-4546-98f5-83f43b785461.PNG" width="440" /> | <img src="https://user-images.githubusercontent.com/95546174/173564755-fa113476-6de6-455a-a795-158e9bbdc865.PNG" width="440" /> |

| Content Creation & Metadata | Users & Permissions (Spatie RBAC) |
| :---: | :---: |
| <img src="https://user-images.githubusercontent.com/95546174/173565247-2d1d533e-a11f-4169-bfce-459805ee4376.PNG" width="440" /> | <img src="https://user-images.githubusercontent.com/95546174/173565383-7b6e9f71-db58-4901-8e1b-1e4810ecd8b5.PNG" width="440" /> |

| Series & Collections | Playback & Player Controls |
| :---: | :---: |
| <img src="https://user-images.githubusercontent.com/95546174/173565724-c5543fd4-f100-444f-9ef1-80036ab3ffcf.PNG" width="440" /> | <img src="https://user-images.githubusercontent.com/95546174/173566075-7fb812c4-c302-4c5e-96d9-d0f6c494d48d.PNG" width="440" /> |

---

## 🏗️ Architecture & Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend Framework** | Laravel (PHP MVC) |
| **Frontend Templates** | Blade Templates · HTML5 · CSS3 · JavaScript · Laravel Mix (`webpack.mix.js`) |
| **Authorization** | `spatie/laravel-permission` (Roles & Permissions) |
| **Media Inspection** | `owen-oj/laravel-getid3` (Video/Audio Metadata Parser) |
| **Database** | MySQL / MariaDB via Eloquent ORM & Migrations |

---

## 🚀 Getting Started

### 1. Clone & Install Dependencies

```bash
git clone https://github.com/zxrelking/movie.git
cd movie
composer install
npm install && npm run dev
```

### 2. Configure Environment & Database

```bash
cp .env.example .env
php artisan key:generate
# Update DB_DATABASE, DB_USERNAME, and DB_PASSWORD in .env
php artisan migrate --seed
php artisan storage:link
```

### 3. Run Local Server

```bash
php artisan serve --host=0.0.0.0 --port=8000
```

---

<div align="center">
  <sub>Built with ❤️ using Laravel & Blade — <strong>MoviesApp</strong></sub>
</div>
