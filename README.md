# Adrick's Jr — Sistema de Facturación Web

Sistema de facturación web desarrollado con **Laravel** para el restaurante *Adrick's Jr*. Nace como solución al problema de control desordenado de ventas y pérdida de facturas físicas, centralizando la gestión de categorías, productos, clientes, ventas y usuarios en una sola plataforma.

## Tabla de contenido

- [Características](#características)
- [Tecnologías](#tecnologías)
- [Requisitos previos](#requisitos-previos)
- [Instalación](#instalación)
- [Roles y permisos](#roles-y-permisos)
- [Librerías utilizadas](#librerías-utilizadas)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Solución de problemas](#solución-de-problemas)
- [Créditos](#créditos)

## Características

- Gestión de categorías, productos, clientes y ventas (CRUD completo).
- Administración de usuarios con roles y permisos (Admin / Empleado).
- Generación de facturas en PDF.
- Panel con estadísticas y gráficos de ventas.
- Autenticación, recuperación de contraseña y verificación de correo (Laravel Breeze).
- Interfaz en español, con mensajes de error traducidos.

## Tecnologías

| Categoría        | Tecnología                                                        |
|-------------------|--------------------------------------------------------------------|
| Backend           | [Laravel 8](https://laravel.com/docs/8.x)                          |
| Autenticación     | [Laravel Breeze](https://laravel.com/docs/8.x/starter-kits)        |
| Roles y permisos  | [spatie/laravel-permission](https://spatie.be/docs/laravel-permission/v4/installation-laravel) |
| Plantillas        | [Blade](https://laravel.com/docs/8.x/blade#introduction)           |
| Base de datos     | MySQL / MariaDB                                                    |
| Frontend          | Blade + Alpine.js + Tailwind CSS                                    |
| Gráficos          | [Highcharts](https://www.highcharts.com/demo/pie-basic)            |
| Notificaciones UI | [SweetAlert2](https://sweetalert2.github.io/#download)             |
| PDF               | [barryvdh/laravel-dompdf](https://github.com/barryvdh/laravel-dompdf) |

## Requisitos previos

- [XAMPP](https://www.apachefriends.org/es/index.html) (Apache + MySQL/MariaDB + PHP)
- [Composer](https://getcomposer.org/)
- [Node.js](https://nodejs.org/) y npm (para compilar assets)
- [Tutorial de instalación y ejecución inicial](https://www.youtube.com/watch?v=KKpXpWCTlbo&list=PLPl81lqbj-4KHPEGngoy5PSjjxcwnpCdb)

## Instalación

### 1. Instalar Laravel Installer (global)

```bash
composer global require laravel/installer
```

### 2. Clonar o crear el proyecto

```bash
git clone <url-del-repositorio> empresa-adrick
cd empresa-adrick
```

> Referencia: [Tutorial para ejecutar un proyecto de Laravel](https://www.youtube.com/watch?v=EdZ0hQtrfEU)

### 3. Instalar dependencias

```bash
composer install
npm install
```

### 4. Configurar el entorno

```bash
cp .env.example .env
php artisan key:generate
```

Configura las credenciales de tu base de datos en `.env` (`DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`).

### 5. Migrar la base de datos con datos de prueba

Crea las tablas y siembra datos automáticos (categoría, producto y usuario `admin` / `1234`):

```bash
php artisan migrate --seed
```

Si necesitas reiniciar la base de datos desde cero:

```bash
php artisan migrate:fresh --seed
```

### 6. Compilar assets

```bash
npm run development   # o: npm run watch / npm run production
```

### 7. Levantar el servidor

Inicia Apache y MySQL desde XAMPP y luego ejecuta:

```bash
php artisan serve
```

La aplicación estará disponible en `http://127.0.0.1:8000`.

### Comandos útiles adicionales

Crear un controlador tipo *resource* vinculado a un modelo:

```bash
php artisan make:controller <Carpeta>/<NombreController> --resource --model=<NombreModelo>
```

Crear un listener (por ejemplo, para registrar la última fecha de conexión):

```bash
php artisan make:listener LoginListener
```

## Roles y permisos

Los roles y permisos se gestionan con el paquete [spatie/laravel-permission](https://spatie.be/docs/laravel-permission/v4/installation-laravel).

```bash
composer require spatie/laravel-permission
php artisan vendor:publish --provider="Spatie\Permission\PermissionServiceProvider"
```

Esto publica las migraciones con las 5 tablas necesarias para roles y permisos ([ver explicación en video](https://www.youtube.com/watch?v=L42lLOOLB8g)).

Para crear un seeder de roles/permisos:

```bash
php artisan make:seeder NombreSeeder
```

Luego de definir los roles y permisos, aplica los cambios:

```bash
php artisan migrate:fresh --seed
```

## Librerías utilizadas

| Librería | Descripción | Enlace |
|----------|-------------|--------|
| SweetAlert2 | Reemplazo elegante y accesible de los popups nativos de JavaScript | [Documentación](https://sweetalert2.github.io/#download) · [Tutorial](https://www.youtube.com/watch?v=D3Ww5FGa1mY) |
| Highcharts | Gráficos interactivos para el panel de estadísticas | [Demo](https://www.highcharts.com/demo/pie-basic) · [Tutorial](https://www.itsolutionstuff.com/post/how-to-add-charts-in-laravel-5-using-highcharts-example.html) |
| Laravel DomPDF | Generación de facturas en PDF | `composer require barryvdh/laravel-dompdf` · [Documentación](https://github.com/barryvdh/laravel-dompdf) |
| Eloquent | ORM de Laravel para interactuar con la base de datos | [Documentación](https://laravel.com/docs/8.x/eloquent#introduction) |
| Laravel Breeze | Autenticación (login, registro, recuperación de contraseña, verificación de correo) | [Documentación](https://laravel.com/docs/8.x/starter-kits) · [Tutorial](https://www.youtube.com/watch?v=Gx3d9n69d9o) |

## Estructura del proyecto

| Ruta | Descripción |
|------|-------------|
| `/app/Models` | Modelos del sistema con sus atributos, mapeados desde la base de datos. |
| `/resources/views` | Vistas renderizadas con el motor de plantillas Blade. |
| `/app/Http/Controllers/PagesController.php` | Controlador principal que carga vistas y funciones CRUD según la acción del usuario. |
| `/database/migrations` | Migraciones con las tablas y atributos de la base de datos. |
| `/public` | Recursos estáticos del proyecto (CSS, JS, imágenes, fuentes). |
| `/routes/web.php` | Definición de rutas principales de la aplicación. |

## Solución de problemas

- **Los cambios no se reflejan en pantalla**: fuerza la recarga con `Shift + Ctrl + R`.
- **Mensaje de error en phpMyAdmin**: normalmente se debe a las cookies generadas por el proyecto. Elimina las cookies o abre phpMyAdmin en otro navegador.
  - [Cómo eliminar cookies](https://stackoverflow.com/questions/56537958/phpmyadmin-is-suddenly-showing-errors/56538632)
  - [Errores detectados en el servidor](https://stackoverflow.com/questions/27370372/phpmyadmin-pop-up-error-notice-keeps-appearing-when-clicking-on-columns-of-datab)
- **Mostrar el usuario logueado**: [ver solución](https://es.stackoverflow.com/questions/160151/c%C3%B3mo-obtener-los-datos-del-usuario-logueado-con-laravel-auth).
- **Personalizar el login**: [ver guía](https://dev.to/kingsconsult/customize-laravel-auth-laravel-breeze-registration-and-login-1769).
- **Traducir mensajes de error (inglés/español)**: [tutorial](https://www.youtube.com/watch?v=SWg4A7SsRkU) · [repositorio de traducciones](https://github.com/Laraveles/spanish).
- **Registrar última conexión y zona horaria**: [tutorial](https://www.youtube.com/watch?v=v4IRYiylQPs) · [referencia sobre zonas horarias](https://stackoverflow.com/questions/43539332/incorrect-time-returned-in-laravel).

## Créditos

Copyright © 2020-2026 .Adrick' JR. Todos los derechos reservados.
Instituto Superior Tecnológico Guayaquil
