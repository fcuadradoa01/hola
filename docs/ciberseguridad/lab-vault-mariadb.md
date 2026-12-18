---
title: "Laboratorio: Introducción a la gestión de secretos con HashiCorp Vault"
tags:
  - autenticación
  - secretos
  - credenciales
  - vault
  - hashicorp
  - linux
  - mariadb
  - scripting
level: intermedio
---

# Guía de Laboratorio: HashiCorp Vault (KV v2) y MariaDB en AWS EC2

Esta guía describe los pasos prácticos para desplegar un entorno educativo todo-en-uno en una instancia **AWS EC2 (Ubuntu Server)** con **MariaDB** y **HashiCorp Vault** en modo `-dev`, almacenar credenciales usando el motor **KV v2** y acceder a ellas tanto desde la terminal como desde la interfaz web.

!!! info "**Nota educativa:**"
    En este laboratorio se utiliza el modo `-dev` de Vault y un token *root* predefinido (`token-clase-lab`) para simplificar la práctica en el aula. Estos ajustes no deben utilizarse en entornos de producción.

---

## Requisitos previos

* Una máquina con **Ubuntu Server** (para el laborotario nosotros utilizaremos **AWS EC2**),
* Acceso por SSH a la instancia.
* **MariaDB** y **HashiCorp Vault** instalados en la instancia.

---

## Paso 1: Configurar la base de datos y el usuario de prueba en MariaDB

1. Accede a la consola administrativa de MariaDB utilizando el usuario del sistema mediante `sudo`:
   ```bash
   sudo mariadb
   ```
!!! note "Recuerda"
    `sudo` actúa como el acceso directo al usuario `root` de MariaDB sin necesidad de contraseña, pero técnicamente se debe al complemento de autenticación unix_socket (que viene activado por defecto desde MariaDB 10.4 en adelante).

2. Crea la base de datos `lab_db` y el usuario `labuser` con permisos sobre ella:
   ```sql
   CREATE DATABASE IF NOT EXISTS lab_db;
   CREATE USER IF NOT EXISTS 'labuser'@'localhost' IDENTIFIED BY '1234';
   GRANT ALL PRIVILEGES ON lab_db.* TO 'labuser'@'localhost';
   FLUSH PRIVILEGES;
   EXIT;
   ```

3. Comprueba que puedes conectarte con el nuevo usuario sin necesidad de usar `sudo`:
   ```bash
   mariadb -u labuser -p1234 -h 127.0.0.1 lab_db -e "SELECT CURRENT_USER(), DATABASE();"
   ```

---

## Paso 2: Arrancar HashiCorp Vault en modo `-dev`

1. En una terminal dedicada, inicia el servidor de Vault en modo desarrollo con el token *root* `token-clase-lab`:
   ```bash
   vault server -dev -dev-root-token-id="token-clase-lab"
   ```
!!! note "-dev"
    Deja esta terminal abierta para mantener el servidor activo. Vault escuchará en `http://127.0.0.1:8200` y arrancará desbloqueado (`Sealed: false`).

---

## Paso 3: Configurar el acceso desde la CLI de Vault

1. En otra terminal SSH, define la dirección del servidor de Vault:
   ```bash
   export VAULT_ADDR='http://127.0.0.1:8200'
   ```

Específicamente, hace lo siguiente:

- `export`: Define y exporta la variable para que esté disponible en la sesión actual de la terminal y en los procesos hijos que ejecutes desde ella.
- `VAULT_ADDR`: Es el nombre oficial de la variable de entorno que el cliente de Vault busca de forma automática para saber a qué dirección debe enviar sus peticiones.
- `[http://127.0.0.1:8200]`: Indica la dirección del servidor. 127.0.0.1 representa la máquina local (localhost) y 8200 es el puerto por defecto en el que se ejecuta Vault.


2. Autentícate usando `vault login` para guardar la sesión en `~/.vault-token`:
   ```bash
   vault login
   ```
   Cuando te solicite `Token (will be hidden):`, introduce:
   ```text
   token-clase-lab
   ```

3. Verifica que Vault está accesible y desbloqueado:
   ```bash
   vault status
   ```

---

## Paso 4: Verificar KV v2 y guardar las credenciales de MariaDB

1. Comprueba que el motor **KV v2** está habilitado en la ruta `secret/`:
   ```bash
   vault secrets list -detailed
   ```
   *(Si `secret/` no estuviera habilitado, ejecútalo con `vault secrets enable -path=secret kv-v2`.)*

2. Almacena los datos de conexión de `labuser` en la ruta `secret/mariadb/labuser`:
   ```bash
   vault kv put secret/mariadb/labuser \
     host="127.0.0.1" \
     database="lab_db" \
     username="labuser" \
     password="1234"
   ```
   La salida confirmará la creación de los metadatos y `version: 1` bajo la ruta interna `secret/data/mariadb/labuser`.

!!! tip "clave/valor"
    Con el motor de secretos KV (Key-Value) de HashiCorp Vault puedes definir tantos pares de clave/valor como necesites dentro de una misma ruta de secreto.
---

## Paso 5: Leer el secreto y conectarse a MariaDB

1. Consulta el secreto almacenado desde Vault:
   ```bash
   vault kv get secret/mariadb/labuser
   ```

2. Extrae la contraseña directamente desde Vault y utilízala para conectarte a MariaDB sin escribirla en texto plano en el comando:
   ```bash
   LAB_PASS=$(vault kv get -field=password secret/mariadb/labuser)
   mariadb -u labuser -p"$LAB_PASS" -h 127.0.0.1 lab_db -e "SELECT 'Conectado con Vault!' AS estado;"
   ```

---

## Paso 6: Acceder a la interfaz web (UI) de Vault mediante túnel SSH

Como Vault escucha únicamente en `127.0.0.1:8200` dentro de la EC2, crea un túnel SSH desde tu ordenador personal para abrir la UI sin exponer el puerto a internet.

1. En una terminal de tu **ordenador local**, abre el túnel SSH:
   ```bash
   ssh -i /ruta/a/tu-clave.pem -L 8200:127.0.0.1:8200 ubuntu@<IP_PUBLICA_EC2>
   ```

2. Abre tu navegador y navega a:
   ```text
   http://127.0.0.1:8200/ui
   ```

3. Selecciona el método de autenticación **Token** e inicia sesión con `token-clase-lab`.

4. En el menú lateral, accede a **Secrets Engines** -> `secret/` -> `mariadb` -> `labuser` para visualizar las credenciales y el control de versiones (`Version 1`).