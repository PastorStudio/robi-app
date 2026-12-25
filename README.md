# Robi

Tu asistente con cara. Le hablas desde el teléfono o la computadora, conversa contigo y maneja tu computadora con tu permiso.

Cada instalación es independiente: Robi vive en tu computadora, no hay un servidor central y nadie más tiene acceso a ella.

## Descargar

| Tu equipo | Descarga |
| --- | --- |
| Mac | [Robi para Mac](https://github.com/PastorStudio/robi-app/releases/latest/download/Robi-Mac.zip) |
| Windows | [Robi para Windows](https://github.com/PastorStudio/robi-app/releases/latest/download/Robi-Windows.exe) (versión de prueba) |
| Linux (Ubuntu o Debian) | [Robi para Linux](https://github.com/PastorStudio/robi-app/releases/latest/download/Robi-Linux.deb) |
| Android | [Robi para Android](https://github.com/PastorStudio/robi-app/releases/latest/download/Robi-Android.apk) |
| iPhone | [Robi para iPhone](https://github.com/PastorStudio/robi-app/releases/latest/download/Robi-iPhone.ipa) (versión de prueba, se instala con AltStore) |

Instala primero la computadora y después el teléfono.

## Novedades de la 1.35

- **Windows:** Robi ya puede ejecutar comandos de la terminal con ChatGPT, con tus permisos.
- **iPhone:** widgets con tus recordatorios, listas y cuentas de días; atajo de Siri «Hablar con Robi»; lista de permisos en Ajustes; y la opción de que atienda por su nombre mientras usas otra aplicación.
- **iPhone:** ya se conecta fuera de casa por Tailscale.
- Cada teléfono puede ser un robot con su propio nombre dentro del equipo.

## Qué necesitas

- **Mac:** macOS 13 o posterior. En los Mac con chip de Apple, el sistema puede pedir instalar Rosetta: acéptalo.
- **Windows:** Windows de 64 bits.
- **Linux:** Ubuntu o Debian de 64 bits, con escritorio X11.
- **Android:** Android 11 o posterior.
- **iPhone:** iOS 17 o posterior, y una Mac o un Windows para instalar AltStore.
- **Tu propia suscripción** de Claude o de ChatGPT. Robi no trae ninguna cuenta incluida y no te pide claves. Con Claude necesitas además tener instalado Claude Code en la computadora; Robi te muestra los pasos.

## Instalar

Robi todavía no está registrado en las tiendas de Apple, Microsoft ni Google. Por eso tu equipo muestra un aviso la primera vez.

### Mac

1. Abre el archivo descargado y arrastra Robi a la carpeta Aplicaciones.
2. Ábrelo. Cuando salga el aviso, ciérralo.
3. Ve a Ajustes del Sistema, Privacidad y seguridad, y toca «Abrir igualmente».

### Windows

1. Abre el archivo descargado.
2. Si sale una pantalla azul, toca «Más información» y luego «Ejecutar de todas formas».

### Linux

En la carpeta donde quedó la descarga:

```bash
sudo apt install ./Robi-Linux.deb
```

### Android

1. Abre el archivo descargado.
2. Si el teléfono lo pide, permite instalar aplicaciones desde tu navegador.

### iPhone

La app de iPhone no está en la App Store. Se instala con [AltStore](https://altstore.io), que usa tu propia cuenta de Apple.

1. Instala AltStore en el iPhone siguiendo los pasos de su página.
2. Descarga Robi en el iPhone y guárdalo en Archivos.
3. En AltStore, entra a «My Apps», toca **+** y elige el archivo.

Con una cuenta gratuita de Apple, la app dura 7 días. AltStore la renueva si tu computadora tiene AltServer abierto en la misma red.

En iPhone, Robi no puede usar otras aplicaciones, contestar llamadas ni escucharte con la app cerrada: Apple no lo permite.

## Empezar

1. En la computadora, abre Robi. Presiona la cara un momento para abrir los Ajustes y conecta tu cuenta en «Cerebro».
2. En Ajustes, toca «Vincular un teléfono».
3. En el teléfono, abre Robi y lee el código que sale en la computadora.

La computadora y el teléfono deben estar en la misma red wifi la primera vez.

## Tu privacidad

- Lo que conversas va del teléfono a tu computadora por una conexión cifrada.
- Un teléfono solo puede entrar en la computadora que lo vinculó.
- La cámara sirve para que Robi te siga con la mirada. Las imágenes no se guardan ni se envían.
- Antes de borrar, enviar o comprar algo, Robi te pregunta.
- Para responder, Robi usa la cuenta que tú conectes. Esas conversaciones siguen las reglas de esa cuenta.

## Problemas

Cuéntalos en la pestaña «Issues» de esta página. No escribas claves ni datos personales ahí, porque es pública.
