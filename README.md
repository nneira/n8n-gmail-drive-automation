# 📧 → 📁 n8n Gmail + Google Drive Automation

Automatización completa para procesar emails de Gmail y guardar attachments en Google Drive con clasificación inteligente.

**Video tutorial:** [n8n Gmail con Google Drive: Automatización Completa](https://youtu.be/kFDe-ZBuUvw?si=89VYlle3QSrq8G1N])

## 🎯 Qué hace este workflow

Este workflow de n8n detecta emails con archivos adjuntos en Gmail y los sube automáticamente a Google Drive, organizándolos por tipo:

- **PDFs** → Carpeta "facturas"
- **Imágenes** → Carpeta "imagenes"
- **Múltiples attachments** → Procesa todos los archivos del email
- **Renombrado automático** → `fecha_nombreArchivo.ext`

## ⚙️ Arquitectura del workflow

```
Gmail Trigger
    ↓
Code JavaScript (procesa múltiples attachments)
    ↓
IF (filtra por mimeType)
    ├─ TRUE (application/pdf) → Upload a "facturas"
    └─ FALSE (otros tipos) → Upload a "imagenes"
```

## 🔧 Prerequisitos OBLIGATORIOS

**IMPORTANTE:** Este workflow NO funcionará si no tienes OAuth 2.0 configurado.

Debes completar estos 2 videos ANTES de continuar:

1. **OAuth Gmail** (7 min): [https://youtu.be/s1HoX4W1hvw](https://youtu.be/s1HoX4W1hvw)
   - Crear proyecto Google Cloud
   - Configurar Gmail API
   - Crear credenciales OAuth 2.0

2. **OAuth Drive/Sheets** (3.5 min): [https://youtu.be/mndPg8wGVNQ](https://youtu.be/mndPg8wGVNQ)
   - Habilitar Google Drive API
   - Agregar scopes necesarios

Si ya tienes OAuth configurado, continúa con la instalación.

## 📦 Instalación

### 1. Descargar el workflow

```bash
git clone https://github.com/nneira/n8n-gmail-drive-automation.git
cd n8n-gmail-drive-automation
```

O descarga directamente: [`gmail_drive.json`](./gmail_drive.json)

### 2. Importar en n8n

1. Abre tu instancia de n8n (local o clou d)
2. Click en **"Import from File"**
3. Selecciona `gmail_drive.json`
4. El workflow se importará con 5 nodos

### 3. Configurar credenciales

**Gmail Trigger:**
- Click en el nodo "Gmail Trigger"
- Selecciona tu credencial OAuth Gmail configurada
- Si no aparece, ve a [docs/oauth-setup.md](./docs/oauth-setup.md)

**Google Drive Upload (ambos nodos):**
- Click en "Upload file" (PDFs)
- Selecciona tu credencial OAuth Drive
- Repite para "Upload file1" (Imágenes)

### 4. Crear carpetas en Google Drive

Crea manualmente estas carpetas en Google Drive:
- `facturas` (para PDFs)
- `imagenes` (para otros archivos)

Luego configura los IDs de carpeta en cada nodo Upload:

**Para obtener el ID de carpeta:**
1. Abre la carpeta en Google Drive
2. Copia la URL: `https://drive.google.com/drive/folders/1xMLzQ-ZHT-aUst4knkvJCLgCWQuUYGy1`
3. El ID es: `1xMLzQ-ZHT-aUst4knkvJCLgCWQuUYGy1`

### 5. Activar el workflow

1. Click en el toggle "Active" (arriba a la derecha)
2. El workflow comenzará a detectar emails cada 1 minuto

## 🧪 Probar el workflow

### Test básico:

1. Envía un email a tu cuenta Gmail con un archivo PDF adjunto
2. Espera 1 minuto (intervalo del trigger)
3. Verifica que el PDF aparezca en `Drive/facturas/`
4. Nombre del archivo: `2025-12-26_factura.pdf`

### Test avanzado (múltiples archivos):

1. Envía email con 2+ archivos adjuntos (PDF + imagen)
2. Verifica que:
   - PDF → `facturas/`
   - Imagen → `imagenes/`
   - Ambos renombrados con fecha

## 📝 Casos de uso reales

### 1. Guardar facturas automáticamente
```
Email de proveedor con factura.pdf
    → Gmail Trigger detecta
    → Código JS procesa attachment
    → IF verifica mimeType = application/pdf
    → Upload a Drive/facturas/2025-12-26_factura.pdf
```

### 2. Backup de imágenes importantes
```
Email con screenshot.png + documento.pdf
    → Código JS genera 2 items (uno por archivo)
    → IF procesa cada item:
        → PDF → facturas/
        → PNG → imagenes/
```

### 3. Organización automática por tipo MIME
```javascript
// En el nodo IF, puedes filtrar por:
mimeType === "application/pdf"          // PDFs
mimeType === "image/jpeg"               // JPEGs
mimeType === "image/png"                // PNGs
mimeType === "application/vnd.ms-excel" // Excel
```

## 🐛 Troubleshooting

### Error: "Attachments no aparecen"

**Problema:** El Gmail Trigger no descarga los archivos adjuntos.

**Solución:**
1. Click en nodo "Gmail Trigger"
2. Desmarca **"Simplify"** (switch superior)
3. En "Options" → Habilita **"Download Attachments"**
4. Configura prefix: `attachment_`

### Error: "Solo sube 1 archivo de múltiples"

**Problema:** Email tiene 3 PDFs pero solo sube uno.

**Solución:** Ya está resuelto en el código JavaScript del workflow:

```javascript
// Este código recorre TODOS los attachments
for (const [key, binaryData] of Object.entries(binaries)) {
  if (key.startsWith('attachment_')) {
    newItems.push({ ... });
  }
}
```

### Error: "Missing input data"

**Problema:** Google Drive Upload no encuentra el archivo binario.

**Solución:**
- Verifica que el campo "Binary Property" sea: `attachment`
- Asegúrate que el prefix del Gmail Trigger sea: `attachment_`

**Más soluciones:** [docs/troubleshooting.md](./docs/troubleshooting.md)

## 📚 Explicación del código JavaScript

El nodo "Code in JavaScript" procesa múltiples attachments:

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

**Por qué es necesario:**
- Gmail Trigger devuelve 1 item con N attachments
- Google Drive Upload solo sube 1 archivo por ejecución
- Este código convierte 1 item → N items (uno por archivo)

## 🔄 Cómo escalar este workflow

### Agregar más tipos de archivo:

Modifica el nodo IF para agregar condiciones:

```
IF mimeType === "application/pdf"
    → facturas/
ELSE IF mimeType.startsWith("image/")
    → imagenes/
ELSE IF mimeType === "application/vnd.ms-excel"
    → excel/
ELSE
    → otros/
```

### Notificar cuando se suba un archivo:

Agrega un nodo "Slack" o "Telegram" después de Upload:

```
Upload file
    ↓
Send Slack Message: "PDF subido: {{ $json.fileName }}"
```

### Filtrar por remitente:

Agrega un IF antes del código JavaScript:

```javascript
if (item.json.from.address === "proveedor@empresa.com") {
  // Solo procesa emails de este remitente
}
```

## 📁 Estructura del repositorio

```
n8n-gmail-drive-automation/
├── README.md                    # Este archivo
├── gmail_drive.json             # Workflow completo
├── docs/
│   ├── oauth-setup.md           # Guía OAuth (referencias a videos)
│   └── troubleshooting.md       # Errores comunes resueltos
├── examples/
│   ├── facturas-automaticas.md  # Caso de uso: Facturas
│   ├── backup-imagenes.md       # Caso de uso: Backup
│   └── filtrar-por-remitente.md # Caso de uso avanzado
└── LICENSE                      # MIT License
```

## 🎓 Serie completa n8n + Google APIs

1. **OAuth Gmail** (7 min): https://youtu.be/s1HoX4W1hvw
2. **OAuth Drive/Sheets** (3.5 min): https://youtu.be/mndPg8wGVNQ
3. **Instalar n8n gratis** (guía): https://youtu.be/owKxpe9QcLM
4. **Gmail + Drive Automation** (17 min): Este video (agregar URL al publicar)
5. **Gmail + IA** (próximamente): Respuestas automáticas con Claude/ChatGPT

## 🤝 Contribuir

Si encuentras errores o mejoras:

1. Fork este repositorio
2. Crea un branch: `git checkout -b feature/mejora`
3. Commit: `git commit -m "Descripción"`
4. Push: `git push origin feature/mejora`
5. Abre un Pull Request

## 📧 Soporte

- **Issues:** [GitHub Issues](https://github.com/nneira/n8n-gmail-drive-automation/issues)
- **Email:** hola@nicolasneira.com
- **Canal YouTube:** [@NicolasNeiraGarcia](https://youtube.com/@NicolasNeiraGarcia)

## 📄 Licencia

MIT License - Ver [LICENSE](./LICENSE) para más detalles.

---
 

**Autor:** [Nicolás Neira](https://nicolasneira.com) | [GitHub](https://github.com/nneira)
