---
title: "Validación y Autenticidad de Certificados Digitales Web (X.509 y TLS)"
tags:
  - autenticación
  - TSL
  - credenciales
  - X.509
  - web
  - PKI
  - Let's-encript
level: intermedio
---

# Validación y Autenticidad de Certificados Digitales Web (X.509 y TLS)

## 1. Introducción: ¿Qué problema resuelven los certificados web?

Cuando un cliente se conecta a un servidor mediante **HTTPS**, necesita garantizar **tres pilares básicos** antes de intercambiar información sensible:

1. **Confidencialidad:** Que terceros no puedan leer los datos en tránsito (resuelto mediante el cifrado simétrico negociado durante el TLS Handshake).

2. **Integridad:** Que los datos no puedan ser alterados ni manipulados en tránsito sin ser detectado (resuelto mediante códigos de autenticación de mensajes, como HMAC, o cifrados autenticados como AEAD/GCM negociados en el TLS Handshake).

3. **Autenticidad:** Tener la certeza de que el servidor es realmente quien dice ser y no un atacante realizando un ataque *Man-in-the-Middle* (MitM). Este pilar se garantiza mediante los **certificados digitales X.509** y la **Infraestructura de Clave Pública (PKI)**.

!!! info "TLS (Transport Layer Security)"
    Es el protocolo de comunicación segura (sucesor del antiguo SSL). Su trabajo es crear un "túnel cifrado" entre el cliente (navegador) y el servidor para que nadie pueda espiar ni modificar los datos que viajan por la red.
    - Analogía: Es el furgón blindado que transporta la información de forma segura.

!!! info "X.509"
    Es el estándar internacional que define el formato de los certificados digitales. No cifra el tráfico; su función es acreditar la identidad del servidor vinculando su dominio con su clave pública mediante la firma de una Autoridad Certificadora (CA).
    - Analogía: Es el DNI o pasaporte del conductor del furgón, que demuestra que pertenece a la empresa legítima antes de entregarle el paquete.

---

## 2. Anatomía de un Certificado Digital X.509 (v3)

Un certificado digital es un documento electrónico firmado criptográficamente que vincula una **identidad** (normalmente un nombre de dominio) con una **clave pública**.

### Campos principales de un certificado

| Campo | Descripción técnica | Relevancia en auditoría |
| :--- | :--- | :--- |
| **Version** | Versión del estándar X.509 (actualmente **v3**). | Permite el uso de extensiones modernas como *SAN*. |
| **Serial Number** | Número de serie único asignado por la Autoridad Certificadora (CA). | Permite identificar el certificado en listas de revocación. |
| **Signature Algorithm** | Algoritmo usado por la CA para firmar el certificado (ej. `sha256WithRSAEncryption`, `ecdsa-with-SHA256`). | Algoritmos como **MD5** o **SHA-1** están obsoletos y se consideran inseguros. |
| **Issuer (Emisor)** | Entidad que ha verificado y firmado el certificado (ej. `O = Let's Encrypt, CN = R10`). | Indica quién avala la identidad del servidor. |
| **Validity (Validez)** | Periodo exacto de vigencia definido por `Not Before` y `Not After`. | Fuera de estas fechas exactas (UTC), el certificado es inválido. |
| **Subject (Sujeto)** | Datos del titular del certificado. Incluye el *Common Name (CN)*. | Hoy en día el *CN* es secundario frente a la extensión *SAN*. |
| **Public Key Info** | Clave pública del servidor y su algoritmo (ej. RSA 2048/4096 bits o ECC P-256). | Claves RSA inferiores a 2048 bits se consideran débiles. |

### Extensiones críticas (X.509 v3)

* **Subject Alternative Name (SAN):** Lista real de dominios, subdominios o direcciones IP para los que el certificado es válido (ej. `DNS:miweb.duckdns.org`). **Nota importante:** Los navegadores modernos ignoran el *Common Name (CN)* si el dominio no figura explícitamente en el campo *SAN*.
* **Key Usage / Extended Key Usage:** Restringe el propósito criptográfico del certificado (por ejemplo, *TLS Web Server Authentication*, impidiendo que un certificado de cliente se use como servidor).
* **CRL Distribution Points / Authority Information Access (OCSP):** Direcciones URL donde el cliente puede consultar en tiempo real si el certificado ha sido revocado antes de su fecha de caducidad.


### Estructura en Árbol de un Certificado X.509 (v3)

```text
Certificado Digital X.509 (v3)
├── Version (v3)
├── Serial Number (Número de serie único)
├── Signature Algorithm (ej. sha256WithRSAEncryption, ecdsa-with-SHA256)
├── Issuer / Emisor (ej. O = Let's Encrypt, CN = R10)
├── Validity / Validez
│   ├── Not Before (UTC)
│   └── Not After (UTC)
├── Subject / Sujeto
│   └── Common Name (CN)
├── Public Key Info (Algoritmo y clave pública: RSA 2048/4096 bits, ECC P-256)
└── Extensiones críticas (v3)
    ├── Subject Alternative Name (SAN) (ej. DNS:miweb.duckdns.org)
    ├── Key Usage / Extended Key Usage (ej. TLS Web Server Authentication)
    └── Revocación
        ├── CRL Distribution Points (URLs)
        └── Authority Information Access (OCSP)
```

---

## 3. La Cadena de Confianza (*Chain of Trust*)

Un sistema operativo o navegador no conoce a todos los servidores de Internet, pero incorpora un almacén local llamado **Trust Store** con un conjunto reducido de **Autoridades Certificadoras Raíz (Root CAs)** en las que confía por defecto.

Para proteger la clave privada de la *Root CA*, la PKI se estructura en tres niveles jerárquicos:

```text
[ Root CA (Raíz) ]  <-- Autofirmada. Guardada offline. Instalada en el Trust Store del SO/Navegador.
       │
       ▼ (firma a)
[ Intermediate CA ] <-- Opera online emitiendo certificados (ej. Let's Encrypt R10 / E5).
       │
       ▼ (firma a)
[ Leaf Certificate ] <-- Certificado final de nuestro servidor web (ej. instancia EC2).
```

> **Buena práctica de administración:** El servidor web (Nginx/Apache) debe entregar siempre su propio certificado **concatenado con el de la CA intermedia** (`fullchain.pem`). Si solo entrega el certificado final (*Leaf*), los clientes que no tengan cacheada la intermedia fallarán por **cadena incompleta**.

---

## 4. Despliegue en AWS EC2 con Let's Encrypt y Protocolo ACME

Para desplegar un servicio web con un certificado público legítimo en una instancia **AWS EC2**, utilizamos **Let's Encrypt** y el cliente **Certbot**.

* **Let's Encrypt:** Autoridad Certificadora pública, gratuita y automatizada. Sus certificados tienen una validez máxima de **90 días** para fomentar la renovación automática y minimizar el impacto ante el compromiso de claves privadas.
* **Protocolo ACME (*Automatic Certificate Management Environment*):** Protocolo estandarizado que permite a un servidor demostrar de forma automatizada que controla un dominio sin intervención humana.

### Funcionamiento del reto HTTP-01 en EC2

```text
  Instancia AWS EC2 (Certbot)                 Servidores Let's Encrypt
  ───────────────────────────                 ────────────────────────
              │                                          │
              │ 1. Solicita certificado para dominio     │
              ├─────────────────────────────────────────►│
              │                                          │
              │ 2. Envía token de reto (HTTP-01)         │
              │◄─────────────────────────────────────────┤
              │                                          │
 [Publica token en puerto 80]                            │
              │                                          │
              │ 3. Petición HTTP GET /.well-known/...    │
              │◄─────────────────────────────────────────┤
              │                                          │
              │ 4. Token verificado -> Emite certificado │
              │◄─────────────────────────────────────────┤
```

* **Certificate Transparency (CT):** Todos los certificados emitidos por CAs públicas se registran en logs públicos auditables (como [crt.sh](https://crt.sh)). Esto permite a los administradores detectar si alguien ha emitido un certificado no autorizado para su dominio.

---

## 5. Proceso de Validación del Cliente (CE 3.c)

Cuando un cliente (navegador, `curl` o `openssl s_client`) recibe un certificado durante el *TLS Handshake*, ejecuta **5 verificaciones obligatorias** antes de establecer la conexión segura:

1. **Integridad criptográfica:** Comprueba la firma digital del certificado usando la clave pública de la CA intermedia, y la de esta con la de la CA raíz.
2. **Ancla de confianza:** Verifica que la *Root CA* que encabeza la cadena existe en su *Trust Store* local (en Linux, habitualmente en `/etc/ssl/certs`).
3. **Vigencia temporal:** Comprueba que la fecha y hora actual del cliente se encuentra dentro del rango `[Not Before, Not After]`.
4. **Identidad (*Hostname Verification*):** Verifica que el nombre de dominio solicitado coincide con alguna entrada del campo **SAN**.
5. **Estado de revocación:** Consulta mediante **OCSP** o listas **CRL** que el número de serie del certificado no haya sido anulado prematuramente.

---

## 6. Taxonomía de Certificados Inválidos (CE 3.d)

Si cualquiera de las 5 comprobaciones anteriores falla, el cliente aborta la conexión o muestra una advertencia crítica de seguridad.

| Tipo de fallo | Causa técnica | Impacto en seguridad |
| :--- | :--- | :--- |
| **Caducado (*Expired*)** | La fecha actual supera el valor `Not After`. | No se puede garantizar que el titular siga controlando el dominio o manteniendo el servidor. |
| **Autofirmado (*Self-Signed*)** | El campo `Issuer` y `Subject` son idénticos; no está firmado por ninguna CA. | Cualquier atacante puede generar un certificado idéntico para suplantar al servidor (MitM). |
| **CA no confiable (*Untrusted Root*)** | Firmado por una CA privada o desconocida que no figura en el *Trust Store* del cliente. | El cliente no puede verificar la legitimidad de la entidad emisora. |
| **Discrepancia de dominio (*SAN Mismatch*)** | Certificado válido emitido para `dominio-a.com`, pero servido en `dominio-b.com`. | Posible intento de suplantación de identidad o error de configuración de *VirtualHosts*. |
| **Revocado (*Revoked*)** | La CA ha invalidado el certificado antes de su caducidad (ej. robo de clave privada). | Un atacante podría estar utilizando la clave privada comprometida. |
| **Cadena incompleta (*Incomplete Chain*)** | El servidor envía únicamente su certificado (*Leaf*) y omite el de la *Intermediate CA*. | El cliente no puede enlazar el certificado del servidor con la *Root CA* de su almacén. |
| **Criptografía débil** | Uso de algoritmos rotos (SHA-1) o claves cortas (RSA < 2048 bits). | Riesgo de falsificación de firmas mediante ataques de colisión criptográfica. |

---

## 7. Chuleta de Comandos de Auditoría (CLI)

Comandos esenciales que utilizaremos en el laboratorio para inspeccionar y diagnosticar certificados desde terminal:

```bash
# 1. Conectar a un servicio web y mostrar toda la cadena de certificados
openssl s_client -connect ejemplo.com:443 -servername ejemplo.com -showcerts

# 2. Extraer y leer en texto plano los campos de un certificado (fechas, SAN, emisor)
echo | openssl s_client -connect ejemplo.com:443 -servername ejemplo.com 2>/dev/null | openssl x509 -noout -text

# 3. Comprobar únicamente las fechas de validez (Not Before / Not After)
echo | openssl s_client -connect ejemplo.com:443 -servername ejemplo.com 2>/dev/null | openssl x509 -noout -dates

4. Verificar la conexión HTTPS y el proceso TLS con curl en modo verbose
curl -vI https://ejemplo.com

5. Escanear el certificado y los cifrados soportados con Nmap
nmap -p 443 --script ssl-cert,ssl-enum-ciphers ejemplo.com
```

---

## 📜 Créditos y Licencia

* **Validación del Material:** Contenidos y prácticas validados por **Paco Cuadrado `fcuadradoa01@educantabria.es`**.
* **Licencia:** Licencia Creative Commons Atribución 4.0 Internacional ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es)).
!!! note "CC BY 4.0"
    *Se permite compartir, copiar, redistribuir, adaptar y transformar este material para cualquier propósito (incluso comercial), siempre que se reconozca y mencione adecuadamente la autoría original.*