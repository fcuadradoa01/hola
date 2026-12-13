# 🛡️ Laboratorio MikroTik RouterOS 7
## De cero a una infraestructura de red segura

**12 horas · 4 sesiones · Equipamiento real**

¿Serías capaz de configurar una red desde cero y después protegerla frente a accesos no autorizados?

En este laboratorio trabajarás con **routers MikroTik RouterOS 7, switches y dispositivos WiFi** para desplegar una infraestructura de red funcional y aplicar técnicas de **hardening, segmentación y seguridad perimetral**.

Partiremos de un router recién reseteado, sin configuración previa. A partir de ahí, tendrás que superar los siguientes desafíos:

- 🔓 Tomar el control del router y acceder a su administración.
- 🔌 Configurar las interfaces y organizar las redes LAN, WLAN y WAN.
- 🌐 Proporcionar conectividad a los equipos cableados e inalámbricos.
- 🛡️ Securizar la infraestructura aplicando técnicas de hardening, segmentación y firewall.

!!! tip "Nuestra misión"
    **Primero conseguiremos que la red funcione. Después aprenderemos a protegerla.**

---

## 🌐 Nuestro escenario de trabajo

Disponemos de un router MikroTik conectado a la red del centro educativo, que nos proporcionará acceso a Internet.

Configuraremos dos redes internas independientes:

| Red | Direccionamiento | Gateway | Función |
|---|---|---|---|
| 🌍 WAN | DHCP del centro (/21) | Automático | Acceso a Internet |
| 💻 LAN | `192.168.100.0/24` | `192.168.100.254` | Red cableada |
| 📶 WLAN | `192.168.200.0/24` | `192.168.200.254` | Red inalámbrica |

Los clientes de ambas redes recibirán automáticamente su configuración IP mediante DHCP y utilizarán los servidores DNS `8.8.8.8` y `1.1.1.1`.

---

## 🔧 Sesión 1. Tomando el control de MikroTik

**Duración: 3 horas**

!!! abstract "Objetivo"
    Acceder a un router MikroTik sin configuración previa, identificar sus interfaces y preparar la infraestructura de red.

| Actividad | ¿Qué vamos a aprender? | Tiempo |
|---|---|---:|
| **1.1. Conociendo MikroTik** | RouterOS 7, interfaces físicas y herramientas de administración. | 15 min |
| **1.2. Primer contacto** | Acceder al router mediante WinBox y WebFig. | 30 min |
| **1.3. Explorando el router** | Identificar interfaces Ethernet e inalámbricas y comprobar su estado. | 20 min |
| **1.4. Construyendo nuestros bridges** | Crear `bridge-LAN` y `bridge-WLAN` para organizar las interfaces. | 45 min |
| **1.5. Direccionamiento IP** | Configurar las direcciones IP de las redes LAN y WLAN. | 30 min |
| **1.6. Conectando con el exterior** | Configurar el DHCP Client de la WAN para obtener conectividad desde la red del centro. | 25 min |
| **1.7. Comprobaciones** | Verificar la configuración y diagnosticar posibles problemas. | 15 min |
| | **TOTAL** | **180 min** |

!!! success "Misión completada"
    Has tomado el control de un router MikroTik, organizado sus interfaces y configurado el direccionamiento de las redes.

---

## 📡 Sesión 2. ¡Conectividad para todos!

**Duración: 3 horas**

!!! abstract "Objetivo"
    Conseguir que los equipos conectados por cable y WiFi obtengan automáticamente su configuración IP y puedan acceder a Internet.

| Actividad | ¿Qué vamos a aprender? | Tiempo |
|---|---|---:|
| **2.1. Nuestra propia red WiFi** | Configurar SSID, contraseña y seguridad inalámbrica. | 40 min |
| **2.2. DHCP para la LAN** | Crear un servidor DHCP para los equipos cableados. | 35 min |
| **2.3. DHCP para la WLAN** | Crear un segundo servidor DHCP para los dispositivos inalámbricos. | 30 min |
| **2.4. Salida a Internet con NAT** | Configurar `srcnat` y `masquerade` para proporcionar acceso a Internet. | 40 min |
| **2.5. ¿Todo funciona?** | Comprobar conectividad, resolución DNS y acceso a Internet desde ambas redes. | 35 min |
| | **TOTAL** | **180 min** |

!!! success "Misión completada"
    ¡Nuestra infraestructura está operativa! Los dispositivos cableados e inalámbricos reciben automáticamente su configuración de red y pueden acceder a Internet.

!!! question "Pero... ¿es segura nuestra red?"
    Hemos conseguido que todo funcione, pero todavía no hemos establecido las medidas de seguridad necesarias.

    **Que una red funcione no significa que sea segura.**

---

## 🔐 Sesión 3. Hardening: protegiendo nuestro router

**Duración: 3 horas**

!!! abstract "Objetivo"
    Reducir la superficie de ataque del router y proteger sus mecanismos de administración frente a accesos no autorizados.

| Actividad | ¿Qué vamos a aprender? | Tiempo |
|---|---|---:|
| **3.1. ¿Qué es el hardening?** | Superficie de ataque, amenazas y principio de mínimo privilegio. | 20 min |
| **3.2. Control de usuarios** | Gestionar cuentas, contraseñas, grupos y permisos. | 35 min |
| **3.3. Menos servicios, menos riesgos** | Identificar y desactivar servicios innecesarios. | 30 min |
| **3.4. Administración segura** | Restringir el acceso mediante WinBox, SSH y WebFig. | 35 min |
| **3.5. Protegiendo el router con firewall** | Comprender la cadena `input` y crear reglas de protección. | 45 min |
| **3.6. Verificando el bastionado** | Comprobar qué servicios y accesos siguen disponibles. | 15 min |
| | **TOTAL** | **180 min** |

!!! success "Misión completada"
    Hemos reducido la superficie de ataque del MikroTik y protegido su administración.

!!! warning "Recuerda"
    No basta con proteger los equipos conectados a una red. **El propio router también puede convertirse en un objetivo de ataque.**

---

## 🛡️ Sesión 4. Firewall, segmentación y auditoría

**Duración: 3 horas**

!!! abstract "Objetivo"
    Controlar las comunicaciones entre las redes LAN, WLAN y WAN, aplicando el principio de mínimo privilegio y verificando las medidas de seguridad.

| Actividad | ¿Qué vamos a aprender? | Tiempo |
|---|---|---:|
| **4.1. Segmentación de redes** | Comprender por qué debemos separar redes y limitar sus comunicaciones. | 20 min |
| **4.2. Controlando el tráfico** | Comprender la cadena `forward` y configurar reglas de filtrado. | 40 min |
| **4.3. Aislando nuestras redes** | Impedir comunicaciones no autorizadas entre LAN y WLAN. | 40 min |
| **4.4. Publicación segura de servicios** | Comprender `dstnat` y controlar el acceso a servicios internos. | 30 min |
| **4.5. Auditoría de seguridad** | Verificar reglas, comprobar accesos y detectar posibles errores de configuración. | 30 min |
| **4.6. Reto final** | Resolver un pequeño escenario de seguridad de forma autónoma. | 20 min |
| | **TOTAL** | **180 min** |

!!! success "Misión completada"
    ¡Infraestructura securizada! Hemos configurado reglas de firewall para controlar las comunicaciones y comprobado que las restricciones funcionan correctamente.

---

## 🏆 ¿Qué habrás conseguido al finalizar?

Al completar las cuatro sesiones serás capaz de:

- ✅ Administrar un router MikroTik mediante WinBox y WebFig.
- ✅ Configurar interfaces, bridges y direccionamiento IP.
- ✅ Desplegar redes cableadas e inalámbricas independientes.
- ✅ Configurar servicios DHCP y NAT.
- ✅ Proporcionar conectividad a Internet.
- ✅ Aplicar técnicas de hardening sobre RouterOS.
- ✅ Proteger la administración del router.
- ✅ Configurar reglas de firewall con `input` y `forward`.
- ✅ Segmentar redes y controlar las comunicaciones.
- ✅ Realizar comprobaciones básicas de seguridad.

!!! quote "La idea que debes llevarte"
    **En redes, conseguir conectividad es solo el principio. El verdadero reto consiste en proporcionar los servicios necesarios sin comprometer la seguridad de la infraestructura.**