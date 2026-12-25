# toDus Desktop

Cliente de escritorio de toDus para Windows. La aplicacion se distribuye **unicamente como binario** a traves de Releases.

## Descarga

[Ultima version](https://github.com/Daro-IR/todus-desktop/releases/latest)

## Actualizaciones

La app comprueba automaticamente `Daro-IR/todus-desktop` al iniciar y desde **Ajustes > Buscar actualizaciones**. Los instaladores y el manifiesto `latest.yml` se publican en Releases. Los usuarios de 1.1.2 o posterior pueden actualizar desde la propia app; si vienes de 1.1.1, instala manualmente una vez porque ese instalador no incluye `app-update.yml`.

## Novedades de 1.1.4

- **FoxBot - panel corregido:** el panel siempre queda dentro de la ventana, con la cabecera y el pie fijos, barra lateral de desplazamiento visible y boton fijo **Salir** arriba a la derecha. En ventanas estrechas usa toda la ventana si el area de trabajo no esta visible.
- Incluye todas las novedades de 1.1.3.

## Novedades de 1.1.3

- **Planes y codigos v3:** Premium (75 CUP, mascara 1), Proxy + Bot (40 CUP, mascara 2), General (100 CUP, mascara 3) y Completar a General (25 CUP, mascara 2). Los codigos v2 heredados se interpretan como Premium y los codigos v1 se rechazan desde el 31/12/2026 a las 00:00 UTC.
- **Revocacion firmada por plan:** la app revisa `revoked.json` (firma Ed25519) cada 6 horas, conserva la ultima copia valida y pausa Premium/Proxy/FoxBot sin borrar la configuracion. Sin red no hay revocacion en tiempo real.
- **Proxy Premium:** Ajustes > Fox Premium > Conexion y Proxy. Perfiles SOCKS5/HTTP/HTTPS CONNECT, prueba real, latencia, prioridades, failover con limites, monitor e historial. Cubre Chromium, `fetch` del proceso principal y XMPP; WebRTC y el autoactualizador siguen directos.
- **Seguridad del Proxy:** perfiles y credenciales cifrados con `safeStorage`/DPAPI (`proxy.enc`); el renderer nunca recibe contrasenas; exportacion sin secretos e importacion validada sin ejecutar codigo. Al vencer la licencia se corta el Proxy pero no se borra nada.
- **FoxBot:** oleada 2 (avisos, aprobados, filtros y registro), `/report` y canal con grupo vinculado (Fase B: deteccion, lectura, edicion con bloque, reenvio y desvinculacion). La oleada 2 esta cubierta por pruebas simuladas, no por una sesion real; el canal vinculado tiene prueba real del servicio y confirmacion visual en la app oficial, con la limitacion de que el cliente no refresca ediciones en vivo para quien ya tenia la publicacion.
- **Generador offline:** planes canonicos fijos, migracion automatica del perfil anterior y autoseleccion tolerante al importar pedidos.
- **Correcciones:** `pago.json` vuelve a aplicarse para elegir QR y monto; copy del plan ajustado a cuatro funciones; el menu de comandos de FoxBot usa familias desplazables y `/report` cita el mensaje original.

## Fox Premium

- Licencia sin conexion. La prueba de 10 dias **la activa el usuario** (no es automatica) y es unica por telefono y equipo.
- Compra dentro de la app con QR de Transfermovil y EnZona, y canje manual o automatico del codigo.
- **Cola de transferencias** persistente: hasta 2 subidas y 2 descargas a la vez, con reintentos.
- Arrastrar archivos al chat y fragmentacion automatica en zip de hasta 145 MB con verificacion SHA-256.
- **Mis subidas**: todas las subidas de la cola van a un grupo privado propio; el boton `+` de la cabecera anade archivos y el gestor guarda el historial.
- **Listas .txt compartibles**: selecciona algunas o todas las subidas y genera un `.txt` con nombre, tamano, SHA-256 y enlaces.
- **Importar listas**: el gestor de descargas interpreta el formato nuevo, el antiguo `tdf_partes=1` y listas simples de URLs.

Sin Fox Premium la app sigue funcionando con normalidad: solo se bloquean las funciones premium.

Las URLs de las listas son enlaces firmados del servidor de toDus y pueden caducar; genera una lista nueva si dejan de responder.

## Fiabilidad

- Cola saliente persistente para mensajes: si se corta la conexion, se reintenta sin duplicar.
- Las llamadas entrantes viejas o reenviadas por la cola offline ya no suenan al iniciar la app.
- Migracion automatica de codigos y recibos heredados; los datos de configuracion, contactos e historial se conservan.

## Estado

- Version actual: **1.1.4**
- Plataforma: Windows x64 (instalador NSIS)
- Icono: toDusFox
- El instalador no esta firmado digitalmente: Windows puede mostrar un aviso de SmartScreen.

## Verificacion

SHA-256 del instalador 1.1.4:

```
1DF278264812FB79136C278B1DD51C3E0AC9869D76F995C0F0992D4A36EF9210
```

SHA-256 del blockmap 1.1.4:

```
0BEB7E888C835E85BB34E062AD5ECEA45CB2669B89E10696B1CD1DDDAECAA769
```

SHA-256 de `latest.yml` 1.1.4:

```
B92FBA7BE53059423C5A8E63CD85027F2C4EB30D3F4FA3FDFA5022C45D3CCD31
```

---

(c) Dario. Todos los derechos reservados. Este repositorio solo contiene la documentacion, la lista de revocacion y los binarios de distribucion; el codigo fuente se conserva en un repositorio privado.
