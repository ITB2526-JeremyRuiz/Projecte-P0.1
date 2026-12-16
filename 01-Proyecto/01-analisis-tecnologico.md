# Análisis de Necesidades, Estudio de Mercado y Justificación Tecnológica · Extagram

## 1. Planteamiento del Problema y Objetivos

### 1.1. Identificación de la Necesidad
El **Institut Tecnològic de Barcelona (ITB)**, centro educativo público especializado en ciclos formativos tecnológicos, ha solicitado el diseño y despliegue de la infraestructura de sistemas necesaria para poner en marcha **Extagram**, una red social interna dirigida al alumnado del instituto. Esta plataforma web permite a los estudiantes publicar mensajes de texto acompañados de material gráfico sobre un muro cronológico compartido dentro del dominio institucional (`extagram.itb`).

El código base entregado para la aplicación responde a un prototipo monolítico inicial en PHP que carece de aislamiento de credenciales, no implementa protección frente a falsificación de peticiones y depende de un único sistema de archivos local para servir tanto los activos de interfaz como las fotografías subidas por el alumnado. Para operar este servicio de forma fiable en un entorno educativo multiusuario, la infraestructura debe resolver cuatro necesidades técnicas críticas:

1. **Desacoplamiento y Alta Disponibilidad:** Absorber los picos de concurrencia propios de la actividad académica (cambios de clase, entregas o eventos del centro) evitando puntos únicos de fallo mediante el balanceo de carga HTTP entre múltiples instancias PHP y la segregación de servidores estáticos (`static.extagram.itb` y `storage.extagram.itb`).
2. **Persistencia Dual y Tolerancia a Fallos de Almacenamiento:** Garantizar que las imágenes publicadas por los estudiantes permanezcan accesibles incluso ante la caída o pérdida del nodo de almacenamiento de ficheros (`/uploads`), respaldando cada imagen como objeto binario (`LONGBLOB`) junto a su tipo MIME en la base de datos.
3. **Segmentación Estricta de Red:** Aislar los contenedores de servicio en una red interna privada (`10.10.10.0/24`) bajo un hipervisor **Proxmox VE (`pvexx`)**, exponiendo únicamente el punto de entrada HTTP hacia la red de equipos cliente del centro (`192.168.2.0/24`) mediante reglas controladas de traducción de direcciones (`DNAT` / `MASQUERADE`).
4. **Endurecimiento (*Hardening*) de Aplicación:** Mitigar vulnerabilidades críticas en entornos abiertos al alumnado —inyección SQL, *Cross-Site Scripting* (XSS), *Cross-Site Request Forgery* (CSRF) y subida arbitraria de ficheros— antes de su puesta en servicio.

### 1.2. Objetivos del Proyecto
- **Objetivo General:** Diseñar, desplegar, automatizar y documentar una arquitectura web distribuida y de alta disponibilidad para la red social **Extagram** del **Institut Tecnològic de Barcelona (ITB)** sobre **Proxmox VE** y **Docker**, garantizando el balanceo de carga, la segregación de servicios y la resiliencia de los datos.
- **Objetivos Específicos:**
  - Configurar una red segmentada en el hipervisor `pvexx` (`vmbr1` · `10.10.10.0/24` para servicios internos y `vmbr2` · `192.168.2.0/24` para estaciones cliente del instituto) con enrutamiento persistente y resolución local para los subdominios institucionales `extagram.itb`, `static.extagram.itb`, `storage.extagram.itb` y `db.extagram.itb`.
  - Validar la lógica funcional, el esquema relacional y los controles de seguridad en un **entorno de pruebas monolítico** (`CT 101`) previo a la migración a contenedores distribuidos.
  - Segregar la arquitectura definitiva en **siete nodos contenedorizados independientes (`S1`–`S7`)**: proxy inverso y balanceador (`S1`), nodos redundantes de renderizado PHP (`S2` y `S3`), nodo especializado de procesamiento de subidas (`S4`), servidores dedicados de contenido estático (`S5` y `S6`) y motor de base de datos (`S7`).
  - Establecer un flujo de trabajo reproducible basado en **Git** y **GitHub** autenticado mediante claves criptográficas `ed25519`, manteniendo las credenciales fuera del repositorio mediante `.gitignore`.

### 1.3. Público Objetivo y Perfiles de Operación
- **Alumnado del Institut Tecnològic de Barcelona (Usuarios Finales):** Estudiantes del centro público que acceden desde los puestos de las aulas o equipos conectados a la red local a `http://extagram.itb` para redactar publicaciones, compartir imágenes (`JPEG`, `PNG`, `GIF`, `WEBP`) y visualizar el muro cronológico de forma transparente ante el balanceo interno o la conmutación de almacenamiento.
- **Administradores de Sistemas (Equipo Técnico · ASIXC2A-G02):** Responsables de desplegar y mantener la infraestructura en el nodo Proxmox (`pvexx`), dimensionar el contenedor base `CT 101`, orquestar los siete servicios Docker (`S1`–`S7`), auditar la integridad `LONGBLOB` en base de datos, ejecutar pruebas de caída de nodos y documentar el ciclo técnico en GitHub y ProofHub.

---

## 2. Estudio de Mercado y Comparativa de Tecnologías

Para seleccionar la pila tecnológica óptima dentro de un entorno virtualizado con recursos de CPU y memoria acotados, se evaluaron las principales alternativas de mercado atendiendo a criterios de rendimiento, aislamiento, coste de licenciamiento (priorizando software libre adecuado a un centro educativo público) y facilidad de automatización.

### 2.1. Plataforma de Virtualización (Hipervisor)

| Criterio de Evaluación | Proxmox VE (Solución Elegida) | VMware ESXi (Broadcom) | VirtualBox / KVM puro |
| :--- | :--- | :--- | :--- |
| **Modelo de Licencia y Coste** | Software Libre (**AGPLv3**). Acceso íntegro a funcionalidades empresariales, API REST y copias de seguridad sin coste de licencia para el centro público. | Propietario. Licenciamiento comercial por suscripción de alto coste; la edición gratuita carece de APIs de respaldo y gestión centralizada. | Gratuito (GPL/PUEL), pero KVM puro carece de consola web nativa y VirtualBox está orientado a escritorio, no a producción. |
| **Arquitectura de Virtualización** | **Híbrida (KVM + LXC):** Permite ejecutar máquinas virtuales completas y contenedores Linux ultracompactos compartiendo el kernel del host. | **Monolítica (solo VMs):** Cada instancia requiere su propio kernel y sistema operativo completo, multiplicando el consumo de RAM. | **Solo VMs** en VirtualBox; administración manual mediante `virsh`/`libvirt` en KVM puro. |
| **Control de Red y Cortafuegos** | Basado en Debian GNU/Linux: soporta puentes virtuales (`vmbr`), ajuste fino de `MTU`, enrutamiento IP y reglas `iptables` (`DNAT`/`MASQUERADE`) directamente en el host. | Conmutadores virtuales (`vSwitch`) cerrados; requiere desplegar vCenter Server para enrutamiento avanzado entre segmentos. | Limitado en VirtualBox para enrutamiento complejo inter-subred y persistencia de reglas de filtrado. |
| **Copias de Seguridad y Snapshots** | Integrados de forma nativa (`vzdump`, snapshots instantáneos comprimidos con `zstd` y restauración rápida por CLI o web). | Requiere soluciones externas de terceros (como Veeam Backup) mediante licencias de pago. | Snapshots manuales básicos sin programación ni almacenamiento centralizado. |

**Justificación Técnica de Proxmox VE:**
La adopción de **Proxmox VE (`pvexx`)** permite desplegar el nodo huésped `CT 101` como un contenedor LXC sin privilegios (`unprivileged=1`) con soporte de anidamiento (`nesting=1,keyctl=1`). Esto reduce la sobrecarga de memoria respecto a una máquina virtual tradicional en más de un 60 %, habilitando capacidad suficiente (`4 vCPU`, `4096 MiB RAM`, `24 GiB` de disco) para ejecutar primero el banco de pruebas LEMP y posteriormente el clúster completo de siete contenedores Docker sin degradación de latencia.

---

### 2.2. Arquitectura de Contenerización y Orquestación (LXC + Docker)

| Criterio | Arquitectura Híbrida LXC + Docker (Elegida) | 7 Máquinas Virtuales Independientes | Kubernetes (K8s / K3s) |
| :--- | :--- | :--- | :--- |
| **Huella de Recursos (RAM/CPU)** | Mínima: imágenes ligeras (`nginx:alpine` ~15 MB, `php:fpm` ~80 MB) compartiendo el kernel del contenedor LXC `101`. | Muy elevada: 7 sistemas operativos completos requerirían más de 12–16 GiB de RAM solo para procesos base. | Moderada-alta: el plano de control (`kube-apiserver`, `etcd`, `kubelet`) consume recursos innecesarios en un único host. |
| **Despliegue e Idempotencia** | Declarativa mediante `docker-compose.yml` y `Dockerfile`, permitiendo levantar, escalar o destruir nodos (`S1`–`S7`) en segundos. | Aprovisionamiento lento; requiere herramientas adicionales (Ansible/Terraform) para mantener la consistencia. | Alta potencia de orquestación, pero complejidad operativa desproporcionada para un entorno de 7 servicios estáticos. |
| **Aislamiento de Red Interna** | Redes *bridge* definidas por el usuario con resolución DNS interna automática por nombre de servicio (`db.extagram.itb`, `S2`, `S3`). | Requiere configurar manualmente interfaces, direccionamiento y DNS interno en cada máquina virtual. | Abstracción compleja mediante CNI, Services e Ingress Controllers. |

---

### 2.3. Servidor Web, Balanceador de Carga y Capa PHP

- **Nginx (`nginx:alpine`) frente a Apache HTTP Server / HAProxy:** **Nginx** ofrece una arquitectura asíncrona orientada a eventos con un consumo de memoria inferior a 15 MB por contenedor. Permite cubrir dos roles clave con la misma tecnología: actuar como **proxy inverso y balanceador de carga HTTP** (`upstream` en el nodo `S1` distribuyendo tráfico hacia `S2` y `S3`) y operar como **servidor de alto rendimiento de archivos estáticos** en los nodos `S5` (`storage.extagram.itb`) y `S6` (`static.extagram.itb`) sin cargar intérpretes de scripting.
- **PHP 8.3-FPM (`php:fpm`) frente a `mod_php` / Node.js:** Mantiene la compatibilidad directa con el código fuente de Extagram mientras desacopla el procesamiento dinámico respecto al servidor web mediante FastCGI. Esta separación permite aislar el tráfico de lectura del muro (`S2`, `S3`) respecto al procesamiento pesado de recepción y validación de ficheros multimedia (`S4` · `upload.php`).

---

### 2.4. Motor de Base de Datos y Estrategia de Persistencia Dual

- **MariaDB / MySQL frente a PostgreSQL / Almacenamiento exclusivo en sistema de archivos:**
  - **Compatibilidad y Codificación:** Garantiza integración nativa con la extensión `mysqli` de PHP mediante sentencias preparadas y soporta `utf8mb4` de extremo a extremo para almacenar textos y emojis publicados por los estudiantes sin corrupción de caracteres.
  - **Resiliencia mediante `LONGBLOB`:** Frente a los sistemas que almacenan únicamente la ruta del fichero en disco (expuestos a pérdida de imágenes si falla el volumen de almacenamiento), el esquema de `extagram_db.posts` combina la ruta física (`photourl`) con el almacenamiento del flujo binario íntegro (`image_blob` de tipo `LONGBLOB`, hasta 4 GiB) y su tipo MIME (`mime_type`). De este modo, ante una caída del nodo de almacenamiento `S5`, la aplicación puede servir las imágenes directamente desde la base de datos `S7`.

---

### 2.5. Control de Versiones y Gestión de Proyecto

- **Git + GitHub (autenticación SSH `ed25519`):** Proporciona trazabilidad atómica de cada cambio en la infraestructura como código (`docker-compose.yml`, configuraciones Nginx, scripts PHP) y en la documentación técnica Markdown, utilizando claves asimétricas `ed25519` (*Deploy Keys*) y reglas `.gitignore` para impedir la filtración de credenciales (`config/db.php`).
- **ProofHub:** Centraliza la planificación iterativa por tareas y el registro cronológico de evidencias técnicas de inicio y cierre de jornada.

---

## 3. Arquitectura por Fases y Requisitos de Seguridad

### 3.1. Evolución del Despliegue (Entorno de Pruebas vs. Arquitectura Definitiva)
1. **Fase 1 · Entorno de Pruebas Monolítico (`CT 101`):** Implementación inicial de Nginx, PHP 8.3-FPM y MariaDB sobre un único contenedor LXC (`10.10.10.10`) con tres *Virtual Hosts* locales (`extagram.itb`, `static.extagram.itb`, `storage.extagram.itb`) para validar la funcionalidad, el esquema `LONGBLOB` y el enrutamiento `DNAT` desde estaciones cliente.
2. **Fase 2 · Arquitectura Distribuida y Alta Disponibilidad (`S1`–`S7`):** Migración a siete contenedores Docker especializados sobre `CT 101`:
   - **`S1` (`nginx:alpine`):** Proxy inverso frontal y balanceador de carga entre `S2` y `S3`, además de enrutador hacia `S4`, `S5` y `S6`.
   - **`S2` y `S3` (`php:fpm`):** Nodos redundantes de aplicación encargados de servir el muro principal (`extagram.php`).
   - **`S4` (`php:fpm`):** Nodo dedicado a la recepción de formularios (`upload.php`), escritura en volumen compartido y replicación binaria en base de datos.
   - **`S5` (`nginx:alpine`):** Servidor estático para `storage.extagram.itb` (imágenes subidas por el alumnado).
   - **`S6` (`nginx:alpine`):** Servidor estático para `static.extagram.itb` (`style.css` y `preview.svg`).
   - **`S7` (`mysql` / `mariadb`):** Nodo de base de datos (`db.extagram.itb`) con respaldo binario para continuidad de servicio.

### 3.2. Matriz de Seguridad Aplicada

| Vector de Riesgo | Medida Técnica Implementada | Capa de Aplicación |
| :--- | :--- | :--- |
| **Exposición de Credenciales** | Aislamiento de parámetros de conexión en `config/db.php` fuera del `document_root` público (`public/`), permisos `750` y exclusión en `.gitignore`. | Sistema de Archivos / Git |
| **Inyección SQL (SQLi)** | Uso exclusivo de sentencias preparadas (`mysqli::prepare` y `bind_param`) en todas las operaciones de escritura. | Backend PHP (`upload.php`) |
| **Cross-Site Request Forgery (CSRF)** | Generación de token criptográfico aleatorio por sesión (`random_bytes`) y verificación en tiempo constante mediante `hash_equals()`. | Sesión PHP / Formularios |
| **Cross-Site Scripting (XSS)** | Saneamiento estricto de todas las entradas textuales renderizadas en el muro mediante `htmlspecialchars(..., ENT_QUOTES, 'UTF-8')`. | Frontend / Renderizado PHP |
| **Subida de Archivos Maliciosos** | Validación de cabecera mágica real del archivo mediante `mime_content_type()` restringida exclusivamente a flujos `image/*` y límite de tamaño en Nginx (`15M`). | Nginx / Backend PHP |
