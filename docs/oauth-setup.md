# 🔐 OAuth 2.0 Setup - Gmail + Google Drive

**IMPORTANTE:** Este workflow NO funcionará sin OAuth 2.0 configurado correctamente.

## ⚠️ Prerequisito obligatorio

Debes completar estos 2 videos EN ORDEN antes de usar este workflow:

---

## 📺 Parte 1: OAuth Setup Gmail (7 minutos)

**Video:** [Conectar n8n con Gmail usando OAuth 2.0](https://youtu.be/s1HoX4W1hvw)

### Qué aprenderás:

1. Crear proyecto en Google Cloud Console
2. Habilitar Gmail API
3. Configurar pantalla de consentimiento OAuth
4. Crear credenciales OAuth 2.0 (Client ID + Secret)
5. Agregar usuario de prueba
6. Conectar n8n con Gmail

### Timestamps clave:

- `00:00` - Por qué necesitas OAuth (vs API Key)
- `00:42` - Crear proyecto Google Cloud
- `02:15` - Habilitar Gmail API
- `03:30` - Configurar pantalla de consentimiento
- `04:45` - Crear Client ID y Client Secret
- `06:10` - Conectar n8n con credenciales

**Resultado:** Credencial "Gmail OAuth2" funcionando en n8n

---

## 📺 Parte 2: OAuth Setup Drive/Sheets (3.5 minutos)

**Video:** [Configurar Google Drive, Sheets, Calendar OAuth](https://youtu.be/mndPg8wGVNQ)

### Qué aprenderás:

1. Habilitar Google Drive API (mismo proyecto)
2. Habilitar Google Sheets API
3. Habilitar Google Calendar API
4. Habilitar Google Tasks API
5. Agregar scopes necesarios
6. Conectar n8n con Google Drive

### APIs a habilitar:

- ✅ Google Drive API
- ✅ Google Sheets API
- ✅ Google Calendar API (opcional)
- ✅ Google Tasks API (opcional)

**Resultado:** Credencial "Google Drive OAuth2" funcionando en n8n

---

## 🔧 Configuración en este workflow

Una vez completados ambos videos, configura las credenciales en los nodos:

### Gmail Trigger

```
Nodo: Gmail Trigger
Credencial: Gmail OAuth2 (de Parte 1)
Permisos necesarios:
  - gmail.readonly
  - gmail.modify (si quieres marcar como leído)
```

### Google Drive Upload

```
Nodo: Upload file (ambos)
Credencial: Google Drive OAuth2 (de Parte 2)
Permisos necesarios:
  - drive.file (solo archivos creados por n8n)
  - drive (acceso completo - recomendado)
```

---

## 🐛 Errores comunes OAuth

### Error: "API has not been enabled"

**Problema:** No habilitaste Gmail API o Drive API en Google Cloud.

**Solución:**
1. Ve a [Google Cloud Console](https://console.cloud.google.com)
2. Selecciona tu proyecto
3. "APIs & Services" → "Library"
4. Busca "Gmail API" → Click "Enable"
5. Repite con "Google Drive API"

**Video:** Min 2:15 (Parte 1) y Min 1:00 (Parte 2)

---

### Error: "Access blocked: This app's request is invalid"

**Problema:** Falta configurar la pantalla de consentimiento OAuth.

**Solución:**
1. Google Cloud Console → "OAuth consent screen"
2. Completa campos obligatorios:
   - App name: "n8n Gmail Automation"
   - User support email: tu email
   - Developer contact: tu email
3. Guarda y continúa

**Video:** Min 3:30 (Parte 1)

---

### Error: "invalid_grant" al conectar

**Problema:** El token OAuth expiró o fue revocado.

**Solución:**
1. En n8n, borra la credencial existente
2. Crea una nueva credencial OAuth
3. Vuelve a autorizar con Google
4. Verifica que el usuario de prueba esté agregado

**Video:** Min 6:10 (Parte 1)

---

### Error: "User not added to test users"

**Problema:** Tu email no está en la lista de usuarios de prueba.

**Solución:**
1. Google Cloud Console → "OAuth consent screen"
2. Scroll down a "Test users"
3. Click "+ Add Users"
4. Agrega tu email de Gmail
5. Guarda

**Video:** Min 4:00 (Parte 1)

---

## 🔐 Scopes necesarios

Para que este workflow funcione correctamente, necesitas estos scopes OAuth:

### Gmail API:
```
https://www.googleapis.com/auth/gmail.readonly
https://www.googleapis.com/auth/gmail.modify (opcional)
```

### Google Drive API:
```
https://www.googleapis.com/auth/drive
https://www.googleapis.com/auth/drive.file
```

n8n agrega estos scopes automáticamente cuando configuras las credenciales.

---

## 🎓 Recursos adicionales

- **Google Cloud Console:** https://console.cloud.google.com
- **n8n OAuth Docs:** https://docs.n8n.io/integrations/builtin/credentials/google/
- **Gmail API Scopes:** https://developers.google.com/gmail/api/auth/scopes
- **Drive API Scopes:** https://developers.google.com/drive/api/guides/api-specific-auth

---

## 💬 Soporte

Si sigues teniendo problemas con OAuth después de ver ambos videos:

1. Revisa [troubleshooting.md](./troubleshooting.md)
2. Comenta en el video de YouTube con timestamp específico
3. Abre un issue en GitHub con detalles del error

---

**Recuerda:** OAuth 2.0 es el único método soportado para Google APIs desde 2021. Las API Keys ya no funcionan para Gmail/Drive.
