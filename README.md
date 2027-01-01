# Plataforma de Proyectos Colaborativos

Aplicación web desarrollada con Laravel para gestionar proyectos, usuarios y equipos colaborativos. La hice como proyecto práctico para aprender Laravel, Eloquent, Blade, autenticación, permisos y desarrollo web con PHP.

Forma parte del proyecto final del módulo Desarrollo Web en Entorno Servidor (DWES), correspondiente al segundo curso del Ciclo Formativo de Grado Superior en Desarrollo de Aplicaciones Web (DAW). Al ser una aplicación de aprendizaje, quizá todavía contenga errores o detalles que se me escaparon.

## Descripción

La plataforma permite registrar usuarios, iniciar sesión, crear y consultar proyectos, buscar información, gestionar perfiles y organizar colaboradores dentro de cada proyecto. Los proyectos tienen propietario, descripción, fecha límite y estado. Cada colaborador puede tener un rol y unas horas de contribución dentro del proyecto.

La aplicación sigue la arquitectura MVC de Laravel y usa Blade para renderizar las vistas en servidor.

## Funcionalidades actuales

- Registro, inicio de sesión, cierre de sesión y recuperación de contraseña mediante Laravel Breeze.
- Perfil personal con actualización de datos y contraseña.
- Listado y búsqueda de proyectos por título, descripción o estado.
- Creación, consulta, edición y eliminación de proyectos.
- Propietario asociado a cada proyecto mediante `user_id`.
- Gestión de colaboradores mediante la tabla pivote `project_user`.
- Asignación de rol y horas de contribución por colaborador.
- Gestión de equipo desde una vista dedicada.
- Listado y búsqueda de usuarios.
- Creación de usuarios desde el panel de usuarios.
- Campo `is_admin` para distinguir administradores.
- Políticas de proyecto para editar/eliminar únicamente como propietario o administrador.
- Confirmaciones JavaScript antes de eliminar proyectos y usuarios.
- Interfaz responsive con Blade, CSS, JavaScript, Tailwind/Vite y Alpine.js.

## Tecnologías

| Tecnología | Uso |
|---|---|
| PHP ^8.3 | Lenguaje del servidor |
| Laravel ^13.17 | Framework backend |
| Laravel Breeze | Autenticación |
| Blade | Plantillas SSR |
| Eloquent ORM | Modelos y relaciones |
| MySQL 8.4 | Base de datos recomendada con Laravel Sail |
| SQLite | Base de datos local alternativa |
| Laravel Sail / Docker | Entorno de desarrollo |
| Vite 8 | Compilación frontend |
| Tailwind CSS 3 / Alpine.js 3 | Estilos e interactividad |
| JavaScript | Confirmaciones y comportamiento cliente |

Laravel Sail crea servicios para MySQL, Redis, Meilisearch, Mailpit y Selenium. El proyecto puede usar MySQL mediante Sail o SQLite mediante una ejecución local.

## Modelo de datos

### Users

- `id`
- `name`
- `email`
- `password`
- `is_admin`
- `remember_token`
- timestamps

Un usuario puede:

- Ser propietario de varios proyectos.
- Colaborar en varios proyectos.
- Tener diferentes roles y horas de contribución según el proyecto.

### Projects

- `id`
- `user_id` (`users.id`, propietario)
- `title`
- `description`
- `due_date`
- `status`
- timestamps

Cada proyecto pertenece a un único propietario y puede tener varios colaboradores.

### project_user

Tabla pivote muchos a muchos entre usuarios y proyectos:

- `user_id`
- `project_id`
- `role`
- `contribution_hours`
- timestamps
- combinación única (`user_id`, `project_id`)

## Rutas principales

Todas las rutas de aplicación están dentro del middleware `auth`, excepto la raíz y las rutas de autenticación.

| Ruta | Acción |
|---|---|
| `/dashboard` | Listado y búsqueda de proyectos |
| `/projects/create` | Formulario de creación |
| `/projects/{project}` | Detalle del proyecto |
| `/projects/{project}/edit` | Edición del proyecto |
| `/projects/{project}/team` | Gestión del equipo |
| `/users` | Listado y búsqueda de usuarios |
| `/users/create` | Creación de usuario |
| `/users/{user}` | Detalle de usuario |
| `/profile` | Perfil del usuario autenticado |

## Instalación con Laravel Sail

### Requisitos

- Git
- Docker y Docker Compose
- PHP 8.3 o superior
- Composer
- Node.js y npm

### 1. Clonar

```bash
git clone https://github.com/TheSilentCoder99/Plataforma-proyectos-colaborativos.git
cd Plataforma-proyectos-colaborativos
```

### 2. Instalar dependencias PHP

```bash
composer install
```

### 3. Crear `.env`

```bash
cp .env.example .env
```

El archivo `.env` contiene secretos y configuración local. Está ignorado por Git y no debe añadirse al repositorio.

Para usar Sail con MySQL, configura al menos:

```dotenv
APP_NAME="Plataforma proyectos colaborativos"
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost

DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=sail
DB_PASSWORD=password
```

Los valores `DB_USERNAME` y `DB_PASSWORD` también los usa el contenedor MySQL de Sail. Si cambias las credenciales, usa los mismos valores en `.env`.

### 4. Generar la clave

```bash
./vendor/bin/sail up -d
./vendor/bin/sail artisan key:generate
```

### 5. Migrar y poblar

```bash
./vendor/bin/sail artisan migrate --seed
```

### 6. Instalar y compilar frontend

```bash
npm install
npm run dev
```

Para producción:

```bash
npm run build
```

La aplicación estará disponible en `http://localhost` si `APP_PORT` mantiene el valor predeterminado `80`.

Para detener Sail:

```bash
./vendor/bin/sail down
```

## Instalación local con SQLite

También puede ejecutarse sin Docker usando SQLite:

```bash
composer install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate --seed
npm install
npm run dev
php artisan serve
```

En `.env`:

```dotenv
DB_CONNECTION=sqlite
```

No añadas `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME` ni `DB_PASSWORD` para SQLite. El archivo `database/database.sqlite` está ignorado por Git.

## Seeders y usuarios de prueba

`migrate --seed` crea:

- Un usuario administrador fijo.
- Un usuario estándar fijo.
- 20 usuarios aleatorios.
- 20 proyectos aleatorios.
- Colaboradores aleatorios en cada proyecto.

Credenciales predeterminadas:

| Cuenta | Email | Contraseña |
|---|---|---|
| Administrador | `admin@correo.com` | `contraseña` |
| Usuario estándar | `Noadmin@correo.com` | `contraseña` |

El administrador puede cambiarse mediante variables opcionales en `.env`:

```dotenv
ADMIN_NAME=admin
ADMIN_EMAIL=admin@correo.com
ADMIN_PASS=contraseña
```

La contraseña del usuario estándar permanece fija en el seeder.

## Permisos y autorización

La aplicación intenta separar acciones según el usuario autenticado:

- Todas las rutas de aplicación requieren sesión iniciada.
- `ProjectPolicy` permite editar y eliminar proyectos al propietario o a un administrador.
- `UserPolicy` define las acciones de creación, actualización y eliminación de usuarios para administradores.
- Las vistas usan `@can` para mostrar algunas acciones según la policy.
- Los formularios usan protección CSRF.
- Los proyectos se eliminan mediante confirmación JavaScript.

Este apartado refleja cómo se planteó la autorización mientras aprendía Laravel. Es posible que haya casos que no estén cubiertos con el nivel de detalle que tendría una aplicación comercial.

## Seguridad básica

- `.env` está ignorado por `.gitignore`.
- `.env.example` puede versionarse porque no contiene secretos reales.
- `database/database.sqlite` está ignorado.
- Las contraseñas se almacenan mediante hash.
- Los formularios usan CSRF.
- Las entradas se validan en el servidor.
- Las claves foráneas usan eliminación en cascada.
- Las relaciones Eloquent evitan consultas manuales inseguras.

Antes de subir cambios, puede comprobarse:

```bash
git status --short
git ls-files --error-unmatch .env
```

El segundo comando debe fallar indicando que `.env` no está versionado. Conviene revisar siempre la zona de staging antes de hacer commit.

## Estructura principal

```text
app/
├── Http/Controllers/       Controladores
├── Models/                 User, Project y relación pivote
├── Policies/              ProjectPolicy y UserPolicy
database/
├── factories/              Factories
├── migrations/             Esquema
└── seeders/                Datos de prueba
resources/
├── views/                  Vistas Blade
├── js/                     JavaScript
└── css/                    Estilos
routes/web.php              Rutas web
compose.yaml                Servicios Sail
composer.json               Dependencias PHP
package.json                Dependencias frontend
multimedia/                 Capturas del proyecto
tests/                      Pruebas
```

## Autor

Proyecto desarrollado individualmente como parte del módulo DWES.

- **Desarrollador:** Alan Sepúlveda (`TheSilentCoder99`)
- **Ciclo:** Desarrollo de Aplicaciones Web (DAW)
- **Centro:** IES Celia Viñas
- **Curso:** 2026/2027

## Licencia

Proyecto desarrollado con fines educativos.
