---
title: "Visual Studio Code sobre GitHub"

tags:
  - vscode
  - git
  - github
  - devops
level: básico
---

# Visual Studio Code sobre Git

!!! info "Entorno"
    La guia la personalizaremos para trabajar en una máquina windows.

## Resumen para principiantes

| **accción** | **comando** | **traducción humana** |
| :--- | :--- | :--- |
| Descargar por primera vez | `clone` | Tráeme el repositorio |
| Descargar actualizaciones | `pull` | Tráeme los cambios nuevos |
| Subir mis cambios | `push` | Envía mis cambios a GitHub |
| Ver el estado actual | `status` | Dime qué ha cambiado |

## 1. Instalación de `Git`

`Git` es el programa que realmente habla con `GitHub`. **VS Code** solo se apoya en él.

### Instalar mediante `winget`

``` BAT
winget install --id Git.Git --exact --source winget
```

!!! success "explicación"
    `--id Git.Git` → qué instalar.

    `--exact` → coincidencia exacta.

    `--source winget` → de dónde obtenerlo (repositorio)


### Comprobar si Git ya está instalado

```
git --version
```

 ... nos deberia de devolver la versión instalada en el equipo, algo parecido a esto...

``` BAT
git version 2.5x.x.windows.x
```

## 2. Configurar la identidad de Git

Una vez instalado `Git`, necesitamos indicarle quién eres. Esta información quedará asociada a los `commits` que realices.

### Configurar nombre y correo

``` BAT
git config --global user.name "fcuadradoa01"
git config --global user.email "fcuadradoa01@colacao.com"
```

### Comprobar la configuración

``` BAT
git config --global user.name
git config --global user.email
```

... o ver toda la configuración global:

``` BAT
git config --global --list
```

!!! warning "Importante"
    - Configurar `user.name` y `user.email` no significa **iniciar sesión en GitHub**. Son conceptos distintos.
    
    - `user.name` y `user.email` identifican al autor de los `commits`.
    
    - La autenticación con GitHub (siguiente paso) permite acceder a los repositorios.
    
    - Ambas configuraciones suelen realizarse una sola vez por usuario y equipo.

!!! info "recuerda"
    Hasta ahora Git sabe quién eres (nombre y correo), pero todavía no ha demostrado a `GitHub` que tiene permiso para acceder a tus repositorios.


## 3. Clonar un repositorio existente

Clonar un repositorio significa descargar una copia completa de un proyecto de `GitHub` en nuestro equipo local.

### Obtener la URL del repositorio

Desde la página del repositorio en GitHub pulsaremos sobre el botón **Code** y copiaremos la dirección HTTPS del repositorio.

Ejemplo:

```text
https://github.com/fcuadradoa01/aws-user-data.git
```

### Elegir la carpeta de trabajo

En este ejemplo almacenaremos los repositorios dentro de:

```BAT
C:\Repos
```
... y desde esa ruta ejecutamos el comando...

### Clonar el repositorio

Ejecutamos:

```BAT
git clone https://github.com/fcuadradoa01/aws-user-data.git
```

Salida esperada:

```text
Cloning into 'aws-user-data'...
Receiving objects: 100% (...)
Resolving deltas: 100% (...)
```

Al finalizar se habrá creado una nueva carpeta:

```BAT
C:\Repos\aws-user-data
```

que contendrá todos los archivos del proyecto.

!!! success "Resultado"
    Ya disponemos de una **copia local** del repositorio y podemos comenzar a trabajar sobre ella.

!!! info "Autenticación"
    Si el repositorio es **privado**, GitHub solicitará autenticación. Normalmente se abrirá el navegador para iniciar sesión y las credenciales quedarán almacenadas en Windows para futuros accesos.

!!! tip "Repositorios públicos"
    Los repositorios públicos pueden clonarse sin necesidad de autenticarse en GitHub.


## 4. Abrir el repositorio en VS Code

Nos situamos dentro de la carpeta del repositorio y ejecutamos:

```BAT
code .
```

El punto (`.`) indica que se abra la carpeta actual.

VS Code detectará automáticamente que se trata de un repositorio Git y habilitará las funciones de control de versiones.

!!! success "Resultado"
    Ya estamos trabajando sobre el repositorio local desde Visual Studio Code.


## 5. Comprobar qué repositorio está asociado

Cuando abrimos una carpeta en `VS Code`, puede surgir la duda de si realmente estamos trabajando sobre el repositorio correcto.

### Comprobar la carpeta actual

Desde la terminal integrada de `VS Code` podemos ejecutar:

```BAT
cd
```

o si estuvieramos en unix/linux:

```BAT
pwd
```

(según el terminal utilizado)

Ejemplo:

```BAT
C:\Repos\aws-user-data
```

### Comprobar la URL del repositorio remoto

Git guarda la dirección del repositorio de origen (remoto) al que está vinculado nuestro proyecto.

Para consultarla:

```BAT
git remote -v
```

Ejemplo de salida:

```text
origin  https://github.com/fcuadradoa01/aws-user-data.git (fetch)
origin  https://github.com/fcuadradoa01/aws-user-data.git (push)
```

### Interpretar el resultado

En la salida anterior:

- `origin` es el nombre asignado al repositorio remoto principal.
- `(fetch)` indica la dirección utilizada para descargar cambios.
- `(push)` indica la dirección utilizada para subir cambios.
- Ambas suelen ser iguales.

!!! success "Resultado"
    Ahora sabemos exactamente qué repositorio de GitHub está asociado a nuestra carpeta local.

### Ver información resumida del repositorio

También podemos ejecutar:

```BAT
git status
```

Ejemplo:

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

Esta información nos indica:

- La rama actual (`main`).
- Si estamos sincronizados con GitHub.
- Si existen archivos pendientes de guardar en Git.

!!! tip "Consejo"
    Cuando tengas dudas sobre qué repositorio has abierto o si estás trabajando en la carpeta correcta, los comandos `git remote -v` y `git status` suelen ser los primeros que conviene ejecutar.

## 6. Conocer el panel de Control de Código Fuente en VS Code

A partir de este punto dejaremos la terminal en un segundo plano y trabajaremos directamente desde la interfaz visual de **Visual Studio Code**.

### Abrir el panel de Git

En la barra lateral izquierda de VS Code (Activity Bar) encontrarás el icono de **Control de código fuente** (*Source Control*), representado por una rama bifurcada.

- Puedes abrirlo haciendo clic sobre el icono.
- O mediante el atajo de teclado: `Ctrl + Shift + G` (en Windows).

!!! info "Contador de cambios"
    Cuando modifiques o crees algún archivo dentro de la carpeta del proyecto, aparecerá un **badge azul con un número** encima de este icono indicando cuántos archivos tienen cambios pendientes.

### Entender las letras y colores de los archivos

Cada vez que edites, añadas o borres un archivo en tu carpeta local, VS Code lo listará en el panel bajo la sección **Changes** (Cambios) acompañado de una letra y un color:

| **Letra** | **Significado en inglés** | **Qué ha ocurrido en tu carpeta** |
| :--- | :--- | :--- |
| **`U`** | *Untracked* | Archivo **nuevo** que Git todavía no está vigilando. |
| **`M`** | *Modified* | Archivo que ya existía en el repositorio y has **modificado**. |
| **`D`** | *Deleted* | Archivo que has **eliminado** de tu carpeta local. |

### Ver qué ha cambiado línea a línea (Vista *Diff*)

Antes de guardar cambios en Git, es muy recomendable revisar qué has tocado exactamente.

Si haces **clic sobre cualquier archivo modificado (`M`)** dentro del panel de Control de Código Fuente, VS Code abrirá una vista dividida en dos columnas:

- **Izquierda (en rojo):** cómo estaba el archivo en el último guardado de Git.
- **Derecha (en verde):** cómo está el archivo actualmente con tus modificaciones.

!!! tip "Consejo"
    Acostúmbrate a revisar esta vista comparativa antes de subir cambios: te evitará subir código roto, pruebas temporales o archivos modificados por error.


---

## 📜 Créditos y Licencia

* **Validación del Material:** Contenidos y prácticas validados por **Paco Cuadrado `fcuadradoa01@educantabria.es`**.
* **Licencia:** Licencia Creative Commons Atribución 4.0 Internacional ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es)).
!!! note "CC BY 4.0"
    *Se permite compartir, copiar, redistribuir, adaptar y transformar este material para cualquier propósito (incluso comercial), siempre que se reconozca y mencione adecuadamente la autoría original.*
