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

Vamos a almacenar unas credenciales ficticias para un servidor. Desde la terminal donde tenemos configurado el cliente CLI, ejecutamos:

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


## 4. Crear varios secretos y modificarlos

En el apartado anterior hemos aprendido a almacenar y recuperar nuestro primer secreto utilizando el motor KV.

Ahora vamos a crear nuevos secretos, modificar su contenido y comprobar cómo funciona el **versionado de KV v2**.

### 4.1. Crear varios secretos

Un mismo motor KV puede almacenar numerosos secretos, cada uno identificado mediante una ruta.

Actualmente tenemos almacenadas las credenciales de `mi-servidor`. Vamos a crear otro secreto para una base de datos.

Ejecutamos:

```bash
vault kv put -mount=secret base-datos usuario=admin_db password=DBprueba123
```

Si todo funciona correctamente, Vault confirmará que hemos creado la versión 1 del nuevo secreto.

Ahora tenemos dos secretos independientes:

| Ruta | Contenido |
|---|---|
| `secret/mi-servidor` | Credenciales de un servidor. |
| `secret/base-datos` | Credenciales de una base de datos. |

!!! tip "Organización de secretos"
    Cada secreto puede contener varios pares clave-valor. No necesitamos crear un secreto diferente para cada contraseña.

    Además, podemos organizar los secretos mediante rutas jerárquicas, por ejemplo, `servidores/web01` o `bases-datos/produccion`.

### 4.2. Modificar un secreto

Vamos a cambiar la contraseña de `mi-servidor`.

Actualmente contiene:

- `usuario=admin`
- `password=Prueba1234`

Ejecutamos:

```bash
vault kv put -mount=secret mi-servidor usuario=admin password=NuevaClave5678
```

Vault confirmará la operación indicando:

```text
version    2
```

**¿Qué ha ocurrido?**

KV v2 no ha sobrescrito definitivamente la versión anterior, sino que ha creado una nueva versión del secreto.

| Versión | Usuario | Contraseña |
|---|---|---|
| 1 | admin | Prueba1234 |
| 2 | admin | NuevaClave5678 |

!!! warning "Importante"
    El comando `vault kv put` sustituye todos los pares clave-valor de la versión actual.

    Por eso hemos incluido nuevamente `usuario=admin`, aunque únicamente queríamos modificar la contraseña.

### 4.3. Recuperar versiones anteriores

Una de las características de KV v2 es que permite consultar versiones anteriores de un secreto.

Para recuperar la primera versión de `mi-servidor`, ejecutamos:

```bash
vault kv get -mount=secret -version=1 mi-servidor
```

Vault nos devolverá las credenciales originales.

Si queremos consultar la versión actual, ejecutamos:

```bash
vault kv get -mount=secret mi-servidor
```

Cuando no especificamos ninguna versión, Vault devuelve automáticamente la más reciente que esté disponible.

!!! tip "¿Qué acabamos de hacer?"
    Hemos comprobado que KV v2 permite mantener un historial de versiones.

    Recuperar una versión anterior no significa restaurarla ni convertirla nuevamente en la versión actual. Simplemente estamos consultando su contenido.

### 4.4. Modificar únicamente un campo con `patch`

Hasta ahora hemos utilizado `put`, que sustituye todos los campos del secreto.

Sin embargo, Vault también permite modificar únicamente determinados campos mediante `patch`.

Vamos a cambiar exclusivamente la contraseña:

```bash
vault kv patch -mount=secret mi-servidor password=ClaveDefinitiva999
```

Comprobamos el resultado:

```bash
vault kv get -mount=secret mi-servidor
```

Vault habrá conservado `usuario=admin` y actualizado la contraseña.

Además, habrá creado la **versión 3** del secreto.

| Comando | Comportamiento |
|---|---|
| `vault kv put` | Sustituye todos los campos y crea una nueva versión. |
| `vault kv patch` | Modifica únicamente los campos indicados y crea una nueva versión. |

### 4.5. Listar los secretos almacenados

Podemos consultar qué secretos tenemos almacenados en nuestro motor KV:

```bash
vault kv list -mount=secret
```

Obtendremos:

```text
Keys
----
base-datos
mi-servidor
```

!!! tip "Seguridad"
    Vault permite listar los nombres de los secretos sin mostrar su contenido.

    Más adelante veremos que los permisos para listar secretos (`list`) y consultar su contenido (`read`) son diferentes.

### 4.6. Listar los motores de secretos

Hasta ahora hemos trabajado exclusivamente con el motor KV, pero Vault puede tener varios motores habilitados simultáneamente.

Para consultar los motores disponibles en nuestro servidor:

```bash
vault secrets list
```

En modo desarrollo encontraremos, entre otros:

- `secret/`: motor KV donde almacenamos nuestras credenciales.
- `cubbyhole/`: almacenamiento privado asociado a cada token.
- `identity/`: gestión interna de identidades.
- `sys/`: operaciones internas de administración de Vault.

Podemos obtener información adicional ejecutando:

```bash
vault secrets list -detailed
```

!!! question "¿Qué diferencia hay entre ambos listados?"
    - `vault secrets list` muestra los motores de secretos habilitados.
    - `vault kv list -mount=secret` muestra los secretos almacenados dentro de nuestro motor KV.

    Vault dispone de otros motores especializados, como Database o PKI, que podemos habilitar según nuestras necesidades.

### 4.7. Eliminar y recuperar secretos

KV v2 permite eliminar lógicamente una versión de un secreto sin destruir definitivamente sus datos.

Vamos a utilizar `base-datos`.

Primero comprobamos que existe:

```bash
vault kv get -mount=secret base-datos
```

Ahora eliminamos su versión actual:

```bash
vault kv delete -mount=secret base-datos
```

Si intentamos recuperar el secreto:

```bash
vault kv get -mount=secret base-datos
```

Vault ya no devolverá sus credenciales.

Sin embargo, **los datos no han sido destruidos definitivamente**.

Podemos recuperar la versión eliminada:

```bash
vault kv undelete -mount=secret -versions=1 base-datos
```

Comprobamos nuevamente:

```bash
vault kv get -mount=secret base-datos
```

Las credenciales vuelven a estar disponibles.

!!! tip "Borrado lógico (Soft Delete)"
    El comando `delete` marca una versión como eliminada, pero conserva sus datos para permitir su recuperación mediante `undelete`.

### 4.8. Destruir definitivamente una versión

En determinadas situaciones necesitamos eliminar los datos de una versión de forma irreversible.

Para ello utilizamos `destroy`.

Vamos a destruir la versión 1 de `base-datos`:

```bash
vault kv destroy -mount=secret -versions=1 base-datos
```

A partir de este momento, los datos de esa versión no podrán recuperarse.

Sin embargo, Vault conserva sus metadatos.

Podemos comprobarlo ejecutando:

```bash
vault kv metadata get -mount=secret base-datos
```

Entre la información de la versión encontraremos:

```text
destroyed    true
```

Esto indica que la versión existió, pero sus datos han sido destruidos.

### 4.9. Eliminar completamente un secreto

Si queremos eliminar todas las versiones de un secreto y sus metadatos, utilizamos:

```bash
vault kv metadata delete -mount=secret base-datos
```

Esta operación es irreversible.

Comprobamos que ha desaparecido:

```bash
vault kv list -mount=secret
```

Ahora únicamente debería aparecer:

```text
Keys
----
mi-servidor
```

### 4.10. Comparación de las operaciones de eliminación

| Operación | Resultado | ¿Permite recuperar los datos? |
|---|---|---|
| `delete` | Borrado lógico de una versión. | Sí |
| `undelete` | Recupera una versión eliminada lógicamente. | Sí |
| `destroy` | Destruye definitivamente los datos de las versiones indicadas. | No |
| `metadata delete` | Elimina todas las versiones y metadatos de un secreto. | No |

!!! warning "Reflexión sobre seguridad"
    Conservar versiones anteriores puede resultar útil para recuperar configuraciones o determinadas claves criptográficas.

    Sin embargo, conservar contraseñas antiguas también puede representar un riesgo de seguridad.

    **No todos los secretos necesitan mantener un historial de versiones.**

    Además, eliminar una contraseña de Vault no implica invalidarla automáticamente en el servidor o servicio donde se utiliza.


## 5. Autenticarnos en Vault

Hasta ahora hemos utilizado el **Root Token** para administrar Vault y realizar operaciones sobre nuestros secretos.

!!! warning "entorno empresarial"
    Sin embargo, en un entorno real no todos los usuarios ni aplicaciones deben disponer de permisos administrativos.

Vault permite utilizar diferentes métodos de autenticación y controlar qué operaciones puede realizar cada identidad.

### 5.1. Autenticación y autorización

Antes de continuar, debemos distinguir dos conceptos fundamentales:

- **Autenticación (Authentication):** proceso mediante el cual Vault comprueba nuestra identidad. Responde a la pregunta: ¿quién eres?
- **Autorización (Authorization):** proceso mediante el cual Vault determina qué operaciones podemos realizar. Responde a la pregunta: ¿qué puedes hacer?

!!! example "Ejemplo práctico"
    Imaginemos que un administrador y un auditor necesitan acceder a Vault.

    Ambos pueden autenticarse correctamente, pero sus permisos serán diferentes:

    - **Administrador:** puede consultar, crear y modificar secretos.
    - **Auditor:** únicamente puede consultar determinados secretos.

    Vault utilizará las políticas de acceso (*Policies*) para establecer estas restricciones.

### 5.2. Métodos de autenticación

Vault admite diferentes métodos de autenticación (*Auth Methods*) según el tipo de usuario, aplicación o infraestructura.

Algunos ejemplos son:

| Método | Descripción |
|---|---|
| **Token** | Autenticación mediante un token de acceso. |
| **Userpass** | Autenticación mediante nombre de usuario y contraseña. |
| **LDAP** | Integración con un directorio corporativo. |
| **AppRole** | Autenticación orientada a aplicaciones y procesos automatizados. |
| **Kubernetes** | Autenticación de aplicaciones ejecutadas en Kubernetes. |

!!! tip "¿Qué método utilizaremos?"
    En nuestro laboratorio comenzamos utilizando el Root Token.

    Posteriormente habilitaremos **Userpass** para crear usuarios con diferentes permisos.

### 5.3. Consultar los métodos de autenticación habilitados

Podemos consultar los métodos de autenticación disponibles en nuestro servidor ejecutando:

```bash
vault auth list
```

Vault mostrará los métodos habilitados y sus correspondientes rutas.

Entre ellos encontraremos:

- `token/`: autenticación mediante tokens.
- Otros métodos que puedan estar habilitados en nuestro servidor.

!!! question "¿Qué diferencia hay entre un Secrets Engine y un Auth Method?"
    - **Secrets Engine:** permite almacenar, generar o gestionar secretos.
    - **Auth Method:** permite comprobar la identidad de usuarios y aplicaciones.

    Son componentes diferentes que cumplen funciones complementarias dentro de Vault.

### 5.4. El token de autenticación

Cuando un usuario se autentica correctamente, Vault puede proporcionarle un **token de acceso**.

Este token permite realizar peticiones posteriores sin tener que introducir las credenciales originales en cada operación.

Los tokens pueden tener diferentes características:

- **Políticas asociadas:** determinan las operaciones autorizadas.
- **Tiempo de vida (TTL):** establece durante cuánto tiempo puede utilizarse el token.
- **Renovación:** determinados tokens pueden renovar su periodo de validez.
- **Revocación:** permite invalidar un token antes de que expire.

!!! warning "Seguridad"
    Un token es una credencial sensible. Cualquier persona que consiga un token válido podría utilizar los permisos asociados a él.

    Por tanto, debemos proteger los tokens igual que protegemos las contraseñas.

### 5.5. Consultar nuestra identidad actual

Vault permite consultar la información asociada al token con el que estamos trabajando.

Ejecutamos:

```bash
vault token lookup
```

Entre los datos devueltos encontraremos:

- `display_name`: nombre descriptivo asociado al token.
- `policies`: políticas asignadas.
- `ttl`: tiempo de vida restante del token.
- `renewable`: indica si puede renovarse.

Si únicamente queremos consultar el nombre asociado al token:

```bash
vault token lookup -field=display_name
```

Como estamos utilizando el Root Token, obtendremos:

```text
root
```

!!! tip "¿Qué acabamos de hacer?"
    Hemos consultado la identidad asociada a nuestro token actual.

    Vault no funciona exactamente como Linux, donde utilizamos `whoami` para conocer nuestro usuario.

    En Vault, las operaciones se autorizan principalmente mediante los permisos asociados al token utilizado.

### 5.6. Iniciar sesión mediante un token

Podemos autenticarnos nuevamente ejecutando:

```bash
vault login
```

Vault solicitará nuestro token de acceso:

```text
Token (will be hidden):
```

Introducimos el Root Token generado al arrancar Vault en modo desarrollo.

Una vez autenticados, el cliente CLI guarda el token para utilizarlo en las siguientes operaciones.

Por defecto, el token se almacena en el archivo:

`~/.vault-token`

!!! warning "Importante"
    Este archivo contiene una credencial sensible y debe protegerse adecuadamente.

    Además, iniciar sesión con otro token sustituye el token guardado por la CLI, pero no revoca automáticamente el anterior.

### 5.7. El Root Token y sus privilegios

El Root Token es un token especial que proporciona acceso administrativo completo a Vault.

Permite realizar operaciones como:

- Administrar motores de secretos.
- Crear y modificar políticas.
- Habilitar métodos de autenticación.
- Gestionar usuarios y tokens.
- Consultar, modificar y eliminar secretos.

!!! danger "Principio de mínimo privilegio"
    El Root Token no debe utilizarse para las operaciones habituales de usuarios y aplicaciones.

    En un entorno de producción debemos utilizar identidades con permisos limitados a las funciones que realmente necesitan desempeñar.

    En los siguientes apartados aprenderemos a crear políticas y usuarios con permisos específicos.



## 6. Crear políticas de acceso

Hasta ahora hemos utilizado el **Root Token**, que nos proporciona permisos completos sobre Vault.

Sin embargo, en un entorno real no todos los usuarios ni aplicaciones deben tener acceso a todos los secretos.

Vault utiliza **políticas de acceso (Policies)** para establecer qué operaciones puede realizar cada identidad sobre determinados recursos.

### 6.1. ¿Qué es una política de acceso?

Una política es un conjunto de reglas que define los permisos sobre determinadas rutas de Vault.

Por ejemplo, podemos establecer que:

- Un administrador pueda crear, consultar y modificar secretos.
- Un auditor únicamente pueda consultar determinados secretos.
- Una aplicación solo pueda acceder a las credenciales que necesita para funcionar.

!!! question "Principio de mínimo privilegio"
    Cada usuario o aplicación debe disponer únicamente de los permisos necesarios para desempeñar su función.

    De esta forma, si una cuenta se ve comprometida, limitamos las operaciones que podría realizar un atacante.

### 6.2. Permisos disponibles en Vault

Vault utiliza diferentes capacidades (*Capabilities*) para determinar qué operaciones están autorizadas.

Entre las principales encontramos:

| Capacidad | Descripción |
|---|---|
| `create` | Permite crear información en una ruta. |
| `read` | Permite consultar información. |
| `update` | Permite modificar información. |
| `delete` | Permite eliminar información. |
| `list` | Permite listar los recursos disponibles. |
| `sudo` | Permite realizar determinadas operaciones administrativas protegidas. |
| `deny` | Deniega el acceso a una ruta. |

!!! tip "Importante"
    Los permisos se aplican sobre las rutas de la API de Vault.

    Además, los permisos `create` y `update` no siempre se corresponden directamente con los comandos de la CLI. Por ejemplo, las operaciones de escritura de KV v2 utilizan la capacidad `create` o `update` según exista o no el secreto.

### 6.3. Consultar las políticas existentes

Antes de crear nuestra primera política, vamos a comprobar cuáles existen actualmente.

Ejecutamos:

```bash
vault policy list
```

En nuestro entorno de desarrollo encontraremos, al menos:

```text
default
root
```

- **`default`:** política básica que Vault asigna normalmente a los tokens.
- **`root`:** política especial que proporciona acceso completo a Vault.

!!! warning "Seguridad"
    La política `root` concede privilegios extraordinarios y no debe utilizarse para los usuarios habituales.

    En su lugar, crearemos políticas específicas con los permisos estrictamente necesarios.

### 6.4. Crear una política de solo lectura

Vamos a crear una política llamada `solo-lectura` que permita consultar las credenciales de `mi-servidor`, pero que impida modificarlas o eliminarlas.

Las políticas de Vault se escriben utilizando **HCL (HashiCorp Configuration Language)**.

Primero creamos un archivo:

```bash
nano solo-lectura.hcl
```

Introducimos el siguiente contenido:

```hcl
path "secret/data/mi-servidor" {
  capabilities = ["read"]
}
```

Analicemos sus elementos:

- `path`: identifica la ruta sobre la que aplicaremos los permisos.
- `secret/data/mi-servidor`: ruta del secreto en la API de KV v2.
- `capabilities`: establece las operaciones autorizadas.
- `read`: permite consultar el contenido del secreto.

!!! tip "¿Por qué aparece `data/` en la ruta?"
    Recordemos que estamos utilizando el motor KV versión 2.

    Cuando utilizamos comandos como `vault kv get`, la CLI construye automáticamente las rutas internas.

    Sin embargo, al definir políticas debemos utilizar las rutas reales de la API de Vault, incluyendo `data/`.

### 6.5. Registrar la política en Vault

Una vez guardado el archivo HCL, registramos nuestra política:

```bash
vault policy write solo-lectura solo-lectura.hcl
```

Con este comando indicamos a Vault que cree una política llamada `solo-lectura` utilizando las reglas definidas en el archivo.

Comprobamos que se ha registrado correctamente:

```bash
vault policy list
```

Ahora debería aparecer:

```text
default
root
solo-lectura
```

También podemos consultar su contenido:

```bash
vault policy read solo-lectura
```

Vault mostrará las reglas que hemos definido.

### 6.6. ¿Qué permisos concede nuestra política?

La política `solo-lectura` autoriza exclusivamente la lectura del secreto `mi-servidor`.

| Operación | ¿Autorizada? |
|---|---|
| Consultar `mi-servidor` | Sí |
| Modificar `mi-servidor` | No |
| Eliminar `mi-servidor` | No |
| Consultar otros secretos | No |
| Listar los secretos disponibles | No |

Estos permisos corresponden a nuestra política, considerada por sí sola. Los permisos efectivos de un token dependerán del conjunto de políticas que tenga asignadas.

!!! question "¿Por qué no podemos listar los secretos?"
    Porque únicamente hemos concedido el permiso `read` sobre una ruta concreta.

    Para permitir que un usuario liste los secretos almacenados en KV v2, necesitaríamos conceder también la capacidad `list` sobre la ruta de metadatos correspondiente.

    Por ejemplo:

    ```hcl
    path "secret/metadata/*" {
      capabilities = ["list"]
    }
    ```

    Esta regla permitiría listar nombres de secretos dentro del motor KV, pero no consultar automáticamente su contenido.

### 6.7. Comprobar nuestra política

Hemos creado correctamente la política, pero todavía no hemos asignado sus permisos a ningún usuario.

Nosotros seguimos autenticados mediante el Root Token, por lo que conservamos acceso completo a Vault.

!!! success "¿Qué hemos aprendido?"
    - Las políticas determinan qué operaciones están autorizadas.
    - Los permisos se definen sobre rutas concretas.
    - Una política puede conceder acceso a determinados secretos y restringir otros.
    - Crear una política no significa que sus restricciones se apliquen automáticamente a todos los usuarios.

    **En el siguiente apartado crearemos un usuario y le asignaremos nuestra política `solo-lectura` para comprobar su funcionamiento.**


## 7. Crear dos usuarios con permisos diferentes

Hasta ahora hemos utilizado el **Root Token** para autenticarnos en Vault. Sin embargo, en un entorno real necesitamos que diferentes usuarios puedan acceder al gestor de secretos utilizando sus propias credenciales.

En este apartado aprenderemos a habilitar el método de autenticación **Userpass**, crear usuarios y asignarles políticas de acceso.

### 7.1. El método de autenticación Userpass

**Userpass** es un método de autenticación de Vault que permite identificar a los usuarios mediante un nombre de usuario y una contraseña.

Cuando un usuario introduce sus credenciales correctamente, Vault genera un token de acceso con las políticas que tenga asignadas.

!!! question "¿Por qué utilizamos Userpass?"
    Porque nos permite experimentar fácilmente con diferentes identidades y permisos.

    En entornos empresariales también podemos integrar Vault con sistemas de identidad centralizados, como LDAP u OIDC, evitando mantener usuarios y contraseñas independientes.

### 7.2. Habilitar Userpass

Antes de crear usuarios, debemos habilitar el método de autenticación.

Nos aseguramos de estar autenticados mediante el Root Token y ejecutamos:

```bash
vault auth enable userpass
```

Si todo funciona correctamente, Vault mostrará:

```text
Success! Enabled userpass auth method at: userpass/
```

Comprobamos los métodos de autenticación habilitados:

```bash
vault auth list
```

Entre los resultados encontraremos:

```text
Path         Type
----         ----
token/       token
userpass/    userpass
```

!!! tip "¿Qué acabamos de hacer?"
    Hemos habilitado un nuevo método de autenticación en Vault.

    A partir de este momento podremos crear usuarios que se autentiquen mediante nombre y contraseña, sin necesidad de conocer el Root Token.

### 7.3. Crear el usuario auditor

Vamos a crear un usuario llamado `auditor`, cuya función será consultar las credenciales de `mi-servidor` sin poder modificarlas.

Utilizaremos la política `solo-lectura` que creamos en el apartado anterior.

Ejecutamos:

```bash
vault write auth/userpass/users/auditor \
    password="Auditor1234" \
    policies="solo-lectura"
```

Analicemos el comando:

- `vault write`: escribe información en una ruta de la API de Vault.
- `auth/userpass/users/auditor`: identifica el usuario que queremos crear.
- `password`: establece su contraseña.
- `policies`: indica las políticas que tendrá asignadas.

Comprobamos que el usuario se ha creado correctamente:

```bash
vault read auth/userpass/users/auditor
```

Entre los datos devueltos encontraremos:

```text
policies    [solo-lectura]
```

!!! warning "Seguridad"
    Estamos utilizando contraseñas ficticias porque se trata de un laboratorio.

    Al introducir la contraseña directamente en el comando, esta puede quedar registrada en el historial de Bash.

    En un entorno real debemos evitar esta práctica y utilizar mecanismos que no expongan las credenciales.

### 7.4. Crear una política para el administrador

Ahora vamos a crear un segundo usuario que pueda gestionar los secretos almacenados en nuestro motor KV.

Primero necesitamos definir una política con los permisos correspondientes.

Creamos el archivo:

```bash
nano administrador.hcl
```

Introducimos:

```hcl
path "secret/data/*" {
  capabilities = ["create", "read", "update"]
}

path "secret/metadata/*" {
  capabilities = ["read", "list"]
}
```

Esta política permite:

- Crear nuevos secretos.
- Consultar los secretos existentes.
- Modificar su contenido.
- Consultar sus metadatos.
- Listar los secretos disponibles.

!!! tip "¿Por qué utilizamos `*`?"
    El asterisco actúa como comodín y permite aplicar la regla a las rutas que coincidan con el patrón indicado.

    En este caso, la política se aplica a los secretos almacenados bajo `secret/`, sin limitarse a `mi-servidor`.

    Observa también que no hemos concedido permisos para eliminar secretos.

Registramos la política:

```bash
vault policy write administrador administrador.hcl
```

Comprobamos que existe:

```bash
vault policy list
```

Ahora deberíamos encontrar nuestras dos políticas:

- `solo-lectura`
- `administrador`

### 7.5. Crear el usuario administrador

Vamos a crear el usuario `administrador` y asignarle la política que acabamos de definir.

Ejecutamos:

```bash
vault write auth/userpass/users/administrador \
    password="Admin1234" \
    policies="administrador"
```

Comprobamos su configuración:

```bash
vault read auth/userpass/users/administrador
```

Entre los resultados encontraremos:

```text
policies    [administrador]
```

!!! warning "Administrador no significa Root"
    Aunque hemos llamado `administrador` a nuestro usuario, sus permisos están limitados por la política que acabamos de crear.

    No puede administrar libremente Vault ni realizar todas las operaciones que permite el Root Token.

    Esta distinción es fundamental para aplicar el principio de mínimo privilegio.

### 7.6. Comprobar los usuarios creados

Podemos consultar los usuarios registrados mediante Userpass:

```bash
vault list auth/userpass/users
```

Deberíamos obtener:

```text
Keys
----
administrador
auditor
```

Nuestro escenario queda configurado de la siguiente manera:

| Usuario | Método de autenticación | Política | Permisos |
|---|---|---|---|
| `auditor` | Userpass | `solo-lectura` | Leer `mi-servidor`. |
| `administrador` | Userpass | `administrador` | Crear, consultar y modificar secretos del motor KV. |

!!! success "¿Qué hemos aprendido?"
    - Vault permite habilitar diferentes métodos de autenticación.
    - Userpass permite identificar usuarios mediante nombre y contraseña.
    - Cada usuario puede tener asignadas una o varias políticas.
    - Las políticas determinan qué operaciones puede realizar cada usuario.
    - Un usuario con funciones administrativas no necesita disponer del Root Token.

    **En el siguiente apartado iniciaremos sesión con ambos usuarios y comprobaremos que Vault aplica correctamente las restricciones establecidas.**



## 8. Comprobar qué puede hacer cada usuario

En los apartados anteriores hemos creado dos usuarios mediante **Userpass** y les hemos asignado diferentes políticas de acceso.

Ahora vamos a comprobar que Vault aplica correctamente las restricciones establecidas.

Recordemos nuestro escenario:

| Usuario | Política | Permisos |
|---|---|---|
| `auditor` | `solo-lectura` | Consultar únicamente `mi-servidor`. |
| `administrador` | `administrador` | Crear, consultar y modificar secretos del motor KV, pero no eliminarlos. |

### 8.1. Iniciar sesión como auditor

Hasta ahora hemos trabajado utilizando el Root Token.

Vamos a autenticarnos como `auditor`:

```bash
vault login -method=userpass username=auditor
```

Vault solicitará la contraseña:

```text
Password (will be hidden):
```

Introducimos la contraseña que configuramos anteriormente: `Auditor1234`.

Si la autenticación es correcta, Vault mostrará información sobre el token generado.

Entre los datos encontraremos:

```text
token_policies    ["default" "solo-lectura"]
```

!!! tip "¿Qué acabamos de hacer?"
    Nos hemos autenticado utilizando Userpass.

    Vault ha generado un token asociado a nuestro usuario y sus políticas de acceso.

    A partir de este momento, las operaciones que realicemos mediante la CLI estarán sujetas a los permisos de ese token.

### 8.2. Comprobar nuestra identidad

Antes de continuar, vamos a comprobar con qué identidad estamos trabajando.

Ejecutamos:

```bash
vault token lookup
```

Entre la información devuelta encontraremos:

```text
display_name    userpass-auditor
```

Si únicamente queremos consultar el nombre asociado al token:

```bash
vault token lookup -field=display_name
```

Obtendremos:

```text
userpass-auditor
```

!!! tip "Identidad y token"
    En Vault no cambiamos de usuario del sistema operativo, sino de credenciales de autenticación.

    El token identifica nuestra sesión ante Vault y determina qué políticas se aplican a nuestras operaciones.

### 8.3. Comprobar los permisos del auditor

Primero vamos a intentar recuperar nuestro secreto:

```bash
vault kv get -mount=secret mi-servidor
```

**Resultado esperado:** Vault permite consultar las credenciales.

¿Por qué?

Porque nuestra política contiene:

```hcl
path "secret/data/mi-servidor" {
  capabilities = ["read"]
}
```

Ahora vamos a intentar modificar la contraseña:

```bash
vault kv patch -mount=secret mi-servidor password=IntentoCambio123
```

**Resultado esperado:** Vault rechaza la operación con un error similar a:

```text
Code: 403
permission denied
```

El código HTTP `403 Forbidden` indica que Vault ha denegado la operación por falta de permisos.

Finalmente, intentamos listar los secretos:

```bash
vault kv list -mount=secret
```

Vault también debería rechazar esta operación, porque nuestra política no incluye la capacidad `list` sobre la ruta de metadatos del motor KV.

!!! success "Comprobación"
    Hemos demostrado que el usuario `auditor`:

    - Puede consultar `mi-servidor`.
    - No puede modificar su contenido.
    - No puede listar los secretos almacenados.

    **Estar autenticado no significa tener acceso a todos los recursos.**

### 8.4. Iniciar sesión como administrador

Ahora vamos a cambiar de identidad.

Ejecutamos:

```bash
vault login -method=userpass username=administrador
```

Introducimos la contraseña configurada anteriormente: `Admin1234`.

Comprobamos nuestra identidad:

```bash
vault token lookup -field=display_name
```

Deberíamos obtener:

```text
userpass-administrador
```

### 8.5. Comprobar los permisos del administrador

Primero consultamos nuestro secreto:

```bash
vault kv get -mount=secret mi-servidor
```

La operación debería realizarse correctamente.

Ahora modificamos su contraseña:

```bash
vault kv patch -mount=secret mi-servidor password=AdminNuevaClave123
```

Vault debería permitir la operación y crear una nueva versión del secreto.

También podemos crear un secreto nuevo:

```bash
vault kv put -mount=secret servidor-pruebas usuario=operador password=Prueba456
```

Comprobamos que podemos listar los secretos:

```bash
vault kv list -mount=secret
```

Deberían aparecer:

```text
Keys
----
mi-servidor
servidor-pruebas
```

Por último, vamos a intentar eliminar un secreto:

```bash
vault kv delete -mount=secret servidor-pruebas
```

**Resultado esperado:** Vault rechaza la operación con un error `403 Forbidden`.

¿Por qué?

Porque nuestra política permite crear, leer y modificar secretos, pero no incluye la capacidad `delete`.

!!! success "Comprobación"
    Hemos demostrado que el usuario `administrador` puede:

    - Crear nuevos secretos.
    - Consultar secretos existentes.
    - Modificar su contenido.
    - Listar los secretos disponibles.

    Sin embargo, no puede eliminarlos.

    **Incluso un usuario con funciones administrativas puede tener permisos limitados.**

### 8.6. Volver a utilizar el Root Token

Para finalizar, vamos a recuperar nuestra sesión administrativa.

Ejecutamos:

```bash
vault login
```

Vault solicitará un token de acceso.

Introducimos el **Root Token** que apareció al arrancar Vault en modo desarrollo.

Comprobamos nuestra identidad:

```bash
vault token lookup -field=display_name
```

El resultado debería ser:

```text
root
```

!!! tip "¿Qué ocurre al cambiar de sesión?"
    Por defecto, la CLI guarda el token utilizado en el archivo `~/.vault-token`.

    Cuando iniciamos sesión con otro token, este sustituye al anterior en dicho archivo.

    Sin embargo, **el token anterior no queda revocado automáticamente**.

    Por tanto, podemos volver a autenticarnos con cualquiera de nuestros usuarios mientras sus credenciales sigan siendo válidas.

### 8.7. Autenticación frente a autorización

Con las pruebas anteriores hemos comprobado que Vault distingue entre dos procesos:

| Concepto | Pregunta | Ejemplo |
|---|---|---|
| **Autenticación** | ¿Quién eres? | Vault comprueba las credenciales del usuario `auditor`. |
| **Autorización** | ¿Qué puedes hacer? | Vault permite consultar un secreto, pero impide modificarlo. |

!!! success "¿Qué hemos aprendido?"
    - Vault permite autenticar usuarios mediante diferentes métodos.
    - Cada autenticación puede generar un token con determinadas políticas.
    - Las políticas establecen qué operaciones están autorizadas.
    - Un usuario autenticado puede recibir errores de acceso denegado.
    - El principio de mínimo privilegio permite reducir los riesgos asociados a cuentas comprometidas.

    **Hemos comprobado que Vault no solo almacena secretos, sino que también permite controlar quién puede acceder a ellos y qué operaciones puede realizar.**


## 9. Reto final: el nuevo técnico de sistemas

### El escenario

Nuestra empresa utiliza HashiCorp Vault para centralizar las credenciales de sus servidores y servicios.

Se ha incorporado un nuevo técnico al departamento de sistemas. Necesita consultar determinadas credenciales para realizar tareas de mantenimiento, pero **no debe poder modificarlas ni acceder a información de otros departamentos**.

Como administradores de Vault, debemos preparar su acceso aplicando el principio de mínimo privilegio.

### 9.1. Preparar los secretos

Utilizando el motor KV, crea los siguientes secretos con credenciales ficticias:

| Secreto | Contenido |
|---|---|
| `servidores/web01` | Usuario y contraseña del servidor web. |
| `servidores/web02` | Usuario y contraseña de otro servidor web. |
| `bases-datos/mysql01` | Usuario y contraseña de una base de datos. |

Organiza los secretos utilizando las rutas indicadas.

### 9.2. Crear una política de acceso

Diseña una política llamada `tecnico-sistemas` que cumpla los siguientes requisitos:

- Permitir consultar las credenciales de los dos servidores web.
- Impedir modificar o eliminar dichas credenciales.
- Impedir consultar las credenciales de la base de datos.
- Permitir listar los secretos del directorio `servidores/`.
- Impedir listar los secretos del directorio `bases-datos/`.

**Recuerda:** estamos utilizando KV v2 y las políticas deben referirse a las rutas correspondientes de la API.

### 9.3. Crear el usuario

Habilita el método Userpass, si todavía no está habilitado, y crea un usuario llamado `tecnico`.

Asigna al usuario la política `tecnico-sistemas`.

Utiliza una contraseña ficticia y evita introducirla directamente en el historial de comandos.

### 9.4. Comprobar los permisos

Inicia sesión como `tecnico` y comprueba que las restricciones funcionan correctamente.

Realiza las siguientes pruebas:

| Operación | Resultado esperado |
|---|---|
| Consultar `servidores/web01` | Permitido |
| Consultar `servidores/web02` | Permitido |
| Modificar la contraseña de `servidores/web01` | Denegado |
| Eliminar `servidores/web02` | Denegado |
| Consultar `bases-datos/mysql01` | Denegado |
| Listar los secretos de `servidores/` | Permitido |
| Listar los secretos de `bases-datos/` | Denegado |

!!! warning "Importante"
    No basta con que Vault permita las operaciones autorizadas. También debemos comprobar que **rechaza las operaciones para las que el usuario no tiene permisos**.

    Recuerda que los permisos efectivos dependen de todas las políticas asociadas al token.

### 9.5. Evidencias del laboratorio

Documenta el trabajo realizado incluyendo:

1. **Política de acceso:** contenido del archivo HCL que has creado.
2. **Usuario:** evidencia de que `tecnico` existe y tiene asignada la política correspondiente.
3. **Autenticación:** comprobación de la identidad con la que estás trabajando.
4. **Acceso autorizado:** captura de una operación permitida.
5. **Acceso denegado:** captura de una operación rechazada por Vault.

!!! danger "Protección de credenciales"
    Las evidencias no deben mostrar contraseñas reales, tokens de acceso ni otras credenciales sensibles.

    Utiliza exclusivamente datos ficticios durante el laboratorio.

### 9.6. Reflexión final

Responde brevemente a las siguientes cuestiones:

1. ¿Qué diferencia existe entre un método de autenticación y una política de acceso?
2. ¿Por qué un usuario puede autenticarse correctamente y recibir posteriormente un error `403 Forbidden`?
3. ¿Qué ventajas aporta organizar los secretos mediante rutas?
4. ¿Qué riesgos tendría asignar la política `root` al usuario `tecnico`?
5. Si una aplicación necesita consultar una contraseña almacenada en Vault, ¿sería adecuado proporcionarle el Root Token? Justifica tu respuesta.

!!! success "Reto completado"
    Habrás superado el reto cuando consigas que el usuario `tecnico` pueda realizar todas las operaciones autorizadas y Vault rechace aquellas que no le corresponden.

    **El objetivo no es conseguir acceso a los secretos, sino garantizar que cada identidad tenga únicamente el acceso que necesita.**


---

## 📜 Créditos y Licencia

* **Validación del Material:** Contenidos y prácticas validados por **Paco Cuadrado `fcuadradoa01@educantabria.es`**.
* **Licencia:** Licencia Creative Commons Atribución 4.0 Internacional ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es)).
!!! note "CC BY 4.0"
    *Se permite compartir, copiar, redistribuir, adaptar y transformar este material para cualquier propósito (incluso comercial), siempre que se reconozca y mencione adecuadamente la autoría original.*