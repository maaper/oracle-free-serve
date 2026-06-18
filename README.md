# 🚀 Guía Completa: Servidor VPS Gratis para Siempre en Oracle Cloud (OCI) sin Complicaciones

Este repositorio contiene el paso a paso detallado para aprovisionar y configurar un servidor virtual (VPS) de alto rendimiento de forma **completamente gratuita** utilizando el plan *Always Free* de Oracle Cloud Infrastructure (OCI).

A diferencia de otras guías, este documento describe el camino óptimo y directo, eliminando los errores comunes de falta de capacidad mediante el modelo de cuenta Pay-As-You-Go (sin costes adicionales si te mantienes en los límites gratuitos).

---

## 📊 Especificaciones del Servidor Aprovisionado

Al finalizar esta guía, tendrás un servidor con las siguientes características a coste cero (€0.00/mes):

Desde el 15 de junio de 2026, Oracle cambia sus condiciones de forma silenciosa el plan gratuito pasa de 4 nucleos 24 gigas a 2 nucleos 12 gigas.

| Recurso | Capacidad Asignada | Límite Máximo Gratuito de OCI |
| :--- | :--- | :--- |
| **☕ Procesador (CPU)** | 2 Cores (Ampere Altra ARM) | 2 Cores mensuales (3.000 horas/mes) |
| **🧠 Memoria RAM** | 12 GB de RAM | 12 GB mensuales (18.000 GB-horas/mes) |
| **💾 Almacenamiento** | 200 GB (Disco de Arranque SSD) | 200 GB de almacenamiento total |
| **💿 Sistema Operativo** | Ubuntu 24.04 LTS (aarch64) | N/A |
| **🌐 IP Pública** | 1 IP Efímera Activa | 1 IP Efímera Activa |

---

## 📌 Índice de Contenidos

- [Fase 1: Registro de la Cuenta y Validación de Identidad](#fase-1-registro-de-la-cuenta-y-validación-de-identidad)
- [Fase 2: El Truco Clave – Upgrade a Cuenta Pay-As-You-Go](#fase-2-el-truco-clave-–-upgrade-a-cuenta-pay-as-you-go)
- [Fase 3: Creación de la Instancia en el Panel de Oracle](#fase-3-creación-de-la-instancia-en-el-panel-de-oracle)
- [Fase 4: Configuración de Red en el Panel de Oracle (Puertos e IP)](#fase-4-configuración-de-red-en-el-panel-de-oracle-puertos-e-ip)
- [Fase 5: Conexión SSH y Configuración Inicial del Sistema Operativo](#fase-5-conexión-ssh-y-configuración-inicial-del-sistema-operativo)
- [Fase 6: Desbloqueo del Firewall Nativo de Oracle en Ubuntu](#fase-6-desbloqueo-del-firewall-nativo-de-oracle-en-ubuntu)

---

## 🔑 Fase 1: Registro de la Cuenta y Validación de Identidad

El proceso de registro es la fase más estricta debido a los sistemas de verificación antifraude de Oracle.

1. Accede a la web de [Oracle Cloud Free Tier](https://www.oracle.com/cloud/free/) y haz clic en **Comience ya gratuitamente**.
2. **Coincidencia de datos estricta (Crucial):** El nombre, dirección física, número de teléfono y correo electrónico que introduzcas en el formulario de registro deben coincidir exactamente con los datos del titular de la tarjeta que usarás para validar la cuenta.
3. **Tipo de tarjeta:** Debe ser una tarjeta de crédito o débito física. No se aceptan tarjetas virtuales ni de prepago.
4. **Elección de la Región de Origen (Home Region):** Selecciona la región geográfica con cuidado (p. ej., `Spain Central (Madrid)`). Los recursos siempre gratuitos sólo se pueden crear en tu región de origen y esta no se puede cambiar posteriormente.
5. **Verificación de la tarjeta:** Oracle realizará una preautorización temporal de aproximadamente 1 USD o 1 EUR para comprobar la autenticidad de la tarjeta. Este cargo provisional se devuelve de inmediato.

> [!IMPORTANT]
> Si los datos de facturación no coinciden exactamente con los de tu tarjeta de crédito, Oracle rechazará tu registro de manera automática e irrevocable.

---

## ⚡ Fase 2: El Truco Clave – Upgrade a Cuenta Pay-As-You-Go

Si intentas crear el servidor potente con una cuenta gratuita básica, recibirás de forma sistemática el error **"Out of capacity"** (Sin capacidad de recursos libres). Para solucionarlo y asegurar la disponibilidad del hardware, debes subir la categoría de tu cuenta.

1. Una vez creada la cuenta, dirígete al menú superior izquierdo de OCI y ve a **Account Management (Gestión de cuenta) > Upgrades and Payment Management (Upgrades y gestión de pagos)**.
2. Haz clic en **Upgrade Account (Actualizar cuenta)** para pasar al modelo **Pay-As-You-Go (Pago por uso)**.
3. **Autorización temporal de seguridad:** Durante este proceso, Oracle realizará una preautorización en tu tarjeta de aproximadamente 100 USD (unos 93 EUR). Este movimiento es una comprobación automática de la validez de la tarjeta. El banco lo reflejará como una retención y se devolverá por completo de forma automática en unas horas.
4. **Espera de aprobación:** Recibirás un correo electrónico confirmando que tu solicitud de upgrade está en proceso. El cambio de categoría puede tardar desde unas horas hasta 2 días hábiles en completarse. **No intentes crear la máquina potente hasta que no recibas el correo de confirmación de que ya eres cliente Pay-As-You-Go.**

> [!NOTE]
> **Nota de coste:** El modelo Pay-As-You-Go solo te cobrará si creas recursos que superen los límites gratuitos de la cuenta. Mientras mantengas la máquina con 2 CPUs, 12 GB de RAM y 200 GB de disco, tu factura mensual seguirá siendo de **0,00 €**.
> Además, este nivel de cuenta Pay-As-You-Go evita que Oracle borre tu máquina por "inactividad" si no detecta uso de CPU continuo durante 7 días.

---

## 🛠️ Fase 3: Creación de la Instancia en el Panel de Oracle

Una vez que tu cuenta haya pasado oficialmente al plan Pay-As-You-Go, dirígete a **Compute (Computación) > Instances (Instancias)** y haz clic en **Create Instance (Crear Instancia)**.

### 1. Nombre y Compartimento
* Deja los campos de nombre y compartimento en sus valores por defecto o asígnale un nombre descriptivo a tu máquina.

### 2. Opciones Avanzadas (Placement & Capacity)
* En la sección **Advanced Options**, mantén seleccionada la opción **On-demand capacity** (Capacidad bajo demanda).
* En **Fault Domain** (Dominio de fallos), se recomienda activar la casilla **Create instance without specifying a fault domain** para que la infraestructura asigne automáticamente la máquina en el nodo físico con espacio disponible en ese instante.

### 3. Imagen (Image)
* Haz clic en **Change image** (Cambiar imagen).
* Selecciona **Ubuntu** como sistema operativo.
* Selecciona específicamente la versión **Canonical Ubuntu 24.04** (o la versión LTS más reciente disponible) con la arquitectura **aarch64 (ARM)**.

### 4. Forma (Shape / Hardware)
* Haz clic en **Change shape** (Cambiar forma).
* Selecciona la arquitectura **Ampere (Arm-based processor)**.
* Marca la opción **VM.Standard.A1.Flex** (Apto para siempre gratis / *Always Free-eligible*).
* Configura los deslizadores en:
  * **OCPUs:** 2
  * **Memory (GB):** 12

### 5. Configuración de Red (Networking)
* Deja seleccionada la opción **Create new virtual cloud network** (Crear nueva red virtual de nube) y **Create new public subnet** (Crear nueva subred pública). Esto creará los recursos de red automáticamente.
* En **Public IP Address**, asegúrate de que esté marcado **Assign a public IPv4 address** (Asignar dirección IP pública IPv4).

### 6. Claves SSH (SSH Keys)
Para acceder a tu servidor, no utilizarás contraseña sino un archivo de claves SSH seguro:
* Haz clic en **Generate a key pair for me** (Generar par de claves para mí).
* Haz clic obligatoriamente en los dos botones de descarga:
  1. **Save private key** (Guardar clave privada - archivo `.key` / `.private`). Este archivo es tu llave de acceso exclusiva, guárdalo bien y nunca lo compartas.
  2. **Save public key** (Guardar clave pública - archivo `.pub`).

### 7. Volumen de Arranque (Boot Volume)
* Despliega la sección inferior del volumen de arranque y marca la casilla para especificar un tamaño personalizado.
* Configura el tamaño del disco exactamente en **200 GB** para exprimir al máximo el límite gratuito de almacenamiento sin generar costes adicionales.

### 8. Creación de la Instancia
* Haz clic en **Create** (Crear). El estado del servidor pasará a "Provisioning" y se activará en pocos minutos.

---

## 🌐 Fase 4: Configuración de Red en el Panel de Oracle (Puertos e IP)

Antes de conectarte por terminal, debes abrir los puertos de red en el panel de control de Oracle Cloud (Firewall Cloud).

### 1. Asegurar la asignación de la IP Pública
Si por algún motivo del asistente no se asignó correctamente tu IP pública, realiza este paso rápido:
1. Dentro de la página de detalles de tu instancia, en la barra lateral izquierda ve a **Resources (Recursos) > Attached VNICs (VNIC conectadas)**.
2. Haz clic en el nombre de la VNIC principal.
3. Ve a **IPv4 Addresses** (Direcciones IPv4), haz clic en los tres puntos de la derecha de la IP y selecciona **Edit**.
4. Selecciona el tipo de IP **Ephemeral public IP** (IP pública efímera). Esta IP es completamente gratuita y permanecerá fija mientras no elimines físicamente la instancia.

### 2. Apertura de puertos (HTTP / HTTPS)
De manera nativa, Oracle bloquea todos los accesos excepto el SSH (puerto 22). Para abrir los puertos web tradicionales (80 y 443):
1. En los detalles de tu instancia, en el bloque de información de red, haz clic sobre el enlace de tu **Subnet** (Subred pública).
2. Haz clic sobre el nombre de tu **Security List** (Lista de seguridad de la subred).
3. Haz clic en **Add Ingress Rules** (Añadir reglas de entrada).
4. Crea la regla para el tráfico HTTP (Puerto 80) introduciendo los siguientes valores:
   * **Source Type:** CIDR
   * **Source CIDR:** `0.0.0.0/0`
   * **IP Protocol:** TCP
   * **Destination Port Range:** `80`
   * Haz clic en **Add Ingress Rules**.
5. Crea otra regla idéntica para el tráfico HTTPS (Puerto 443) modificando el parámetro:
   * **Destination Port Range:** `443`
   * Haz clic en **Add Ingress Rules**.

---

## 💻 Fase 5: Conexión SSH y Configuración Inicial del Sistema Operativo

Conéctate al servidor desde la terminal de tu ordenador personal mediante el archivo de clave privada descargada.

### Paso 1: Configurar permisos de la clave (Sólo para Mac / Linux)
Si utilizas un sistema basado en Unix, el protocolo SSH exige restringir los permisos del archivo de clave privada antes de dejarte conectar:
```bash
chmod 400 /ruta/hacia/tu/archivo_de_clave_privada.key
```

### Paso 2: Conexión al Servidor
Utiliza el comando SSH indicando el archivo de clave, el usuario por defecto de Ubuntu y tu IP pública asignada:
```bash
ssh -i /ruta/hacia/tu/archivo_de_clave_privada.key ubuntu@TU_IP_PUBLICA
```

### Paso 3: Actualizar el Sistema e Instalar Nginx y UFW
Una vez dentro de la terminal de tu VPS, actualiza la lista de repositorios locales, instala el servidor web Nginx y el cortafuegos interno de Ubuntu (UFW) de forma directa:
```bash
# Actualizar repositorios e índices de paquetes de Ubuntu
sudo apt update && sudo apt upgrade -y

# Instalar el servidor web Nginx y el cortafuegos UFW
sudo apt install ufw nginx -y
```

### Paso 4: Configuración del Firewall de Ubuntu (UFW)
Asegura los accesos internos permitiendo expresamente el puerto de conexión actual para evitar quedarte fuera de la máquina, y abre los puertos web:
```bash
# 1. PERMITIR ACCESO SSH (CRUCIAL para no perder la conexión)
sudo ufw allow OpenSSH

# 2. Permitir el tráfico web completo (HTTP puerto 80 y HTTPS puerto 443)
sudo ufw allow 'Nginx Full'

# 3. Habilitar el cortafuegos de Ubuntu de manera forzada
sudo ufw --force enable

# 4. Verificar el estado del Firewall
sudo ufw status verbose
```

### Paso 5: Levantar y Habilitar el Servicio Web
```bash
# Iniciar el servicio de Nginx
sudo systemctl start nginx

# Configurar el arranque automático de Nginx con el inicio del servidor
sudo systemctl enable nginx

# Comprobar que Nginx se encuentra en ejecución activa
sudo systemctl status nginx
```

---

## 🛡️ Fase 6: Desbloqueo del Firewall Nativo de Oracle en Ubuntu

> [!WARNING]
> En este punto, si intentas acceder a `http://TU_IP_PUBLICA` en tu navegador, se quedará cargando indefinidamente.
> Esto se debe a un bloqueo interno del sistema operativo. Las imágenes oficiales de Ubuntu provistas por Oracle Cloud traen preconfigurado su propio cortafuegos interno basado en reglas de `iptables` que rechaza activamente el tráfico entrante en los puertos 80 y 443, prevaleciendo sobre el cortafuegos UFW.

Sigue estos comandos para solucionarlo de forma permanente:

### 1. Listar las reglas con su número de línea correspondiente
Inspecciona la configuración actual de iptables para ver la posición exacta del bloqueo:
```bash
sudo iptables -L INPUT -n -v --line-numbers
```
*En la consola verás una regla con la directiva `REJECT` que rechaza el tráfico con el mensaje `reject-with icmp-host-prohibited` (suele estar en la línea 5 o 6).*

### 2. Eliminar la regla de rechazo de forma permanente
Puedes eliminar la regla problemática de forma directa identificando su coincidencia sintáctica con el siguiente comando seguro (válido para cualquier número de línea):
```bash
sudo iptables -D INPUT -j REJECT --reject-with icmp-host-prohibited
```
*O si prefieres hacerlo por su número de línea (por ejemplo, si fuera la línea 5):*
```bash
sudo iptables -D INPUT 5
```

### 3. Persistencia de las nuevas reglas
Para asegurar que este cambio se guarde y las reglas de `iptables` modificadas no se vuelvan a cargar de forma automática tras un reinicio de la máquina, instala y configura el paquete de persistencia de red:
```bash
# Instalar herramienta de persistencia de iptables
sudo apt install iptables-persistent -y

# Guardar las reglas actuales (sin el bloqueo de rechazo) en el almacenamiento interno
sudo netfilter-persistent save
```

¡Listo! Si ahora introduces tu `TU_IP_PUBLICA` en cualquier navegador web, verás de inmediato la pantalla de bienvenida de Nginx funcionando correctamente en tu VPS Always Free de alto rendimiento.

---

<p align="center">Creado con ❤️ para la comunidad de desarrolladores • 2026</p>
