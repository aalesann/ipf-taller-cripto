# 🛠 Taller de Criptografía en Linux 
Nivel: Básico  
Herramienta principal: **OpenSSL** y utilidades estándar de Linux  

---

## 🎯 Objetivos
- Comprender y practicar **hashing**, **cifrado simétrico**, **cifrado asimétrico** y **firmas digitales**.  
- Ejecutar operaciones criptográficas directamente desde la terminal.  
- Relacionar los comandos con casos de uso reales (integridad, confidencialidad, autenticidad).  

---

## 🔹 Bloque 1 — Hashing de archivos

### Crear un archivo de prueba
```bash
echo "Mensaje secreto de prueba" > mensaje.txt
```

### Calcular hash con SHA-256 y MD5
```bash
sha256sum mensaje.txt
md5sum mensaje.txt
```

👉 Si modificas el archivo y vuelves a ejecutar el comando, verás que el hash cambia.

---

## 🔹 Bloque 2 — Cifrado simétrico con AES

### Cifrar un archivo
```bash
openssl enc -aes-256-cbc -salt -in mensaje.txt -out mensaje.enc
```

- Usará **AES** en modo CBC.  
- Pedirá una **contraseña** (clave simétrica).

### Descifrar el archivo
```bash
openssl enc -d -aes-256-cbc -in mensaje.enc -out mensaje_descifrado.txt
```

### Verificar contenido
```bash
cat mensaje_descifrado.txt
```

---

## 🔹 Bloque 3 — Cifrado asimétrico con RSA

### Generar par de claves
```bash
openssl genpkey -algorithm RSA -out priv.pem -pkeyopt rsa_keygen_bits:2048
openssl rsa -in priv.pem -pubout -out pub.pem
```

### Cifrar con clave pública
```bash
echo "Secreto con RSA" > secreto.txt
openssl rsautl -encrypt -inkey pub.pem -pubin -in secreto.txt -out secreto.enc
```

### Descifrar con clave privada
```bash
openssl rsautl -decrypt -inkey priv.pem -in secreto.enc -out secreto_descifrado.txt
cat secreto_descifrado.txt
```

---

## 🔹 Bloque 4 — Firma digital

### Crear un archivo
```bash
echo "Contrato de prueba" > contrato.txt
```

### Firmar con la clave privada
```bash
openssl dgst -sha256 -sign priv.pem -out contrato.sig contrato.txt
```

### Verificar con la clave pública
```bash
openssl dgst -sha256 -verify pub.pem -signature contrato.sig contrato.txt
```

👉 Resultado esperado:  
- `Verified OK` si el archivo es válido.  
- `Verification Failure` si el archivo fue modificado.

---

## 🔹 Bloque 5 — Resumen de Actividades

1. Cada estudiante genera su **par de claves RSA**.  
2. Firma un archivo de texto.  
3. Intercambia su **clave pública** con un compañero.  
4. El compañero verifica la firma recibida.  

👉 Esta dinámica simula cómo funcionan las firmas en correos electrónicos o certificados digitales.

---

## ✅ Resumen rápido de comandos

| Propósito            | Comando |
|----------------------|---------|
| Hash (SHA-256)       | `sha256sum archivo` |
| Cifrar simétrico AES | `openssl enc -aes-256-cbc -in archivo -out archivo.enc` |
| Descifrar AES        | `openssl enc -d -aes-256-cbc -in archivo.enc -out archivo.txt` |
| Generar claves RSA   | `openssl genpkey -algorithm RSA -out priv.pem -pkeyopt rsa_keygen_bits:2048` |
| Extraer clave pública| `openssl rsa -in priv.pem -pubout -out pub.pem` |
| Cifrar con RSA       | `openssl rsautl -encrypt -inkey pub.pem -pubin -in archivo -out archivo.enc` |
| Descifrar con RSA    | `openssl rsautl -decrypt -inkey priv.pem -in archivo.enc -out archivo.txt` |
| Firmar archivo       | `openssl dgst -sha256 -sign priv.pem -out firma.sig archivo` |
| Verificar firma      | `openssl dgst -sha256 -verify pub.pem -signature firma.sig archivo` |

---

