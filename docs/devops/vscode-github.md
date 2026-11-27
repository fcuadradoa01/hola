---
title: "Visual Studio Code sobre GitHub"

tags:
  - vscode
  - git
  - github
  - devops
level: básico
---

# Visual Studio Code sobre GitHub

!!! info "Entorno"
    La guia la personalizaremos para trabajar en una máquina windows.

## Resumen para principiantes

| **accción** | **comando** | **traducción humana** |
| :--- | :--- | :--- |
| Descargar por primera vez | `clone` | Tráeme el repositorio |
| Descargar actualizaciones | `pull` | Tráeme los cambios nuevos |
| Subir mis cambios | `push` | Envía mis cambios a GitHub |

## 1. Instalación de github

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
git config --global user.username "fcuadradoa01"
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


##Autenticarse con GitHub

¿Cómo demuestra `Git` a `GitHub` que yo soy yo y que tengo permiso para acceder a un repositorio?

!!! info "recuerda"
    Hasta ahora Git sabe quién eres (nombre y correo), pero todavía no ha demostrado a `GitHub` que tiene permiso para acceder a tus repositorios.



!!! success "Objetivo"
    Al terminar este punto debes entender que:
    - Git y GitHub son cosas distintas.
    - La identidad (user.name y user.email) no es un inicio de sesión.
    - La autenticación suele realizarse una sola vez por equipo.
    - Git Credential Manager guarda las credenciales para evitar introducirlas continuamente.
    - La autenticación suele producirse automáticamente la primera vez que accedes a GitHub desde Git.


##Clonar un repositorio existente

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
