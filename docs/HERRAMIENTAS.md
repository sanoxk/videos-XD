# Herramientas gratuitas para videos con IA

Esta lista prioriza programas que pueden usarse localmente. Los modelos descargables y sus licencias son elementos separados del software.

## 1. Imágenes y generación visual: ComfyUI

- Proyecto: https://github.com/Comfy-Org/ComfyUI
- Documentación: https://docs.comfy.org/
- Qué hace: interfaz por nodos para crear y procesar imágenes, video, audio y otros medios con modelos compatibles.
- Uso recomendado: crear hojas de personaje, fondos, objetos, imágenes clave y workflows repetibles.
- Costo: el programa se puede ejecutar localmente sin suscripción. Descargar modelos puede requerir bastante espacio y la generación depende del hardware.
- Importante: ComfyUI también ofrece servicios cloud/API; no todos son gratuitos. Para mantener el costo en cero, usa la instalación local y modelos con licencias compatibles.

## 2. Video generativo

ComfyUI admite workflows y modelos de video como LTX-Video y Wan, entre otros. Consulta los workflows actuales en el repositorio oficial y comprueba la licencia exacta de cada modelo antes de descargarlo.

- Inicio: https://github.com/Comfy-Org/ComfyUI
- Plantillas y documentación: https://docs.comfy.org/

La generación local de video es la parte más pesada. Si tu computadora no puede ejecutarla, crea clips falsos de movimiento con imágenes: zoom lento, paneo, recortes, capas y transiciones. El resultado puede conservar el estilo visual sin generar cada fotograma con IA.

## 3. Voces en español: Piper

- Proyecto: https://github.com/OHF-Voice/piper1-gpl
- Voces y modelos: consulta los enlaces y tarjetas de modelo indicados por el proyecto.
- Qué hace: síntesis de voz neuronal local, sin pagar por minuto a una API.
- Idioma: existen modelos de español, incluidos modelos identificados como es_MX en catálogos de voces Piper. Verifica el modelo concreto, su calidad y su MODEL_CARD.
- Licencia: el motor Piper es GPL-3.0-or-later. Cada voz tiene licencia propia; el proyecto no concede automáticamente derechos sobre los modelos de voz.
- Nota: no uses voces que imiten a una persona real sin permiso.

## 4. Alternativa de voz: Kokoro

- Proyecto original: https://github.com/hexgrad/kokoro
- Qué hace: TTS de pesos abiertos con soporte para varios idiomas, incluido español.
- Ventaja: puede ofrecer una voz natural con ejecución local.
- Nota: revisa la licencia del modelo, el wrapper y las dependencias que instales. Los paquetes de terceros pueden tener términos distintos.

## 5. Animación: Blender

- Descarga: https://www.blender.org/
- Manual Grease Pencil: https://docs.blender.org/manual/en/5.4/grease_pencil/introduction.html
- Qué hace: animación 2D/3D, recortes, rigging, cámara, composición y render.
- Uso recomendado: animar personajes por partes (cabeza, ojos, boca, brazos), mover objetos y hacer paneos.
- Costo: gratuito y de código abierto.

## 6. Edición: Kdenlive

- Descarga: https://kdenlive.org/
- Manual: https://docs.kdenlive.org/
- Qué hace: edición multipista, títulos, efectos, subtítulos y montaje de audio/video.
- Costo: gratuito y de código abierto.

## 7. Edición alternativa: Shotcut

- Descarga: https://shotcut.org/
- Qué hace: editor de video gratuito y multiplataforma.
- Úsalo si prefieres una interfaz más directa para cortar clips, añadir títulos y exportar.

## 8. Audio: Audacity y FFmpeg

- Audacity: https://www.audacityteam.org/
- FFmpeg: https://ffmpeg.org/
- Audacity sirve para limpiar, recortar y normalizar narraciones.
- FFmpeg sirve para convertir formatos, unir clips y automatizar exportaciones.

## 9. Música y efectos de sonido

### Pixabay
- Biblioteca: https://pixabay.com/sound-effects/
- Licencia: https://pixabay.com/service/license-summary/
- Permite usos gratuitos sujetos a su licencia y a sus usos prohibidos. No redistribuyas archivos como recursos independientes.

### Freesound
- Biblioteca: https://freesound.org/
- FAQ/licencias: https://freesound.org/help/faq/
- Cada sonido puede tener CC0, CC BY o CC BY-NC, entre otras condiciones históricas. Revisa la licencia de cada archivo.
- CC BY requiere atribución. CC BY-NC no permite usos comerciales. No asumas que todos los sonidos sirven para monetizar.

## Recomendación de instalación por etapas

1. Kdenlive + Audacity + FFmpeg: puedes empezar a editar inmediatamente.
2. Piper: añade narración local.
3. ComfyUI: añade imágenes y personajes generados.
4. Blender: añade movimiento más controlado.
5. Modelos de video: instálalos al final, cuando sepas qué recursos tiene tu computadora.

## No confundir "gratis" con "ilimitado"

- Un programa puede ser gratis y aun así requerir una GPU costosa.
- Los servicios web suelen tener créditos, límites o condiciones que cambian.
- Un modelo con pesos abiertos puede tener restricciones de uso.
- La música gratuita puede exigir atribución o prohibir usos comerciales.
