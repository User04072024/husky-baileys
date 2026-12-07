# Husky Baileys

API de WhatsApp Web para el bot de Husky, con soporte de fondo y tema de grupo.

## Instalacion

    npm i github:User04072024/husky-baileys#v0.1.0

Requiere Node 20 o superior.

## Fondo y tema de grupo

Funciones: setGroupWallpaper(sock, jid, buffer, { scope: 'everyone', dimLevel: 0 }), setGroupColorScheme(sock, jid, id, { scope: 'everyone', allowUnverifiedPartialUpdate: true }) y resetGroupWallpaper(sock, jid, { scope: 'everyone' }). El scope 'me' no esta soportado.

## Creditos y licencia

Basado en @itsliaaa/baileys y Baileys (WhiskeySockets). Licencia MIT, ver LICENSE.
