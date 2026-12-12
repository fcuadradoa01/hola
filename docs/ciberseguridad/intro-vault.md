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

!!! success "Objetivo"
    aprender a almacenar secretos, recuperarlos y controlar quién puede acceder a ellos.

¿Qué es Vault? ¿Para qué sirve?

## 1. Instalar HashiCorp Vault en Ubuntu Server

Antes de nada, actualizamos dependencias e instalamos binarios necesarios:

``` bash
sudo apt update
sudo apt install -y wget gpg 
``` 
Vault no se instala desde los repositorios habituales de Ubuntu. Utilizaremos el repositorio oficial de HashiCorp.

Primero descargamos su clave de firma:

``` bash
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
```

!!! tip "¿Qué acabamos de hacer?"
    Hemos incorporado la clave pública que permitirá a APT verificar la firma de los paquetes publicados por HashiCorp.
    Es una buena oportunidad para recordar la utilidad de la criptografía asimétrica.



## 2. Arrancar Vault y comprobar su funcionamiento

Servidor Vault, cliente CLI y modo desarrollo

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