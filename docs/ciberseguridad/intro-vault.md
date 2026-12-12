---
title: "Laboratorio: Introducción a la gestión de secretos con HashiCorp Vault"
tags:
  - autenticación
  - secretos
  - credenciales
  - vault
  - hashicorp
  - ubuntu
level: intermedio
---

# Laboratorio: Introducción a la gestión de secretos con HashiCorp Vault


**El problema: ¿dónde guardamos nuestras credenciales?**

En la administración de sistemas utilizamos constantemente información sensible: contraseñas, claves SSH, tokens de autenticación, claves de API, etc.

Tradicionalmente, estos secretos se almacenan en archivos de configuración, scripts o incluso directamente en el código de las aplicaciones, lo que supone un riesgo de seguridad si alguien consigue acceder a ellos.

Además, surgen otros desafíos: controlar quién puede acceder a cada secreto, distribuir las credenciales de forma segura, renovarlas periódicamente y auditar su uso.

Para resolver estos problemas existen herramientas especializadas conocidas como gestores de secretos.


!!! question "¿Qué es un gestor de secretos?"
    Un gestor de secretos (Secrets Manager) es una herramienta diseñada para almacenar, proteger y gestionar de forma centralizada información sensible utilizada por usuarios, aplicaciones y servicios.
    En lugar de guardar las credenciales directamente en nuestras aplicaciones, estas pueden solicitarlas al gestor de secretos cuando las necesitan

!!! notica "¿Qué es Vault? ¿Para qué sirve?"
    _HashiCorp Vault_ es una herramienta de gestión de secretos que permite almacenar, proteger y controlar el acceso a información sensible, como contraseñas, claves de API, tokens y certificados.

!!! success "Objetivo"
    Aprender a almacenar secretos, recuperarlos y controlar quién puede acceder a ellos.

## 1. Instalar HashiCorp Vault en Ubuntu Server

Antes de nada, actualizamos dependencias e instalamos binarios necesarios:

``` bash
sudo apt update
sudo apt install -y wget gpg 
``` 
Vault no se instala desde los repositorios habituales de Ubuntu. Utilizaremos el repositorio oficial de HashiCorp.

Primero descargamos su clave (pública) de firma:

``` bash
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
```

!!! tip "¿Qué acabamos de hacer?"
    Hemos incorporado la clave pública que permitirá a APT verificar la firma de los paquetes publicados por HashiCorp.
    Es una buena oportunidad para recordar la utilidad de la criptografía asimétrica.

Una vez incorporada la clave pública, añadimos el repositorio de HashiCorp a las fuentes de software de Ubuntu.

``` bash
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(. /etc/os-release && echo $VERSION_CODENAME) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
``` 

!!! tip "¿Qué acabamos de hacer?"
    Hemos indicado a APT dónde encontrar los paquetes de HashiCorp y qué clave pública debe utilizar para verificar sus firmas.

Actualizamos el índice de paquetes e instalamos la edición Community de Vault:

``` bash
sudo apt update
sudo apt install -y vault
```

Comprobamos que Vault está instalado correctamente:

``` bash 
vault version
```

## 2. Arrancar Vault y comprobar su funcionamiento

### 2.1 Conceptos previos

Tres conceptos antes de empezar a gestionar secretos:

- **Servidor Vault**: es el proceso que gestiona los secretos, las autenticaciones y los permisos.
- **Cliente CLI**: es la herramienta vault que utilizaremos desde la terminal para comunicarnos con el servidor.
- **Modo desarrollo (dev)**: permite experimentar con Vault sin realizar una configuración inicial compleja.

!!! question "¿Por qué utilizamos Vault en modo desarrollo (dev)?"
    Porque nos permite empezar a trabajar sin tener que configurar previamente toda la infraestructura de seguridad que necesita Vault en **producción**, entre otras cuestiones necesitariamos un **certificado TSL**.
 
También introduciremos tres cuestiones fundamentales:

- Estado del servidor
- Token de administración
- Estado de sellado (sealed/unsealed).

### 2.2 Arrancar Vault en modo desarrollo

Vault dispone de un modo desarrollo (dev), especialmente diseñado para realizar pruebas y aprender su funcionamiento.
En este modo:

- El servidor se inicia automáticamente.
- El almacén de secretos se inicializa y queda desbloqueado.
- Se genera un token de administración con permisos completos.
- Los secretos se almacenan en memoria y se pierden al detener el servidor.
- Las comunicaciones locales utilizan HTTP, sin cifrado TLS.

Arrancamos Vault ejecutando:

``` bash
vault server -dev
``` 

El servidor mostrará información sobre su configuración y funcionamiento. Entre los datos más importantes encontraremos:

- `API Address`: dirección donde escucha el servidor (http://127.0.0.1:8200).
- `Unseal Key`: clave que permitiría desbloquear el almacén.
- `Root Token`: token de administración con permisos completos.

!!! warning "Seguridad"
    El modo desarrollo es inseguro y nunca debe utilizarse en producción. El Root Token proporciona acceso administrativo completo y debe protegerse como cualquier otra credencial crítica.

**No cierres esta terminal**. El servidor permanecerá ejecutándose en primer plano mientras realizamos el laboratorio.

### 2.3 Configurar el cliente CLI

Abrimos una segunda terminal en nuestro Ubuntu Server.

Antes de comunicarnos con Vault, indicamos al cliente CLI dónde se encuentra el servidor:

```bash
export VAULT_ADDR='http://127.0.0.1:8200'
```

La variable de entorno `VAULT_ADDR` contiene la dirección del servidor Vault.

!!! tip "¿Qué acabamos de hacer?"
    Hemos configurado el cliente para que envíe sus peticiones al servidor Vault que está ejecutándose en nuestra propia máquina.

### 2.4. Comprobar el estado del servidor

Ejecutamos:

```bash
vault status
```

Obtendremos una salida similar a esta:

```text
Key             Value
---             -----
Seal Type       shamir
Initialized     true
Sealed          false
Total Shares    1
Threshold       1
Version         ...
Storage Type    inmem
```

Nos interesan especialmente estos valores:

| Parámetro | Significado |
|---|---|
| `Initialized: true` | El almacén de Vault ha sido inicializado. |
| `Sealed: false` | El almacén está desbloqueado y puede operar. |
| `Storage Type: inmem` | Los secretos se almacenan en memoria RAM. |
| `Seal Type: shamir` | Mecanismo utilizado para proteger y desbloquear la clave de cifrado de Vault. |

**¿Qué significa que Vault esté sellado (`sealed`)?**

Vault protege sus datos mediante cifrado. Cuando se encuentra sellado, no dispone de acceso a las claves necesarias para operar con los secretos almacenados.

- **Sealed = true:** Vault está bloqueado y no puede atender las operaciones habituales sobre secretos.
- **Sealed = false:** Vault está desbloqueado y puede atender las peticiones de los clientes, siempre que estén autorizados.

En modo desarrollo, Vault arranca automáticamente inicializado y desbloqueado.

### 2.5. Autenticarnos mediante el Root Token

Para realizar operaciones sobre Vault necesitamos autenticarnos.

El **Root Token** es una credencial administrativa que proporciona permisos completos sobre Vault.

En la primera terminal, donde arrancamos el servidor, encontraremos el token generado automáticamente.

Desde la segunda terminal ejecutamos:

```bash
vault login
```

Vault solicitará el token:

```text
Token (will be hidden):
```

Introducimos el Root Token obtenido anteriormente.

Si la autenticación es correcta, Vault confirmará que hemos iniciado sesión.

!!! tip "¿Qué acabamos de hacer?"
    Nos hemos autenticado ante Vault utilizando un token de acceso. A partir de este momento, el cliente CLI podrá realizar las operaciones autorizadas por ese token.

!!! warning "Importante"
    El Root Token tiene privilegios completos. En un entorno de producción debe evitarse su utilización para operaciones habituales. Más adelante aprenderemos a crear políticas que limiten los permisos de acceso.

## 3. Guardar nuestro primer secreto y recuperarlo

Secrets Engines, secretos y rutas

## 4. Crear varios secretos y modificarlos

Motor KV, organización y versionado

## 5. Autenticarnos en Vault

Autenticación, tokens e identidad

## 6. Crear políticas de acceso

Policies, permisos y mínimo privilegio

## 7. Crear dos usuarios con permisos diferentes

Método de autenticación Userpass

## 8. Comprobar qué puede hacer cada usuario

Autenticación frente a autorización

## 9. Realizar un pequeño reto final

Aplicación práctica de lo aprendido


---

## 📜 Créditos y Licencia

* **Validación del Material:** Contenidos y prácticas validados por **Paco Cuadrado `fcuadradoa01@educantabria.es`**.
* **Licencia:** Licencia Creative Commons Atribución 4.0 Internacional ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es)).
!!! note "CC BY 4.0"
    *Se permite compartir, copiar, redistribuir, adaptar y transformar este material para cualquier propósito (incluso comercial), siempre que se reconozca y mencione adecuadamente la autoría original.*