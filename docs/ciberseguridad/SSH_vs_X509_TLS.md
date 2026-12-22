# Anexo Técnico: Claves Públicas SSH vs. Certificados X.509 en TLS

**Módulo:** Bastionado de redes y sistemas (5022)  
**Curso:** Especialización en Ciberseguridad en Entornos de las Tecnologías de la Información  
**Resultado de Aprendizaje 3:** Administra credenciales de acceso a sistemas informáticos aplicando los requisitos de funcionamiento y seguridad establecidos.

---

## 1. Introducción: Dos formas de resolver la confianza

Cuando administramos servidores en Linux mediante **SSH**, generamos pares de claves criptográficas con `ssh-keygen`. Sin embargo, cuando configuramos un servidor web con **HTTPS/TLS**, necesitamos generar un **certificado X.509**. 

Aunque ambos sistemas utilizan la misma base matemática (criptografía asimétrica), resuelven el problema de la identidad y la confianza de forma radicalmente distinta.

---

## 2. ¿Qué estándar utiliza SSH?

Cuando ejecutas `ssh-keygen`, obtienes dos ficheros:

1. **Clave privada (`id_ed25519` o `id_rsa`):** Almacenada en formato PEM o en el formato propietario de **OpenSSH** (basado en RFC 4716).
2. **Clave pública (`id_ed25519.pub`):** Una única línea de texto plano en formato **OpenSSH** (definido en el estándar **RFC 4253**) con la estructura:
   ```text
   [algoritmo] [clave-pública-en-base64] [comentario-opcional]
   ```

> **Punto clave:** En SSH estándar **no existen certificados X.509**. Lo que se intercambia es una clave pública "desnuda" que el administrador copia manualmente en el fichero `~/.ssh/authorized_keys` del servidor.

---

## 3. Comparativa: SSH vs. TLS + X.509

| Característica | SSH (Claves públicas estándar) | HTTPS / TLS + X.509 |
| :--- | :--- | :--- |
| **Propósito principal** | Administración remota segura de servidores y transferencia de archivos. | Navegación web segura, APIs, correo electrónico, VPNs, etc. |
| **Criptografía base** | **Asimétrica + Simétrica:** Usa RSA, ECDSA o Ed25519 para autenticar y negocia una clave simétrica de sesión (AES/ChaCha20). | **Asimétrica + Simétrica:** Usa RSA o ECDSA para autenticar y negocia una clave simétrica de sesión (AES/ChaCha20). |
| **Formato de identidad** | **Clave pública cruda** (`id_rsa.pub`). Carece de fecha de caducidad, emisor o metadatos verificables. | **Certificado X.509** (`.crt` / `.pem`). Envuelve la clave pública junto con identidad (dominio SAN), vigencia y extensiones. |
| **¿Quién avala la clave?** | **Nadie.** Es una clave matemática aislada sin firma de terceros. | **Una Autoridad Certificadora (CA)** como Let's Encrypt, que firma el documento garantizando que esa clave pertenece a ese dominio. |
| **Modelo de confianza** | **TOFU (*Trust On First Use*):** En la primera conexión, SSH pregunta si confías en el servidor y guarda su huella en `~/.ssh/known_hosts`. | **PKI Jerárquica:** El navegador ya confía en las *Root CAs* preinstaladas en su *Trust Store*. La validación es automática y transparente. |
| **Escalabilidad** | Ideal entre un administrador y sus servidores, pero inviable para millones de usuarios accediendo a servicios públicos. | Diseñado para escalar a todo Internet sin que el cliente deba conocer previamente al servidor. |

---

## 4. Analogía: La llave de casa frente al Pasaporte

Para recordar por qué Internet necesita certificados X.509 y no le basta con claves públicas simples como en SSH:

* **Clave pública de SSH (La llave de casa):**  
  Es como **darle una copia de la llave de tu casa a un amigo**. La llave no lleva tu nombre grabado ni está compulsada por un notario; simplemente abre la puerta porque tú mismo instalaste esa cerradura (`authorized_keys`) y sabes quién es tu amigo.

* **Certificado X.509 en TLS (El Pasaporte):**  
  Es como **enseñar tu Pasaporte en un control fronterizo**. El agente de fronteras no te conoce de nada, pero confía en el Estado (**la Autoridad Certificadora**) que firmó y selló ese documento oficial donde aparecen tu foto (**clave pública**), tu nombre (**dominio en el SAN**) y su fecha de caducidad.

---

> **Nota avanzada:** OpenSSH dispone de una funcionalidad opcional llamada *SSH Certificates* (`ssh-keygen -s`) pensada para grandes infraestructuras con miles de servidores, donde una CA interna firma claves SSH. No obstante, utiliza un formato ligero propio de OpenSSH y **no** el estándar X.509.
