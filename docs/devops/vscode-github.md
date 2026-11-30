---
title: "Domina Git y GitHub desde Visual Studio Code (sin pelearte con la consola)"

tags:
  - vscode
  - git
  - github
  - devops
level: básico
---

# Domina Git y GitHub desde Visual Studio Code (sin pelearte con la consola)

!!! info "Entorno y requisitos previos"
    Para seguir esta guía partiremos del siguiente escenario:
    - **Trabajo en local:** los archivos y repositorios residen directamente en tu ordenador.
    - **Sistema operativo:** Windows.
    - **Editor:** Visual Studio Code ya instalado en el equipo.

## Git vs. GitHub: qué es cada cosa.

Aunque casi siempre los nombramos juntos, **no son lo mismo** ni cumplen la misma función:

| **Aspecto** | **Git** | **GitHub** |
| :--- | :--- | :--- |
| **Qué es** | Un sistema de control de versiones que guarda el historial de cambios de tu código. | Una plataforma web que aloja repositorios Git en la nube y facilita colaborar. |
| **Dónde vive** | Instalado **en tu equipo local** (en Windows). Funciona sin internet. | En **internet** (`github.com`). Requiere conexión y cuenta de usuario. |
| **Analogía rápida** | El motor de guardado y versiones en tu disco duro. | La estantería o nube donde guardas y compartes tus proyectos. |

!!! tip "Idea clave para clase"
    Puedes usar **Git** en tu ordenador sin tener cuenta en **GitHub**, pero para respaldar tus repositorios en la nube o compartirlos necesitas **GitHub**.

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

VS Code **detectará automáticamente** que se trata de un repositorio `Git` y habilitará las funciones de control de versiones.

!!! success "Resultado"
    Ya estamos trabajando sobre el repositorio local desde Visual Studio Code.

### Comprobación rápida del repositorio

Si en algún momento tienes dudas sobre en qué carpeta estás o a qué repositorio de GitHub apunta tu proyecto, puedes comprobarlo sin salir de VS Code:

| **Qué quieres comprobar** | **Cómo verlo visualmente (VS Code)** | **Alternativa en terminal** |
| :--- | :--- | :--- |
| **Carpeta abierta** | Mira el nombre de la carpeta raíz en el **Explorador** (barra lateral izquierda) o en la barra superior de la ventana. | `cd` |
| **Rama activa** | Mira la esquina **inferior izquierda** de la ventana de VS Code (por ejemplo, `main`). | `git status` |
| **URL de GitHub asociada** | Abre el panel de Control de código fuente (`Ctrl + Shift + G`) → menú `...` → **Remote** → **Remove Remote** (solo para leer la URL asignada a `origin`, sin pulsar encima). | `git remote -v` |

!!! tip "Consejo"
    En el día a día basta con fijarse en el nombre de la carpeta en el Explorador y en la rama de la esquina inferior izquierda para confirmar que estás trabajando en el sitio correcto.

## 5. Conocer el panel de Control de Código Fuente en VS Code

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

## 6. El ciclo de trabajo diario desde VS Code (`Stage`, `Commit` y `Sync`)

Una vez que hemos editado nuestros archivos y revisado los cambios, el proceso para guardarlos y subirlos a GitHub desde VS Code consta de **tres pasos visuales** dentro del panel de **Control de código fuente** (`Ctrl + Shift + G`).

### Preparar los cambios (*Stage Changes* / `git add`)

Antes de guardar una versión, debemos indicar qué archivos queremos incluir en ella.

1. En el panel de Control de código fuente, sitúa el ratón sobre el archivo que quieras incluir dentro de la lista **Changes** (Cambios).
2. Pulsa sobre el icono **`+`** (*Stage Changes*) que aparece a la derecha del nombre del archivo.

!!! tip "Preparar todos los archivos a la vez"
    Si quieres incluir todos los archivos modificados de golpe, sitúa el ratón sobre el título **Changes** y pulsa el icono **`+`** (*Stage All Changes*) que aparece junto a él.

El archivo pasará automáticamente a una sección superior llamada **Staged Changes** (Cambios preparados).

### Confirmar los cambios (*Commit* / `git commit`)

Ahora vamos a guardar una "foto" permanente de esos archivos preparados en nuestro historial local.

1. En el cuadro de texto superior (donde pone *Message*), escribe una **descripción breve y clara** de lo que has hecho (por ejemplo: `Añade script de configuración inicial`).
2. Pulsa el botón azul **Commit** (o el icono de verificación `✓` en la parte superior del panel).

!!! warning "Importante"
    Al pulsar **Commit**, los cambios quedan guardados **únicamente en tu equipo local**. Todavía no están en GitHub.

### Sincronizar con GitHub (*Sync Changes* / `pull` + `push`)

Tras hacer el *commit*, el botón azul principal cambiará automáticamente a **Sync Changes** (Sincronizar cambios), acompañado de una flecha hacia arriba (`↑`) con el número de *commits* pendientes de subir.

1. Pulsa el botón azul **Sync Changes**.
2. Si aparece un aviso preguntando si deseas descargar y enviar *commits* hacia `origin/main`, pulsa **OK** (puedes marcar la casilla *Don't Show Again* para futuras ocasiones).

!!! success "Resultado"
    VS Code ejecutará automáticamente un `git pull` (para traer posibles novedades de GitHub) seguido de un `git push` (para subir tus cambios). Si recargas la página de tu repositorio en GitHub, ya verás tus archivos actualizados.

### Descargar cambios sin haber modificado nada (`Pull`)

Si vas a empezar a trabajar y solo quieres asegurarte de tener la última versión que hay en GitHub:

1. Abre el panel de **Control de código fuente** (`Ctrl + Shift + G`).
2. Pulsa sobre los **tres puntos (`...`)** en la esquina superior derecha del panel.
3. Selecciona **Pull**.

---

## 📜 Créditos y Licencia

* **Validación del Material:** Contenidos y prácticas validados por **Paco Cuadrado `fcuadradoa01@educantabria.es`**.
* **Licencia:** Licencia Creative Commons Atribución 4.0 Internacional ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es)).
!!! note "CC BY 4.0"
    *Se permite compartir, copiar, redistribuir, adaptar y transformar este material para cualquier propósito (incluso comercial), siempre que se reconozca y mencione adecuadamente la autoría original.*
