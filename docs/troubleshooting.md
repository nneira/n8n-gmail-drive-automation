# 🐛 Troubleshooting - Errores Comunes Resueltos

Esta guía resuelve los 3 errores más comunes al usar el workflow Gmail + Google Drive.

Todos estos errores están explicados en el video tutorial (timestamps incluidos).

---

## ❌ ERROR #1: Attachments no aparecen en Gmail Trigger

### Síntoma:

```
Gmail Trigger ejecuta correctamente
Email detectado ✓
PERO: No aparece información de archivos adjuntos
Binary data vacío o undefined
```

### Causa:

El Gmail Trigger tiene activado "Simplify" que oculta los attachments, y no está configurado para descargarlos.

### Solución (2 pasos):

**Video timestamp:** `03:32` - "Pero acá yo no veo el archivo adjunto, el PDF que mandé"

#### Paso 1: Desmarcar "Simplify"

1. Click en nodo "Gmail Trigger"
2. Busca el switch **"Simplify"** (arriba)
3. **DESMÁRCALO** (debe quedar OFF)
4. Ejecuta de nuevo

**Resultado:** Ahora verás toda la estructura del email (headers, attachments, etc.)

#### Paso 2: Configurar "Download Attachments"

1. En el mismo nodo Gmail Trigger
2. Click en "Add Option"
3. Selecciona **"Download Attachments"**
4. Marca el checkbox como TRUE
5. En "Attachment Prefix", escribe: `attachment_`

**Configuración correcta:**
```json
{
  "options": {
    "downloadAttachments": true,
    "dataPropertyAttachmentsPrefixName": "attachment_"
  }
}
```

**Video timestamp:** `03:45` - Configuración de download attachments

### Verificar que funcionó:

Después de ejecutar, en el output del Gmail Trigger deberías ver:

```json
{
  "json": {
    "subject": "Factura Diciembre",
    "from": { "address": "proveedor@empresa.com" }
  },
  "binary": {
    "attachment_0": {
      "fileName": "factura.pdf",
      "mimeType": "application/pdf",
      "fileSize": 45632,
      "data": "..."
    }
  }
}
```

✅ Si ves `binary.attachment_0`, está funcionando correctamente.

---

## ❌ ERROR #2: Solo sube 1 archivo de múltiples attachments

### Síntoma:

```
Email tiene 3 archivos adjuntos (2 PDFs + 1 imagen)
Gmail Trigger detecta los 3 archivos ✓
PERO: Google Drive Upload solo sube 1 archivo
Los otros 2 se ignoran
```

### Causa:

Google Drive Upload procesa 1 item a la vez. Gmail Trigger devuelve 1 item con 3 attachments binarios, no 3 items separados.

### Solución: Código JavaScript

**Video timestamp:** `05:00` - "Paso 3: Subir MÚLTIPLES archivos (código JavaScript)"

El nodo "Code in JavaScript" convierte 1 item con N attachments en N items (uno por archivo).

**Código completo:**

```javascript
// Procesa TODOS los attachments del email
const newItems = [];

for (const item of items) {
  const binaries = item.binary || {};

  // Recorre cada archivo binario
  for (const [key, binaryData] of Object.entries(binaries)) {
    if (key.startsWith('attachment_')) {
      // Crea un nuevo item por cada attachment
      newItems.push({
        json: {
          fileName: binaryData.fileName,
          mimeType: binaryData.mimeType,
          emailSubject: item.json.subject,
          emailFrom: item.json.from?.address || item.json.from,
          emailDate: item.json.date,
        },
        binary: { attachment: binaryData },
      });
    }
  }
}

return newItems;
```

**Explicación del código:** (Video timestamp `07:03`)

1. `const newItems = []` - Array vacío para almacenar resultados
2. `for (const item of items)` - Recorre cada email
3. `const binaries = item.binary || {}` - Obtiene archivos binarios
4. `for (const [key, binaryData] of Object.entries(binaries))` - Recorre cada attachment
5. `if (key.startsWith('attachment_'))` - Filtra solo attachments (ignora otros binarios)
6. `newItems.push({ ... })` - Crea un item nuevo por cada archivo
7. `return newItems` - Devuelve array con N items

**Resultado:**

```
INPUT (Gmail Trigger):
  1 item con binary.attachment_0, binary.attachment_1, binary.attachment_2

OUTPUT (Código JS):
  3 items separados:
    - Item 1: binary.attachment (archivo 0)
    - Item 2: binary.attachment (archivo 1)
    - Item 3: binary.attachment (archivo 2)

→ Google Drive Upload procesa los 3 items → Sube 3 archivos ✅
```

**Video timestamp:** `08:07` - Resultado: Dos archivos procesados

---

## ❌ ERROR #3: "Missing input data" en Google Drive Upload

### Síntoma:

```
Error: Missing input data
Node: Upload file (Google Drive)
El nodo no encuentra el archivo binario para subir
```

### Causa:

El campo "Binary Property" del nodo Google Drive Upload no coincide con el nombre del binary data.

### Solución:

**1. Verificar el nombre del binary:**

En el output del nodo anterior (Code JavaScript), verifica:

```json
{
  "binary": {
    "attachment": { ... }  ← Este es el nombre
  }
}
```

**2. Configurar Google Drive Upload:**

1. Click en nodo "Upload file"
2. En "Binary Property", escribe: `attachment`
3. NO escribas `attachment_0` ni `attachment_1`

**Configuración correcta:**

```json
{
  "parameters": {
    "inputDataFieldName": "attachment",  ← Sin prefijo ni número
    "name": "={{ $json.fileName }}",
    "driveId": { ... },
    "folderId": { ... }
  }
}
```

**3. Verificar que el prefix del Gmail Trigger coincida:**

```
Gmail Trigger:
  Attachment Prefix: "attachment_"

Code JavaScript:
  Filtra: key.startsWith('attachment_')
  Crea: binary: { attachment: binaryData }  ← Nombre final

Google Drive Upload:
  Binary Property: "attachment"  ← Debe coincidir
```

✅ Si todos los nombres coinciden, el error desaparece.

---

## 🔄 ERROR #4: Workflow no se ejecuta automáticamente

### Síntoma:

```
Workflow activado (toggle ON) ✓
PERO: No ejecuta automáticamente cuando llegan emails
Solo funciona con "Test workflow" manual
```

### Causa:

El Gmail Trigger está configurado en modo "Trigger on Poll" que revisa emails cada X tiempo, pero el intervalo es muy largo o hay problemas con el trigger.

### Solución:

**1. Verificar que el workflow esté activo:**

- Toggle "Active" debe estar en ON (azul)
- Si está OFF (gris), actívalo

**2. Configurar intervalo de polling:**

1. Click en Gmail Trigger
2. En "Poll Times", configura:
   - Mode: "Every Minute" (para testing)
   - Luego puedes cambiar a "Every 5 Minutes" o "Custom"

**3. Verificar credenciales:**

- Gmail OAuth2 debe estar conectada y válida
- Si ves error de autenticación, reconecta la credencial

**4. Verificar logs de ejecución:**

1. Ve a "Executions" (menú izquierdo)
2. Busca ejecuciones automáticas
3. Si aparecen errores, léelos para diagnosticar

---

## ⚠️ ERROR #5: Archivos se suben con nombre incorrecto

### Síntoma:

```
Archivo original: factura_diciembre.pdf
Archivo en Drive: [Object object] o undefined.pdf
```

### Causa:

El campo "Name" del Google Drive Upload está mal configurado o usa sintaxis incorrecta.

### Solución:

**Renombrado con fecha:**

```javascript
{{ $json.emailDate }}_{{ $json.fileName }}

Resultado: 2025-12-26_factura.pdf
```

**Solo nombre original:**

```javascript
{{ $json.fileName }}

Resultado: factura.pdf
```

**Con remitente:**

```javascript
{{ $json.emailFrom }}_{{ $json.fileName }}

Resultado: proveedor@empresa.com_factura.pdf
```

**Video timestamp:** `09:18` - Renombrar archivos con fecha automática

---

## 🔍 ERROR #6: No filtra PDFs correctamente

### Síntoma:

```
IF node detecta TODOS los archivos como TRUE o como FALSE
PDFs e imágenes van a la misma carpeta
```

### Causa:

La condición del nodo IF está mal configurada o compara el valor incorrecto.

### Solución:

**Configuración correcta del IF:**

```json
{
  "conditions": {
    "conditions": [
      {
        "leftValue": "={{ $json.mimeType }}",
        "rightValue": "application/pdf",
        "operator": {
          "type": "string",
          "operation": "equals"
        }
      }
    ]
  }
}
```

**Tipos MIME comunes:**

```
PDFs:        application/pdf
JPEGs:       image/jpeg
PNGs:        image/png
Word:        application/vnd.openxmlformats-officedocument.wordprocessingml.document
Excel:       application/vnd.ms-excel
Excel (nuevo): application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
```

**Video timestamp:** `12:28` - Filtrar solo PDFs con condicional IF

**Para filtrar múltiples tipos:**

Opción 1: Usar OR conditions en el IF
Opción 2: Usar `startsWith` para imágenes:

```javascript
{{ $json.mimeType }}.startsWith('image/')

Detecta: image/jpeg, image/png, image/gif, etc.
```

---

## 🚨 Debugging general

### Cómo ver qué está pasando:

1. **Ejecutar paso a paso:**
   - Click derecho en un nodo → "Execute Node"
   - Verifica el output en el panel derecho

2. **Ver binary data:**
   - En el output, click en "Binary"
   - Verifica fileName, mimeType, fileSize

3. **Inspeccionar JSON:**
   - En el output, click en "JSON"
   - Copia el JSON completo para debugging

4. **Ver logs de n8n:**
   ```bash
   # Si usas Docker:
   docker logs n8n -f

   # Si usas npm:
   n8n start --tunnel
   ```

---
 
