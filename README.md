# toDus Desktop

Cliente de escritorio de toDus para Windows. La aplicacion se distribuye **unicamente como binario** a traves de Releases.

## Descarga

[Ultima version](https://github.com/Daro-IR/todus-desktop/releases/latest)

## Actualizaciones

La app comprueba automaticamente `Daro-IR/todus-desktop` al iniciar y desde **Ajustes > Buscar actualizaciones**. Los instaladores y el manifiesto `latest.yml` se publican en Releases.

**Si tienes 1.1.1:** instala manualmente 1.1.2 una vez. El instalador 1.1.1 no incluye `app-update.yml` y su autoactualizacion falla; desde 1.1.2 la actualizacion automatica funciona (verificada).

## Novedades de 1.1.2

- **Chat personal:** sala fija "Mensajes guardados", busqueda dentro del chat y separador de no leidos.
- **Modo peticion:** pantalla independiente "Peticiones" con Aceptar, Rechazar y Bloquear.
- **Libreta de contactos:** alta, edicion, busqueda normalizada y sincronizacion del roster.
- **Menciones `@` en grupos:** lista de miembros, filtro, navegacion por teclado e insercion.
- **FoxBot (grupos):** moderacion con `/promover`, `/degradar`, `/expulsar` y `/kick` verificados. Los comandos no disponibles en toDus permanecen desactivados y lo indican.
- **Licencia y prueba vinculadas al equipo:** el canje queda firmado con HMAC-SHA256 derivado del equipo; copiar la licencia a otro PC no la activa. Si el recibo no se puede guardar, la prueba no se concede.
- **Correcciones de fiabilidad:** cola saliente persistente, llamadas entrantes antiguas y programacion por ventanas horarias.

## Fox Premium

- Licencia sin conexion de 30 dias. La prueba de 10 dias **la activa el usuario** (no es automatica) y es unica por telefono y equipo.
- Compra dentro de la app con QR de Transfermovil y EnZona, y canje manual o automatico del codigo.
- **Cola de transferencias** persistente: hasta 2 subidas y 2 descargas a la vez, con reintentos.
- Arrastrar archivos al chat y fragmentacion automatica en zip de hasta 145 MB con verificacion SHA-256.
- **Mis subidas**: todas las subidas de la cola van a un grupo privado propio; el boton `+` de la cabecera anade archivos y el gestor guarda el historial (cola y adjuntos normales).
- **Listas .txt compartibles**: selecciona algunas o todas las subidas y genera un `.txt` con nombre, tamano, SHA-256 y enlaces; guardalo o compartelo por toDus.
- **Importar listas**: el gestor de descargas interpreta el formato nuevo, el antiguo `tdf_partes=1` y listas simples de URLs.

Sin Fox Premium la app sigue funcionando con normalidad: solo se bloquean esas funciones premium.

Las URLs de las listas son enlaces firmados del servidor de toDus y pueden caducar; genera una lista nueva si dejan de responder.

## Fiabilidad

- Cola saliente persistente para mensajes: si se corta la conexion, se reintenta sin duplicar.
- Las llamadas entrantes viejas o reenviadas por la cola offline ya no suenan al iniciar la app.

## Estado

- Version actual: **1.1.2**
- Plataforma: Windows x64 (instalador NSIS)
- Icono: toDusFox
- El instalador no esta firmado digitalmente: Windows puede mostrar un aviso de SmartScreen.

## Verificacion

SHA-256 del instalador 1.1.2:

```
C16D398FC8263155F0D8EFCA5EC4869D0B690195EFE1A2FAF3AF471BD494F125
```

---

(c) Dario. Todos los derechos reservados. Este repositorio solo contiene la documentacion y los binarios de distribucion; el codigo fuente se conserva en un repositorio privado.
