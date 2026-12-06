# WaSocket - Baileys

Librería de WhatsApp Web para Node.js, basada en Baileys. Mantenida por [StellarsWa](https://github.com/StellarsWa).

Funciona por WebSocket, sin navegador, con cifrado de extremo a extremo y soporte multidispositivo.

---

## Contenido

- [Características](#características)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Inicio rápido](#inicio-rápido)
- [Guardar la sesión](#guardar-la-sesión)
- [Enviar mensajes](#enviar-mensajes)
- [Mensajes visibles solo para algunos usuarios](#mensajes-visibles-solo-para-algunos-usuarios)
- [Footer sin botones](#footer-sin-botones)
- [Botones y listas](#botones-y-listas)
- [Reconexión automática](#reconexión-automática)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Aviso legal](#aviso-legal)

---

## Características

- Conexión por código QR o por código de emparejamiento.
- Mensajes de texto, imágenes, video, audio, stickers, documentos, ubicación, contactos, encuestas y álbumes.
- Botones, listas y mensajes interactivos con `footer`.
- Opción `only` para que un mensaje de grupo lo vean solo los usuarios que elijas.
- Menciones, respuestas, reacciones, ediciones y borrado de mensajes.
- Administración de grupos, comunidades y canales.
- Reconexión automática con espera progresiva.
- Almacenamiento de sesión en archivos, en un solo archivo o en SQLite.
- Llamadas (módulo `baileys/voip`).

---

## Requisitos

- Node.js 20 o superior.
- Proyecto en ESM (`"type": "module"` en tu `package.json`).

Dependencias opcionales, según lo que uses:

| Paquete | Para qué sirve |
| --- | --- |
| `sharp`, `jimp` o `@napi-rs/image` | Miniaturas y procesamiento de imágenes |
| `ffmpeg-static`, `ffprobe-static` | Conversión de audio y video |
| `better-sqlite3` | Guardar la sesión en SQLite |
| `ws`, `bufferutil` | Rendimiento del WebSocket |

---

## Instalación

Desde GitHub:

```bash
npm install github:StellarsWa/WaSocket
```

O en tu `package.json`:

```json
{
  "dependencies": {
    "baileys": "github:StellarsWa/WaSocket"
  }
}
```

---

## Inicio rápido

```js
import makeWASocket, { useMultiFileAuthState, DisconnectReason } from 'baileys'

const start = async () => {
  const { state, saveCreds } = await useMultiFileAuthState('./session')

  const sock = makeWASocket({ auth: state })

  sock.ev.on('creds.update', saveCreds)

  sock.ev.on('connection.update', ({ connection, lastDisconnect }) => {
    if (connection === 'open') console.log('Conectado')
    if (connection === 'close') {
      const code = lastDisconnect?.error?.output?.statusCode
      if (code !== DisconnectReason.loggedOut) start()
    }
  })

  sock.ev.on('messages.upsert', async ({ messages }) => {
    const msg = messages[0]
    if (!msg.message || msg.key.fromMe) return
    await sock.sendMessage(msg.key.remoteJid, { text: 'Hola' }, { quoted: msg })
  })
}

start()
```

### Conectar con código de emparejamiento

```js
if (!sock.authState.creds.registered) {
  const code = await sock.requestPairingCode('573001234567')
  console.log('Código:', code)
}
```

Usa el número con código de país y sin signos.

---

## Guardar la sesión

| Función | Dónde guarda |
| --- | --- |
| `useMultiFileAuthState(carpeta)` | Un archivo por llave dentro de una carpeta |
| `useSingleFileAuthState(archivo)` | Un solo archivo |
| `useSqliteAuthState(opciones)` | Base de datos SQLite (requiere `better-sqlite3`) |

Si usas tu propia base de datos, puedes crear un estado de autenticación propio con la misma forma `{ creds, keys }`.

---

## Enviar mensajes

```js
// Texto
await sock.sendMessage(jid, { text: 'Hola' })

// Imagen con pie de foto
await sock.sendMessage(jid, { image: { url: 'https://sitio.com/foto.jpg' }, caption: 'Mira esto' })

// Video
await sock.sendMessage(jid, { video: { url: 'https://sitio.com/video.mp4' } })

// Audio como nota de voz
await sock.sendMessage(jid, { audio: { url: 'https://sitio.com/audio.mp3' }, ptt: true })

// Menciones
await sock.sendMessage(jid, { text: 'Hola @573001234567', mentions: ['573001234567@s.whatsapp.net'] })

// Reacción
await sock.sendMessage(jid, { react: { text: '👍', key: msg.key } })
```

Enviar con `{ url }` evita cargar el archivo completo en memoria.

---

## Mensajes visibles solo para algunos usuarios

La opción `only` limita quién puede ver un mensaje de grupo. Funciona en `sendMessage` y en `relayMessage`.

```js
only: {
  type: 'include',        // 'include' = solo estos | 'exclude' = todos menos estos
  users: ['573001234567@s.whatsapp.net']
}
```

### Ejemplos

Solo un usuario ve el mensaje:

```js
await sock.sendMessage(grupo, { text: 'Tu mano: 6 cartas' }, {
  only: { type: 'include', users: [usuario] }
})
```

Todos lo ven menos un usuario:

```js
await sock.sendMessage(grupo, { text: 'Mensaje para el resto' }, {
  only: { type: 'exclude', users: [usuario] }
})
```

Con `relayMessage`:

```js
await sock.relayMessage(grupo, mensaje, {
  messageId,
  only: { type: 'include', users: [usuario] }
})
```

### Cómo funciona

- Solo se puede usar en grupos. En un chat privado lanza un error.
- Acepta JID de número (`@s.whatsapp.net`) y de LID (`@lid`).
- Si no pones el dispositivo, aplica a todos los dispositivos del usuario.
- Los usuarios no incluidos no reciben el mensaje ni el aviso de "esperando mensaje".
- Un usuario no autorizado no puede obtenerlo pidiendo un reenvío.
- La lista de autorizados se guarda en memoria durante 24 horas.

### Errores comunes

| Error | Causa |
| --- | --- |
| `only can only be used with group messages` | Se usó en un chat privado |
| `only.type must be 'include' or 'exclude'` | Tipo inválido |
| `only.users cannot be empty when type is 'include'` | Lista vacía con `include` |
| `The recipient selection matched no group devices` | Ningún usuario de la lista está en el grupo |

---

## Footer sin botones

Para mostrar un texto pequeño debajo del mensaje sin ningún botón, envía `nativeFlow` vacío junto con `footer`:

```js
await sock.sendMessage(grupo, {
  text: 'Tu mano » 6 cartas',
  footer: 'ⓘ Sólo tú puedes ver este mensaje.',
  nativeFlow: []
}, {
  only: { type: 'include', users: [usuario] }
})
```

Si tu mensaje es solo texto y no necesitas un footer real, puedes simularlo con una cita:

```js
text: 'Tu mano » 6 cartas\n\n> Tienes *1 minuto* para jugar.'
```

---

## Botones y listas

La propiedad `footer` va junto al texto y funciona con todos los formatos de abajo.

### Botones de respuesta

```js
await sock.sendMessage(jid, {
  text: 'Elige una opción',
  footer: 'Pie del mensaje',
  buttons: [
    { id: 'si', text: 'Sí' },
    { id: 'no', text: 'No' }
  ]
})
```

### Lista

```js
await sock.sendMessage(jid, {
  text: 'Elige una carta',
  title: 'Tu mano',
  footer: 'Tienes 1 minuto',
  buttonText: 'Ver cartas',
  sections: [{
    title: 'Cartas',
    rows: [
      { title: 'B6', rowId: 'b6' },
      { title: 'B7', rowId: 'b7' }
    ]
  }]
})
```

### Botones de plantilla

```js
await sock.sendMessage(jid, {
  text: 'Visítanos',
  footer: 'StellarsWa',
  templateButtons: [
    { id: 'ok', text: 'Aceptar' },
    { url: 'https://sitio.com', text: 'Abrir web' },
    { call: '573001234567', text: 'Llamar' }
  ]
})
```

### Mensaje interactivo

```js
await sock.sendMessage(jid, {
  text: 'Tu código',
  footer: 'Toca para copiar',
  nativeFlow: [
    { copy: 'R5', text: 'Copiar código' }
  ]
})
```

WhatsApp cambia con frecuencia qué botones muestra en grupos. Prueba cada formato en tu cuenta antes de usarlo en producción.

---

## Reconexión automática

```js
import { makeAutoReconnectSocket } from 'baileys'
```

Reintenta la conexión con espera progresiva y se detiene si la sesión se cerró, fue rechazada o fue reemplazada por otro dispositivo.

---

## Estructura del proyecto

```
lib/
  Socket/     conexión, envío y recepción de mensajes, grupos, canales
  Signal/     cifrado de extremo a extremo
  Utils/      mensajes, medios, autenticación, utilidades
  Store/      almacenamiento en memoria
  Types/      tipos y constantes
  WABinary/   codificación del protocolo
  WAUSync/    consultas de usuarios y dispositivos
  Voip/       llamadas
WAProto/      definiciones del protocolo
```

---

## Aviso legal

Este proyecto no está afiliado, asociado, autorizado ni respaldado por WhatsApp ni por Meta. Úsalo con responsabilidad: el envío de mensajes masivos o no solicitados puede provocar el bloqueo de tu número.

Licencia MIT.