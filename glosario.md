# 📖 Glosario de Conceptos de Criptografía

Este glosario acompaña al Taller de Criptografía. Reúne definiciones simples pero técnicas de los términos vistos en la práctica.

---

## 🔑 Algoritmos y Técnicas

### **Cifrado simétrico**
Método de cifrado donde la **misma clave** se usa tanto para cifrar como para descifrar.  
Ejemplo: **AES**.

---

### **Cifrado asimétrico**
Método que utiliza un **par de claves**:  
- Clave **pública**: se comparte.  
- Clave **privada**: se mantiene secreta.  
Ejemplo: **RSA**.

---

### **Hashing**
Función que toma un mensaje de cualquier tamaño y produce una **huella digital** (valor fijo).  
- Es **irreversible**.  
- Útil para comprobar integridad o almacenar contraseñas.  
Ejemplo: **SHA-256**.

---

### **AES (Advanced Encryption Standard)**
Estándar de cifrado simétrico muy utilizado.  
- Puede usarse en diferentes longitudes de clave: 128, 192 y 256 bits.  
- Modo **AES-GCM**: provee **confidencialidad** y **autenticidad**.

---

### **RSA**
Algoritmo de cifrado asimétrico basado en la dificultad de factorizar números primos grandes.  
- Permite **cifrado**, **intercambio de claves** y **firmas digitales**.  
- Claves comunes: 2048 o 4096 bits.

---

### **Firma digital**
Mecanismo que garantiza que un mensaje:  
1. **Proviene del emisor real** (autenticidad).  
2. **No fue modificado** (integridad).  

Se crea aplicando un **hash** y luego cifrando ese hash con la **clave privada** del emisor.

---

## 🧂 Seguridad en contraseñas

### **Salt**
Valor aleatorio que se añade a una contraseña antes de aplicar una función hash.  
- Previene ataques de tablas precomputadas (rainbow tables).  
- Hace que cada hash sea **único**, incluso si dos usuarios usan la misma contraseña.

---

### **bcrypt**
Función de hashing diseñada para contraseñas.  
- Usa **salt** de forma automática.  
- Permite ajustar el **costo computacional** (más rondas = más seguro).  
- Resistente a ataques de fuerza bruta.

---

### **Argon2**
Algoritmo moderno de hashing para contraseñas.  
- Ganador del **Password Hashing Competition (PHC)** en 2015.  
- Más configurable que bcrypt (memoria, tiempo, paralelismo).  
- Muy usado en aplicaciones modernas para almacenar credenciales.

---

## 📂 Conceptos adicionales

### **Clave**
Dato secreto usado para cifrar o descifrar información.  
- **Simétrica**: una sola clave para ambos procesos.  
- **Asimétrica**: par de claves (pública/privada).

---

### **Nonce (Number used once)**
Valor único que se usa solo una vez en un proceso criptográfico.  
- En AES-GCM evita repetir secuencias de cifrado.  
- Garantiza seguridad en mensajes múltiples.

---

### **Tag de autenticación**
Valor generado en cifrados autenticados (ej. AES-GCM).  
- Asegura que el mensaje **no fue alterado**.  
- Se usa junto con el ciphertext para validar integridad.

---

### **Integridad**
Propiedad que asegura que los datos no han sido modificados de forma no autorizada.  
- Ejemplo: comprobar un hash al descargar un archivo.

---

### **Confidencialidad**
Propiedad que asegura que solo las personas autorizadas pueden acceder a la información.  
- Se logra con cifrado.

---

### **Autenticidad**
Garantía de que el emisor de un mensaje es realmente quien dice ser.  
- Ejemplo: verificación de firmas digitales.

---

# ✅ Resumen visual
- **Hash** → Huella digital única.  
- **Salt** → Aleatoriedad para fortalecer contraseñas.  
- **AES (simétrico)** → Cifrado rápido y seguro.  
- **RSA (asimétrico)** → Claves públicas/privadas.  
- **Firma digital** → Autenticidad + integridad.  
- **bcrypt / Argon2** → Hashing especializado en contraseñas.  

---
