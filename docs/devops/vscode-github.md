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

**Instalar mediante Winget:**

``` BAT
winget install --id Git.Git --exact --source winget
```

!!! success "explicación"
    `--id Git.Git` → qué instalar.

    `--exact` → coincidencia exacta.

    `--source winget` → de dónde obtenerlo (repositorio)


**Comprobar si Git ya está instalado:**

```
git --version
```

 ... nos deberia de devolver la versión instalada en el equipo, algo parecido a esto...

``` BAT
git version 2.5x.x.windows.x
```

## 2. Configurar la identidad de Git

Una vez instalado `Git`, necesitamos indicarle quién eres. Esta información quedará asociada a los `commits` que realices.

**Configurar nombre y correo:**

``` BAT
git config --global user.name "fcuadradoa01"
git config --global user.email "fcuadradoa01@colacao.com"
```

**Comprobar la configuración**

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



##3. Clonar un repositorio existente

!!! info "Autenticación"
    Si el repositorio es **privado**, `GitHub` solicitará autenticación. Normalmente se abrirá el navegador para iniciar sesión y las credenciales quedarán almacenadas en Windows (para tú usuario) para futuros accesos.


##Abrir el repositorio en VS Code

##Comprobar qué repositorio está asociado

##Descargar cambios del repositorio

##Subir cambios

##Trabajar con varios repositorios

##Saber a qué cuenta GitHub estoy conectado


---

## 📜 Créditos y Licencia

* **Validación del Material:** Contenidos y prácticas validados por **Paco Cuadrado `fcuadradoa01@educantabria.es`**.
* **Licencia:** Licencia Creative Commons Atribución 4.0 Internacional ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es)).
!!! note "CC BY 4.0"
    *Se permite compartir, copiar, redistribuir, adaptar y transformar este material para cualquier propósito (incluso comercial), siempre que se reconozca y mencione adecuadamente la autoría original.*
