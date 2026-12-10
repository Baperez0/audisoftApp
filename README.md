<h1 align="center">AudisoftApp</h1>

<p align="center">Back office web para gestionar inventario, compras y ventas de un negocio, con control de acceso por roles.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-11-FF2D20?style=flat-square&logo=laravel&logoColor=white" />
  <img src="https://img.shields.io/badge/PHP-8.2-777BB4?style=flat-square&logo=php&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Bootstrap-5-7952B3?style=flat-square&logo=bootstrap&logoColor=white" />
  <img src="https://img.shields.io/badge/Vite-5-646CFF?style=flat-square&logo=vite&logoColor=white" />
</p>

---

## ✨ Funcionalidades

| Módulo | Qué incluye |
|---|---|
| 📦 **Inventario** | Productos, categorías e imágenes de producto |
| 🛒 **Compras** | Proveedores y órdenes de compra con detalle |
| 💰 **Ventas** | Clientes y ventas con detalle por producto |
| 👥 **Personal** | Empleados y usuarios del sistema |
| 🔐 **Roles y permisos** | Acceso por rol con `spatie/laravel-permission` (incluye super-admin) |
| 🌎 **Ubicaciones** | Países, departamentos y ciudades |
| 🖼️ **Sitio** | Carrusel / sliders de la página pública |

## 🧰 Stack

- **Backend:** Laravel 11 · PHP 8.2 · Sanctum · Intervention Image
- **Frontend:** Blade · Bootstrap 5 · Sass · Vite · AdminLTE
- **Base de datos:** MySQL
- **Pruebas:** Pest

## 🚀 Instalación

**Requisitos:** PHP 8.2+, Composer, Node.js 18+, MySQL.

```bash
git clone https://github.com/Baperez0/audisoftApp.git
cd audisoftApp

composer install
npm install

cp .env.example .env
php artisan key:generate
```

Edita `.env`:

| Variable | Para qué |
|---|---|
| `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` | Conexión a MySQL |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Usuario super-admin inicial (si dejas la contraseña vacía se genera una aleatoria y se muestra al sembrar) |

Luego:

```bash
php artisan migrate --seed
php artisan storage:link
npm run build        # o: npm run dev
php artisan serve
```

Abre http://localhost:8000 e inicia sesión con el admin.

## 🧪 Pruebas

```bash
php artisan test
```

## 📁 Estructura

```
app/          Modelos, controladores y lógica
database/     Migraciones, factories y seeders
resources/    Vistas Blade, Sass y JS
routes/       Rutas web y API
public/       Assets compilados y plantilla AdminLTE
```
