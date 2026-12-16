# Diseño, Despliegue y Validación del Entorno de Pruebas · Extagram

## 1. Planteamiento Técnico y Objetivos del Entorno de Pruebas

### 1.1. Propósito y Delimitación del Entorno
Antes de acometer el despliegue de la infraestructura definitiva distribuida, se requiere validar en un entorno controlado el comportamiento funcional, la seguridad de capa de aplicación y el modelo de persistencia de datos de **Extagram**. Esta aplicación web permite la publicación de entradas textuales acompañadas de contenido gráfico sobre un muro cronológico compartido.

El presente documento recoge la arquitectura, implementación y auditoría del **entorno de pruebas monolítico**, desplegado sobre un único contenedor LXC (`CT 101`) en el hipervisor **Proxmox VE (`pvexx`)**. Este entorno actúa exclusivamente como banco de pruebas técnico y **no constituye la topología final de producción**, la cual segregará cada rol en siete nodos independientes (`S1`–`S7`) con balanceo de carga y tolerancia a fallos.

### 1.2. Objetivos Técnicos del Laboratorio
- **Objetivo General:** Implementar, asegurar y verificar un entorno de pruebas aislado sobre Proxmox VE que valide el flujo completo de publicación, almacenamiento dual de imágenes y resolución de subdominios de **Extagram** antes de su migración a contenedores distribuidos.
- **Objetivos Específicos:**
  - Configurar una red interna aislada (`vmbr1` · `10.10.10.0/24`) con traducción de direcciones (`DNAT` / `MASQUERADE`) y reglas persistentes de reenvío (`FORWARD`) en el host Proxmox para habilitar el acceso desde estaciones cliente (`192.168.2.0/24`).
  - Desplegar una pila LEMP nativa de baja latencia (**Nginx 1.24**, **PHP 8.3-FPM** y **MariaDB 10.11**) estructurada mediante tres *Virtual Hosts* independientes (`extagram.itb`, `static.extagram.itb` y `storage.extagram.itb`) que emulan desde esta fase la separación lógica de servicios.
  - Validar el esquema de **persistencia dual** en MariaDB (`extagram_db`), almacenando simultáneamente la ruta física del fichero en disco (`/storage/uploads`) y su representación binaria (`LONGBLOB`) junto al tipo MIME real (`mime_type`).
  - Establecer el flujo de control de versiones en GitHub autenticado mediante claves asimétricas `ed25519`, garantizando el aislamiento de credenciales mediante `.gitignore`.

### 1.3. Divergencia Estructural frente a la Arquitectura Definitiva

| Componente | Entorno de Pruebas (Banco de Validación) | Arquitectura Definitiva (Entorno Objetivo `S1`–`S7`) |
| :--- | :--- | :--- |
| **Topología de Despliegue** | Monolítica sobre un único contenedor LXC (`CT 101` · `10.10.10.10`). | Distribuida en 7 nodos independientes contenedorizados (`S1`–`S7`). |
| **Entrada y Balanceo HTTP** | Instancia única de Nginx escuchando directamente en el puerto `80`. | Nodo frontal dedicado `S1` (`nginx:alpine`) operando como proxy inverso y balanceador de carga. |
| **Procesamiento PHP** | Pool único local de `PHP 8.3-FPM` vía socket Unix. | Nodos redundantes `S2` y `S3` (`php:fpm`) para renderizado del muro + nodo dedicado `S4` para procesamiento de subidas (`upload.php`). |
| **Almacenamiento y Estáticos** | *Virtual Hosts* locales compartiendo el sistema de archivos de `CT 101`. | Nodos aislados `S5` (`storage.extagram.itb`) para contenido subido y `S6` (`static.extagram.itb`) para activos de interfaz. |
| **Persistencia y Resiliencia** | MariaDB local con almacenamiento simultáneo en disco y `LONGBLOB`. | Nodo dedicado `S7` (`db.extagram.itb`) con recuperación automática desde `LONGBLOB` ante caída del nodo de almacenamiento `S5`. |

---

## 2. Arquitectura de Red e Infraestructura Virtualizada

### 2.1. Topología de Red y Enrutamiento en Proxmox VE (`pvexx`)
Para aislar el nodo de pruebas respecto a la red de clientes y permitir tanto su salida a repositorios externos como la recepción controlada de peticiones HTTP, se ha segmentado la conectividad en `/etc/network/interfaces` del hipervisor `pvexx`:

- **`vmbr1` (`10.10.10.1/24`):** Puente interno sin puertos físicos asociados (`bridge-ports none`) que aloja el contenedor de pruebas `CT 101` (`10.10.10.10/24`). Incorpora reglas `POSTROUTING` con `MASQUERADE` hacia `vmbr0` para dotar de conectividad WAN al contenedor.
- **`vmbr2` (`192.168.2.10/24`) y `vmbr0`:** Interfaces de acceso desde la red de estaciones cliente. Mediante reglas `PREROUTING` con `DNAT` persistentes en el arranque de `vmbr1`, todo el tráfico TCP entrante al puerto `80` se redirige hacia `10.10.10.10:80`:

```bash
post-up sysctl -w net.ipv4.ip_forward=1
post-up iptables -t nat -A POSTROUTING -s 10.10.10.0/24 -o vmbr0 -j MASQUERADE
post-up iptables -t nat -A PREROUTING -i vmbr2 -p tcp --dport 80 -j DNAT --to-destination 10.10.10.10:80
post-up iptables -t nat -A PREROUTING -i vmbr0 -p tcp --dport 80 -j DNAT --to-destination 10.10.10.10:80
post-up iptables -I FORWARD 1 -o vmbr1 -d 10.10.10.10 -p tcp --dport 80 -j ACCEPT
post-up iptables -I FORWARD 1 -i vmbr1 -s 10.10.10.10 -m state --state RELATED,ESTABLISHED -j ACCEPT
```

### 2.2. Dimensionamiento del Contenedor LXC `101` y Justificación Técnica

| Parámetro | Configuración Aplicada | Justificación de Ingeniería |
| :--- | :--- | :--- |
| **Identificador y Red** | `CT 101` · IP `10.10.10.10/24` (GW `10.10.10.1`) | Direccionamiento estático en subred interna `vmbr1` para garantizar reglas `DNAT` deterministas. |
| **Cómputo (`cores`)** | `4 vCPU` | Permite ejecutar sin contención tanto la pila LEMP de pruebas como el posterior despliegue anidado de 7 contenedores. |
| **Memoria y Swap** | `4096 MiB RAM` / `1024 MiB Swap` | Absorbe las operaciones de lectura/escritura de objetos binarios (`LONGBLOB`) en MariaDB y los procesos worker de `PHP-FPM`. |
| **Almacenamiento** | `24 GiB` (`local-lvm`) | Capacidad holgada para almacenar el repositorio local, ficheros multimedia de prueba e imágenes de contenedores. |
| **Características LXC** | `unprivileged=1`, `nesting=1,keyctl=1` | Aislamiento de espacios de nombres de usuario en el kernel del host, habilitando el soporte de contenedores anidados para fases posteriores. |

---

## 3. Pila Tecnológica, Segregación Lógica y Seguridad

### 3.1. Desacoplamiento mediante Virtual Hosts (`.itb`)
Aunque todos los componentes residen en `CT 101`, la configuración de Nginx (`/etc/nginx/sites-available/extagram.conf`) separa el tráfico en tres dominios distintos para validar desde el entorno de pruebas las políticas CORS, rutas de activos y cabeceras HTTP:

1. **`extagram.itb` (`/var/www/extagram/public`):** Punto de entrada principal (`extagram.php`) y endpoint de recepción de formularios (`upload.php`), procesados mediante `PHP 8.3-FPM` con límite de carga configurado a `client_max_body_size 15M`.
2. **`static.extagram.itb` (`/var/www/extagram/static`):** Servidor exclusivo para recursos estáticos de interfaz (`style.css` y `preview.svg`), descargando de lógica PHP la entrega de hojas de estilo e iconos.
3. **`storage.extagram.itb` (`/var/www/extagram/storage/uploads`):** Dominio dedicado exclusivamente a servir los ficheros gráficos cargados por los usuarios.

### 3.2. Modelo de Persistencia Dual en MariaDB (`extagram_db`)
La base de datos utiliza codificación `utf8mb4` para soportar caracteres multilingües y emojis sin pérdida de integridad. La tabla `posts` implementa un diseño híbrido que registra la referencia en sistema de archivos (`photourl`) junto al contenido binario íntegro (`image_blob`):

```sql
CREATE DATABASE IF NOT EXISTS extagram_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER IF NOT EXISTS 'extagram_admin'@'%' IDENTIFIED BY 'pass123';
GRANT ALL PRIVILEGES ON extagram_db.* TO 'extagram_admin'@'%';
FLUSH PRIVILEGES;

CREATE TABLE IF NOT EXISTS extagram_db.posts (
  id INT AUTO_INCREMENT PRIMARY KEY,
  post TEXT NOT NULL,
  photourl VARCHAR(255) DEFAULT NULL,
  image_blob LONGBLOB DEFAULT NULL,
  mime_type VARCHAR(64) DEFAULT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 3.3. Controles de Seguridad Implementados
- **Aislamiento de Credenciales:** Los parámetros de conexión a MariaDB se almacenan en `/var/www/extagram/config/db.php` (fuera del `document_root` público y con permisos `750` restringidos a `www-data`), quedando excluidos del control de versiones mediante `.gitignore`.
- **Protección contra Falsificación de Peticiones (CSRF):** Cada sesión genera un token criptográfico aleatorio (`random_bytes(16)`) validado en `upload.php` mediante comparación en tiempo constante (`hash_equals`).
- **Prevención de Inyección SQL y XSS:** Todas las inserciones en base de datos emplean consultas preparadas (`mysqli::prepare` con `bind_param`), y toda salida textual en el muro se sanea mediante `htmlspecialchars()`.
- **Validación de Tipo MIME Real:** Antes de almacenar un fichero en `storage/uploads/`, `upload.php` inspecciona su cabecera mágica mediante `mime_content_type()`, aceptando únicamente flujos verificados `image/*`.

---

## 4. Control de Versiones y Sincronización por SSH

### 4.1. Autenticación Asimétrica con GitHub (`ed25519`)
Para gestionar el código fuente y la documentación técnica sin exponer contraseñas ni tokens personales en el servidor de pruebas, se ha generado un par de claves criptográficas `ed25519` vinculado como *Deploy Key* en el repositorio remoto:

```bash
ssh-keygen -t ed25519 -C "ct101-extagram" -f /root/.ssh/id_ed25519 -N ""
cat /root/.ssh/id_ed25519.pub
ssh -T git@github.com
```

### 4.2. Flujo Operativo de Trabajo en Git
El ciclo de mantenimiento y despliegue de cambios sobre el repositorio se rige por los siguientes comandos estándar:

```bash
# Clonación del repositorio en un nodo limpio mediante SSH
git clone git@github.com:<USUARIO>/<REPOSITORIO>.git

# Verificación del árbol de trabajo e incorporación de cambios al área de preparación
git status
git add .

# Registro atómico de cambios con mensaje descriptivo
git commit -m "feat(test-env): despliegue y validacion del entorno de pruebas extagram"

# Publicación de confirmaciones hacia la rama principal remota
git push -u origin main

# Sincronización de cambios remotos en el servidor de despliegue
git pull origin main
```

---

## 5. Protocolo de Verificación y Evidencias Técnicas

### 5.1. Pruebas de Conectividad y Simulación de Carga desde Cliente (`curl`)
Desde una estación cliente conectada a la red local (`192.168.2.0/24`) con resolución en `/etc/hosts` apuntando a `192.168.2.10`, se verificó la disponibilidad de los tres *Virtual Hosts* (`HTTP/1.1 200 OK`) y se automatizó una prueba integral `POST` gestionando la cookie de sesión `PHPSESSID`, el token `csrf` y la carga de una imagen PNG:

```bash
# 1. Validación de cabeceras en los subdominios
curl -sI [http://extagram.itb/](http://extagram.itb/) | head -n 1
curl -sI [http://static.extagram.itb/style.css](http://static.extagram.itb/style.css) | head -n 1

# 2. Captura de sesión y token CSRF, y envío de publicación multimedia
CSRF=$(curl -s -c /tmp/extagram_cookies.txt [http://extagram.itb/](http://extagram.itb/) | grep -oP 'name="csrf" value="\K[^"]+')
curl -sI -b /tmp/extagram_cookies.txt \
  -F "csrf=$CSRF" \
  -F "post=Validacion desde cliente con curl" \
  -F "photo=@/tmp/test_curl.png;type=image/png" \
  [http://extagram.itb/upload.php](http://extagram.itb/upload.php) | grep -E "HTTP/|Location:"
```

La respuesta `HTTP/1.1 302 Found` con redirección `Location: /` y la posterior descarga desde `http://storage.extagram.itb/` con cabecera `Content-Type: image/png` confirman el funcionamiento íntegro del flujo HTTP.

### 5.2. Auditoría de Integridad en Base de Datos y Sistema de Archivos
Mediante consulta directa sobre `CT 101`, se cotejó la correspondencia exacta en bytes entre los ficheros almacenados en `/var/www/extagram/storage/uploads/` y la columna binaria `image_blob` en MariaDB:

```bash
pct exec 101 -- ls -lh /var/www/extagram/storage/uploads/
pct exec 101 -- mysql -e "SELECT id, post, photourl, mime_type, OCTET_LENGTH(image_blob) AS blob_bytes, created_at FROM extagram_db.posts ORDER BY id DESC;"
```

### 5.3. Registro Gráfico de Evidencias

#### Interfaz web y renderizado de publicaciones en navegador cliente
![Aplicación Extagram operativa en navegador](../01-Proyecto/evidencias/captura-mvp-navegador.png)

#### Resolución simultánea de virtual hosts (`extagram.itb`, `static` y `storage`)
![Peticiones HTTP 200 en herramientas de desarrollo](../01-Proyecto/evidencias/captura-mvp-devtools.png)

#### Verificación de servicios LEMP, almacenamiento en disco y persistencia `LONGBLOB`
![Auditoría de servicios y base de datos en CT 101](../01-Proyecto/evidencias/captura-mvp-backend.png)
