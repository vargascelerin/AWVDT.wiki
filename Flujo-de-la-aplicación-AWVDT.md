# 🎬 Escena 1: usuario ingresa al ecommerce
👤 Usuario abre el navegador → escribe: `localhost:5000`

**Lo que pasa por dentro:**
1. El navegador pide la página al servidor Flask (`app.py`)
2. Flask dice: "Ah, quieres la página principal? Toma, aquí está `index.html`"
3. El navegador muestra la página bonita con productos

---

## 🎬 Escena 2: Aparecen los productos

**Lo que ve el usuario:**
```
🏠 Página principal con 6 productos:
- Proteína Whey $899
- Creatina $349
- etc...
```

**Lo que pasa por dentro:**
1. El HTML dice: "Oye JavaScript, cárgame los productos"
2. JavaScript pregunta a Flask: "Dame los productos" (hace `fetch` a `/api/products`)
3. Flask responde: "Aquí tienes una lista de 6 productos" (en formato JSON, como una lista de Excel)
4. JavaScript toma esa lista y **la convierte en cajitas bonitas** (cards) en la página

---

## 🎬 Escena 3: Usuario va a su perfil

**Lo que ve el usuario:**
```
👤 Click en "Mi Perfil" → Ve:
- Su información (nombre, email)
- Sus facturas disponibles:
  * factura01.pdf
  * factura02.pdf
  * factura03.pdf
```

**Lo que pasa:**
Flask muestra la página `profile.html` que tiene una lista de facturas.

---

## 🎬 Escena 4: Usuario descarga una factura (NORMAL)

**Lo que ve el usuario:**
```
📄 Usuario escribe: factura01.pdf
👆 Click en "Descargar"
✅ Se descarga el PDF
```

**Lo que pasa por dentro:**
1. JavaScript lee lo que escribiste: `factura01.pdf`
2. Le dice a Flask: "Dame el archivo `factura01.pdf`" → `GET /download-invoice?file=factura01.pdf`
3. Flask va a la carpeta `invoices/` y busca ese archivo
4. Flask dice: "Aquí está, toma tu PDF"
5. El navegador descarga el archivo

---

## 💀 Escena 5: LA VULNERABILIDAD - Directory Traversal

**Lo que ve el hacker:**
```
📄 En lugar de escribir: factura01.pdf
💀 El hacker escribe: ../secreto.txt
👆 Click en "Descargar"
🔥 Se descarga el archivo SECRETO!
```

**Lo que pasa por dentro (VULNERABLE):**
1. JavaScript lee: `../secreto.txt`
2. Le dice a Flask: "Dame el archivo `../secreto.txt`"
3. Flask **NO REVISA** si está permitido
4. Flask busca: `invoices/../secreto.txt`
   - Esto significa: "Ve a `invoices/`, luego RETROCEDE un directorio (`../`) y busca `secreto.txt`"
   - Resultado: `./secreto.txt` ← ¡Ya NO está en `invoices`!
5. Flask dice: "Aquí está" y entrega el archivo secreto
6. 💀 El hacker obtiene información confidencial

---

## 🛡️ Escena 6: LA SOLUCIÓN - Versión Segura

**Lo que pasa con `app_seguro.py`:**
```
💀 Hacker escribe: ../secreto.txt
👆 Click en "Descargar"
❌ Error 403: Acceso Denegado
```

**Lo que pasa por dentro (SEGURO):**
1. JavaScript lee: `../secreto.txt`
2. Le dice a Flask seguro: "Dame el archivo `../secreto.txt`"
3. Flask seguro **SÍ REVISA**:
   - "Espera... ¿este archivo está dentro de `invoices/`?"
   - "No, está fuera. ¡BLOQUEADO!"
4. Flask responde: "403 Forbidden - No puedes acceder a eso"
5. ✅ El hacker NO obtiene nada

---

## 🎯 Resumen Ultra Simple

### La App Normal (sin exploit):
```
Usuario → Ve productos → Va a perfil → Descarga su factura
```

### La Vulnerabilidad:
```
Hacker → Va a perfil → En lugar de "factura01.pdf" escribe "../secreto.txt"
→ Flask NO verifica → Le da el archivo secreto
```

### El símbolo `../` significa:
**"Retrocede un directorio"** - Como presionar el botón "Atrás" en el explorador de archivos.

**Ejemplo:**
- Estás en: `invoices/`
- Escribes: `../secreto.txt`
- Terminas en: `./secreto.txt` (un nivel arriba)

---

## 📂 Analogía Visual con Carpetas

<pre style="white-space: pre; overflow-x: auto; font-family: monospace;">
📁 Mi Computadora
  ├── 📁 invoices/           ← Carpeta permitida
  │   ├── factura01.pdf      ✅ OK
  │   ├── factura02.pdf      ✅ OK
  │   └── factura03.pdf      ✅ OK
  │
  ├── secreto.txt            💀 NO debería ser accesible
  ├── app.py                 💀 NO debería ser accesible
  └── requirements.txt       💀 NO debería ser accesible
</pre>