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

``` vault version ```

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