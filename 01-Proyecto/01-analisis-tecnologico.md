# Análisis de Necesidades, Estudio de Mercado y Justificación Tecnológica · Extagram

## 1. Planteamiento del Problema y Objetivos

### 1.1. Identificación de la Necesidad
El **Institut Tecnològic de Barcelona (ITB)**, centro educativo público especializado en ciclos formativos tecnológicos, ha solicitado el diseño y despliegue de la infraestructura de sistemas necesaria para poner en marcha **Extagram**, una red social interna dirigida al alumnado del instituto. Esta plataforma web permite a los estudiantes publicar mensajes de texto acompañados de material gráfico sobre un muro cronológico compartido dentro del dominio institucional (`extagram.itb`).

El código base entregado para la aplicación responde a un prototipo monolítico inicial en PHP que carece de aislamiento de credenciales, no implementa protección frente a falsificación de peticiones y depende de un único sistema de archivos local para servir tanto los activos de interfaz como las fotografías subidas por el alumnado. Para operar este servicio de forma fiable en un entorno educativo multiusuario, la infraestructura debe resolver cuatro necesidades técnicas críticas:

1. **Desacoplamiento y Alta Disponibilidad:** Absorber los picos de concurrencia propios de la actividad académica (cambios de clase, entregas o eventos del centro) evitando puntos únicos de fallo mediante el balanceo de carga HTTP entre múltiples contenedores LXC con PHP-FPM y la segregación de servidores estáticos (`static.extagram.itb` y `storage.extagram.itb`).
2. **Persistencia Dual y Tolerancia a Fallos de Almacenamiento:** Garantizar que las imágenes publicadas por los estudiantes permanezcan accesibles incluso ante la caída o pérdida del contenedor de almacenamiento de ficheros (`S5` / directorio `/uploads`), respaldando cada imagen como objeto binario (`LONGBLOB`) junto a su tipo MIME en la base de datos (`S7`).
3. **Segmentación Estricta de Red:** Aislar los contenedores LXC de servicio en una red interna privada (`10.10.10.0/24`) bajo un hipervisor **Proxmox VE (`pvexx`)**, exponiendo únicamente el punto de entrada HTTP (`S1`) hacia la red de equipos cliente del centro (`192.168.2.0/24`) mediante reglas controladas de traducción de direcciones (`DNAT` / `MASQUERADE`).
4. **Endurecimiento (*Hardening*) de Aplicación:** Mitigar vulnerabilidades críticas en entornos abiertos al alumnado —inyección SQL, *Cross-Site Scripting* (XSS), *Cross-Site Request Forgery* (CSRF) y subida arbitraria de ficheros— antes de su puesta en servicio.

### 1.2. Objetivos del Proyecto
- **Objetivo General:** Diseñar, desplegar, automatizar y documentar una arquitectura web distribuida y de alta disponibilidad para la red social **Extagram** del **Institut Tecnològic de Barcelona (ITB)** mediante **contenedores LXC sobre Proxmox VE**, garantizando el balanceo de carga, la segregación de servicios y la resiliencia de los datos.
- **Objetivos Específicos:**
  - Configurar una red segmentada en el hipervisor `pvexx` (`vmbr1` · `10.10.10.0/24` para los contenedores LXC internos y `vmbr2` · `192.168.2.0/24` para estaciones cliente del instituto) con enrutamiento persistente y resolución local para los subdominios institucionales `extagram.itb`, `static.extagram.itb`, `storage.extagram.itb` y `db.extagram.itb`.
  - Validar la lógica funcional, el esquema relacional y los controles de seguridad en un **entorno de pruebas monolítico** (`CT 101`) previo al despliegue distribuido.
  - Desplegar la **arquitectura definitiva distribuida en siete contenedores LXC independientes (`S1`–`S7`)**: proxy inverso y balanceador de carga (`S1`), nodos redundantes de renderizado dinámico (`S2` y `S3`), contenedor especializado en procesamiento de subidas (`S4`), servidores LXC dedicados de contenido estático (`S5` y `S6`) y motor de base de datos con respaldo binario (`S7`).
  - Estructurar la documentación técnica y el código fuente en GitHub asegurando el aislamiento de credenciales mediante reglas `.gitignore`.

### 1.3. Público Objetivo y Perfiles de Operación
- **Alumnado del Institut Tecnològic de Barcelona (Usuarios Finales):** Estudiantes del centro público que acceden desde los puestos de las aulas o equipos conectados a la red local a `http://extagram.itb` para redactar publicaciones, compartir imágenes (`JPEG`, `PNG`, `GIF`, `WEBP`) y visualizar el muro cronológico de forma transparente ante el balanceo interno o la conmutación de almacenamiento.
- **Administradores de Sistemas (Equipo Técnico · ASIXC2A-G02):** Responsables de desplegar y administrar la infraestructura en el nodo Proxmox (`pvexx`), validar el contenedor de pruebas `CT 101`, aprovisionar los siete contenedores LXC definitivos (`S1`–`S7`), auditar la integridad `LONGBLOB` en base de datos, ejecutar pruebas de caída de nodos y documentar el ciclo técnico en GitHub y ProofHub.

---

## 2. Estudio de Mercado y Comparativa de Tecnologías

Para seleccionar la pila tecnológica óptima dentro de un entorno virtualizado con recursos de CPU y memoria acotados, se evaluaron las principales alternativas de mercado atendiendo a criterios de rendimiento, aislamiento, coste de licenciamiento (priorizando software libre adecuado a un centro educativo público) y facilidad de administración.

### 2.1. Plataforma de Virtualización (Hipervisor)

| Criterio de Evaluación | Proxmox VE (Solución Elegida) | VMware ESXi (Broadcom) | VirtualBox / KVM puro |
| :--- | :--- | :--- | :--- |
| **Modelo de Licencia y Coste** | Software Libre (**AGPLv3**). Acceso íntegro a funcionalidades empresariales, API REST, plantillas LXC y copias de seguridad sin coste de licencia. | Propietario. Licenciamiento comercial por suscripción de alto coste; la edición gratuita carece de APIs de respaldo y gestión centralizada. | Gratuito (GPL/PUEL), pero KVM puro carece de consola web nativa y VirtualBox está orientado a escritorio, no a producción. |
| **Arquitectura de Virtualización** | **Híbrida (KVM + LXC):** Permite ejecutar contenedores Linux ultracompactos (LXC) y máquinas virtuales completas sobre el mismo kernel del host. | **Monolítica (solo VMs):** Cada instancia requiere su propio kernel y sistema operativo completo, multiplicando el consumo de RAM. | **Solo VMs** en VirtualBox; administración manual mediante `virsh`/`libvirt` en KVM puro. |
| **Control de Red y Cortafuegos** | Basado en Debian GNU/Linux: soporta puentes virtuales (`vmbr`), ajuste fino de `MTU`, enrutamiento IP y reglas `iptables` (`DNAT`/`MASQUERADE`) directamente en el host. | Conmutadores virtuales (`vSwitch`) cerrados; requiere desplegar vCenter Server para enrutamiento avanzado entre segmentos. | Limitado en VirtualBox para enrutamiento complejo inter-subred y persistencia de reglas de filtrado. |
| **Copias de Seguridad y Clonación** | Integrados de forma nativa (`vzdump`, plantillas LXC clonables al instante y snapshots comprimidos con `zstd`). | Requiere soluciones externas de terceros (como Veeam Backup) mediante licencias de pago. | Snapshots manuales básicos sin programación ni almacenamiento centralizado. |

**Justificación Técnica de Proxmox VE:**
La adopción de **Proxmox VE (`pvexx`)** permite desplegar tanto el contenedor de validación `CT 101` como los siete nodos finales (`S1`–`S7`) directamente como **contenedores LXC sin privilegios (`unprivileged=1`)**. Al compartir el kernel del hipervisor sin necesidad de capas intermedias de virtualización anidada, se optimiza el aprovechamiento de memoria RAM y CPU, permitiendo clonar plantillas base y asignar direcciones IP estáticas en `vmbr1` de forma directa.

---

### 2.2. Contenedores LXC Nativos frente a Máquinas Virtuales Completas y Docker

| Criterio | Contenedores LXC en Proxmox VE (Elegida) | 7 Máquinas Virtuales Completas (KVM) | Contenedores de Aplicación (Docker / K8s) |
| :--- | :--- | :--- | :--- |
| **Huella de Recursos (RAM/CPU)** | Óptima: cada contenedor LXC (`S1`–`S7`) ejecuta únicamente los demonios estrictamente necesarios compartiendo el kernel de `pvexx`. | Muy elevada: 7 kernels y sistemas operativos completos requerirían más de 12–16 GiB de RAM solo para procesos base. | Ligera, pero requiere desplegar una máquina anfitriona intermedia con soporte de anidamiento (`nesting`), añadiendo una capa extra de red NAT. |
| **Integración de Red y Almacenamiento** | Directa en el hipervisor: cada LXC tiene su propia interfaz `eth0` en `vmbr1`, IP estática en `10.10.10.0/24` y puntos de montaje compartidos (`mp0`) nativos para `/uploads`. | Requiere configurar servidores NFS/SMB externos para compartir el directorio `/uploads` entre máquinas virtuales. | Exige gestionar redes *overlay/bridge* internas de Docker y mapeos de puertos adicionales sobre el host anfitrión. |
| **Administración y Ciclo de Vida** | Gestión unificada desde la interfaz web y CLI (`pct`) de Proxmox VE con `systemd` completo dentro de cada contenedor y copias `vzdump`. | Aprovisionamiento lento y mayor tiempo de arranque por nodo. | Orientado a microservicios efímeros; mayor complejidad de depuración de red entre capas. |

---

### 2.3. Servidor Web, Balanceador de Carga y Capa PHP

- **Nginx frente a Apache HTTP Server / HAProxy:** **Nginx** ofrece una arquitectura asíncrona orientada a eventos con un consumo mínimo de memoria por contenedor LXC. Permite cubrir dos roles clave con la misma tecnología: actuar como **proxy inverso y balanceador de carga HTTP** (`upstream` en el contenedor LXC `S1` distribuyendo tráfico hacia `S2` y `S3`) y operar como **servidor de alto rendimiento de archivos estáticos** en los contenedores LXC `S5` (`storage.extagram.itb`) y `S6` (`static.extagram.itb`) sin cargar intérpretes de scripting.
- **PHP 8.3-FPM frente a `mod_php` / Node.js:** Mantiene la compatibilidad directa con el código fuente de Extagram mientras desacopla el procesamiento dinámico respecto al servidor web mediante FastCGI. Esta separación permite aislar en contenedores LXC independientes el tráfico de lectura del muro (`S2`, `S3`) respecto al procesamiento pesado de recepción y validación de ficheros multimedia (`S4` · `upload.php`).

---

### 2.4. Motor de Base de Datos y Estrategia de Persistencia Dual

- **MySQL / MariaDB frente a PostgreSQL / Almacenamiento exclusivo en sistema de archivos:**
  - **Compatibilidad y Codificación:** Garantiza integración nativa con la extensión `mysqli` de PHP mediante sentencias preparadas y soporta `utf8mb4` de extremo a extremo para almacenar textos y emojis publicados por los estudiantes sin corrupción de caracteres.
  - **Resiliencia mediante `LONGBLOB`:** Frente a los sistemas que almacenan únicamente la ruta del fichero en disco (expuestos a pérdida de imágenes si falla el almacenamiento), el esquema de `extagram_db.posts` combina la ruta física (`photourl`) con el almacenamiento del flujo binario íntegro (`image_blob` de tipo `LONGBLOB`, hasta 4 GiB) y su tipo MIME (`mime_type`). De este modo, ante una caída del contenedor LXC `S5` o indisponibilidad del directorio `/uploads`, la aplicación puede cargar las imágenes directamente como *blobs* desde el contenedor de base de datos `S7`.

---

## 3. Evolución de la Arquitectura y Requisitos de Seguridad

### 3.1. Fase 1 · Entorno de Pruebas Monolítico (`CT 101`)
Como paso previo al despliegue distribuido, se implementa un banco de validación en un único contenedor LXC (`CT 101` · `10.10.10.10`) en Proxmox VE ejecutando Nginx, PHP 8.3-FPM y MariaDB de forma conjunta. Aunque todos los componentes residen temporalmente en `CT 101`, Nginx segrega el tráfico en tres *Virtual Hosts* (`extagram.itb`, `static.extagram.itb` y `storage.extagram.itb`) y MariaDB implementa ya el esquema híbrido con `LONGBLOB`, permitiendo certificar la funcionalidad y la seguridad antes de segregar los servicios.

### 3.2. Fase 2 · Arquitectura Definitiva Objetivo (7 Contenedores LXC `S1`–`S7`)
La estructura final de producción abandona el contenedor único de pruebas `CT 101` y segrega cada rol en **siete contenedores LXC independientes (`S1`–`S7`)** desplegados sobre Proxmox VE (`vmbr1`), respaldados por almacenamiento compartido para `/uploads` y almacenamiento persistente `dbdata/` en `S7`:

```mermaid
flowchart TD
    Browser["Browser (Cliente Web)"] --> S1

    subgraph Proxmox_VE ["Arquitectura Definitiva Objetivo · Contenedores LXC en Proxmox VE (S1–S7)"]
        S1["<b>S1 · LXC Nginx</b><br/>Proxy Inverso & Load Balancer"]

        S1 --> S2["<b>S2 · LXC PHP-FPM</b><br/>extagram.php<br/>(Parte dinámica 1)"]
        S1 --> S3["<b>S3 · LXC PHP-FPM</b><br/>extagram.php<br/>(Parte dinámica 1)"]
        S1 --> S4["<b>S4 · LXC PHP-FPM</b><br/>upload.php<br/>(Parte dinámica 2)"]
        S1 --> S5["<b>S5 · LXC Nginx</b><br/>Images Server<br/>(Parte estática)"]
        S1 --> S6["<b>S6 · LXC Nginx</b><br/>Static Server<br/>(style.css / preview.svg)"]

        S2 --> S7["<b>S7 · LXC MySQL/MariaDB</b><br/>Base de Datos + Respaldo BLOB"]
        S3 --> S7
        S4 --> S7

        S7 -.- dbdata[("dbdata/<br/>(Disco LXC S7)")]
        S4 -.- uploads[("uploads/<br/>(Punto de montaje compartido)")]
        S5 -.- uploads
    end
```

#### Especificación funcional de los contenedores LXC de la arquitectura definitiva:
- **`S1` (Contenedor LXC · Nginx Proxy Inverso y Balanceador de Carga):** Contiene un servidor NGINX utilizado como proxy inverso que recibe todas las peticiones procedentes del navegador cliente. Para las peticiones dirigidas al script `extagram.php`, realiza un balanceo de carga HTTP entre los contenedores LXC `S2` y `S3`, enrutando además las subidas hacia `S4` y los recursos estáticos hacia `S5` y `S6`.
- **`S2` y `S3` (Contenedores LXC · PHP-FPM · Parte Dinámica 1 de la Web):** Disponen del servicio `PHP-FPM` encargado de ejecutar el script `extagram.php` de forma redundante para consultar las entradas en `S7` y renderizar el muro principal de la aplicación.
- **`S4` (Contenedor LXC · PHP-FPM · Parte Dinámica 2 de la Web):** Incorpora el servicio `PHP-FPM` para ejecutar exclusivamente el script `upload.php`. Procesa las publicaciones multimedia y almacena los archivos (imágenes) en un directorio compartido (`/uploads`) montado en el servidor, replicando simultáneamente su contenido binario en `S7`.
- **`S5` (Contenedor LXC · Nginx · Parte Estática de Imágenes):** Ejecuta un servidor NGINX dedicado a servir directamente las imágenes que han sido cargadas en el directorio `/uploads` a través de `S4` (`storage.extagram.itb`).
- **`S6` (Contenedor LXC · Nginx · Parte Estática de Interfaz):** Ejecuta un servidor NGINX encargado de servir exclusivamente los ficheros estáticos de diseño de la aplicación (`style.css` y `preview.svg` en `static.extagram.itb`).
- **`S7` (Contenedor LXC · MySQL/MariaDB · Base de Datos y Respaldo BLOB):** Contiene el motor de base de datos relacional respaldado por su volumen `dbdata/`. Replica el contenido binario de la carpeta de ficheros (`/uploads`), de forma que si dicha carpeta o el contenedor LXC `S5` dejan de estar disponibles, los ficheros se cargan automáticamente como *blobs* (`LONGBLOB`) desde la base de datos.

#### Comparativa estructural entre el entorno de pruebas y la arquitectura definitiva:

| Componente | Entorno de Pruebas (`CT 101` · Banco de Validación) | Arquitectura Definitiva (7 Contenedores LXC `S1`–`S7`) |
| :--- | :--- | :--- |
| **Topología de Despliegue** | Monolítica sobre un único contenedor LXC (`CT 101` · `10.10.10.10`). | Distribuida en 7 contenedores LXC independientes en Proxmox VE (`S1`–`S7`). |
| **Entrada y Balanceo HTTP** | Instancia única de Nginx escuchando directamente en el puerto `80`. | Contenedor LXC frontal dedicado `S1` (Nginx) como proxy inverso y balanceador entre `S2` y `S3`. |
| **Procesamiento PHP** | Pool único local de `PHP 8.3-FPM` vía socket Unix en `CT 101`. | Contenedores LXC redundantes `S2` y `S3` (`PHP-FPM`) para `extagram.php` + contenedor LXC `S4` (`PHP-FPM`) para `upload.php`. |
| **Almacenamiento y Estáticos** | *Virtual Hosts* locales compartiendo el sistema de archivos de `CT 101`. | Contenedores LXC aislados `S5` (Nginx) para `/uploads` compartido y `S6` (Nginx) para `style.css` y `preview.svg`. |
| **Persistencia y Resiliencia** | MariaDB local en `CT 101` con almacenamiento en disco y `LONGBLOB`. | Contenedor LXC dedicado `S7` (`dbdata/`) con carga automática desde `LONGBLOB` si `/uploads` (`S5`) no está disponible. |

---

## 4. Matriz de Seguridad Aplicada

| Vector de Riesgo | Medida Técnica Implementada | Capa de Aplicación |
| :--- | :--- | :--- |
| **Exposición de Credenciales** | Aislamiento de parámetros de conexión en `config/db.php` fuera del `document_root` público (`public/`), permisos `750` y exclusión en `.gitignore`. | Sistema de Archivos / Git |
| **Inyección SQL (SQLi)** | Uso exclusivo de sentencias preparadas (`mysqli::prepare` y `bind_param`) en todas las operaciones de escritura. | Backend PHP (`upload.php`) |
| **Cross-Site Request Forgery (CSRF)** | Generación de token criptográfico aleatorio por sesión (`random_bytes`) y verificación en tiempo constante mediante `hash_equals()`. | Sesión PHP / Formularios |
| **Cross-Site Scripting (XSS)** | Saneamiento estricto de todas las entradas textuales renderizadas en el muro mediante `htmlspecialchars(..., ENT_QUOTES, 'UTF-8')`. | Frontend / Renderizado PHP |
| **Subida de Archivos Maliciosos** | Validación de cabecera mágica real del archivo mediante `mime_content_type()` restringida exclusivamente a flujos `image/*` y límite de tamaño en Nginx (`15M`). | Nginx / Backend PHP |
