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

- 🚀 **Arranque automático:** el servidor Vault se inicia y queda operativo.
- 🔓 **Almacén desbloqueado:** se inicializa automáticamente y queda listo para almacenar secretos.
- 🔑 **Token de administración:** se genera un *Root Token* con permisos completos.
- 🧠 **Almacenamiento temporal:** los secretos se guardan en memoria y desaparecen al detener el servidor.
- 📢 **Comunicaciones sin cifrar:** se utiliza HTTP, sin protección TLS, adecuado únicamente para un entorno de laboratorio.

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


## 3. Guardar nuestro primer secreto y recuperarlo

Ya tenemos el servidor Vault funcionando y nos hemos autenticado mediante el **Root Token**. Ahora vamos a realizar nuestra primera operación: almacenar unas credenciales y recuperarlas posteriormente.

### 3.1. Motores de secretos (Secrets Engines)

Vault utiliza unos componentes llamados **Secrets Engines (motores de secretos)** para almacenar, generar o gestionar información sensible.

Existen diferentes motores según el tipo de secreto que necesitemos gestionar. Por ejemplo:

- **KV (Key-Value):** permite almacenar contraseñas, tokens y otros datos mediante pares clave-valor.
- **Database:** permite generar credenciales temporales para acceder a bases de datos.
- **PKI:** permite emitir y gestionar certificados digitales.

En este laboratorio utilizaremos el motor **KV**, uno de los más sencillos para comenzar.

!!! question "¿Qué es un par clave-valor?"
    Es una forma de organizar información en la que cada dato tiene un nombre (clave) y un contenido (valor).

    Por ejemplo, `usuario=admin` y `password=Prueba1234` son dos pares clave-valor.

### 3.2. Guardar nuestro primer secreto

En modo desarrollo, Vault dispone de un motor KV previamente habilitado en la ruta `secret/`.

Vamos a almacenar unas credenciales ficticias para un servidor.

Desde la terminal donde tenemos configurado el cliente CLI, ejecutamos:

```bash
vault kv put -mount=secret mi-servidor usuario=admin password=Prueba1234
```

Analicemos el comando:

- `vault kv put`: almacena un secreto mediante el motor KV.
- `-mount=secret`: indica el punto de montaje del motor de secretos.
- `mi-servidor`: identifica el secreto que vamos a almacenar.
- `usuario=admin`: primer par clave-valor.
- `password=Prueba1234`: segundo par clave-valor.

Si todo funciona correctamente, Vault mostrará una confirmación indicando que el secreto se ha almacenado.

Entre la información devuelta encontraremos:

```text
====== Secret Path ======
secret/data/mi-servidor

======= Metadata =======
Key                Value
---                -----
created_time       ...
version            1
```

El valor `version: 1` indica que acabamos de crear la primera versión de nuestro secreto.

!!! warning "Seguridad"
    Hemos utilizado una contraseña ficticia porque, al escribirla directamente en el comando, quedará registrada en el historial de Bash.

    **Nunca debemos introducir contraseñas reales directamente en comandos que puedan quedar registrados en el historial.**

### 3.3. Comprender las rutas de Vault

Observa que Vault ha almacenado nuestro secreto en:

`secret/data/mi-servidor`

Esta ruta tiene tres componentes:

| Elemento | Significado |
|---|---|
| `secret/` | Punto de montaje del motor KV. |
| `data/` | Ruta interna de la API utilizada por KV versión 2. |
| `mi-servidor` | Nombre que hemos elegido para nuestro secreto. |

Estamos utilizando **KV versión 2 (KV v2)**, que permite mantener diferentes versiones de un mismo secreto.

!!! tip "Importante"
    Cuando utilizamos los comandos `vault kv`, no necesitamos escribir `data/`, porque la CLI construye automáticamente la ruta correspondiente.

    Esta distinción será importante cuando trabajemos con las políticas de acceso.

### 3.4. Recuperar nuestro secreto

Ahora vamos a consultar las credenciales que acabamos de almacenar.

Ejecutamos:

```bash
vault kv get -mount=secret mi-servidor
```

Vault devolverá la información almacenada, incluyendo los datos del secreto:

```text
======= Data =======
Key         Value
---         -----
usuario     admin
password    Prueba1234
```

Analicemos el comando:

- `vault kv get`: recupera un secreto almacenado.
- `-mount=secret`: indica el motor de secretos.
- `mi-servidor`: identifica el secreto que queremos consultar.

!!! tip "¿Qué acabamos de hacer?"
    Hemos completado nuestro primer ciclo de gestión de secretos:

    1. Almacenamos unas credenciales en Vault.
    2. Vault las guardó mediante el motor KV.
    3. Recuperamos las credenciales utilizando la CLI.

    Además, no hemos tenido que introducir nuevamente el Root Token, porque el cliente conserva nuestra autenticación.

!!! success "Comprobación"
    Si hemos conseguido recuperar correctamente el usuario y la contraseña, hemos completado nuestro primer ejercicio de almacenamiento y recuperación de secretos con HashiCorp Vault.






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