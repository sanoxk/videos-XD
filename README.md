# videos-XD | Estudio gratuito de videos con IA

Guía práctica para reproducir un estilo de videos cortos educativos/explicativos con personajes ilustrados, narración, efectos, música, movimiento y subtítulos, priorizando herramientas gratuitas y de código abierto.

> **Objetivo:** crear videos verticales (9:16) con un flujo que pueda ejecutarse localmente y sin suscripciones obligatorias. "Gratis" no significa que el procesamiento no cueste recursos: los modelos de video pueden requerir una GPU potente, memoria y bastante almacenamiento.

## Qué contiene este repositorio

- [Herramientas gratuitas](docs/HERRAMIENTAS.md): imágenes, video, voces, sonidos, música y edición.
- [Flujo de producción](docs/FLUJO.md): del guion al MP4 final.
- [Personajes y prompts](docs/PROMPTS.md): mantener el mismo personaje entre escenas.
- [Licencias y atribución](docs/LICENCIAS.md): qué revisar antes de publicar o monetizar.

## Flujo recomendado

1. Escribir un guion breve y dividirlo en escenas.
2. Diseñar una ficha visual del personaje y generar referencias.
3. Crear ilustraciones/escenas con ComfyUI y un modelo compatible.
4. Animar planos cortos con un workflow de video compatible o usar movimiento 2D/3D en Blender.
5. Generar la narración local con Piper o Kokoro.
6. Añadir música y efectos con licencia compatible.
7. Montar, subtitular y exportar en Kdenlive o FFmpeg.

## Stack sugerido

| Necesidad | Opción principal | Alternativa |
|---|---|---|
| Imágenes y workflows de IA | [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | [Pixelle-Video](https://ath-maas.github.io/Pixelle-Video/) |
| Video generativo local | Modelos compatibles con ComfyUI, por ejemplo LTX-Video o Wan | Animación de cámara/recortes en Blender |
| Voz local | [Piper](https://github.com/OHF-Voice/piper1-gpl) | [Kokoro](https://github.com/hexgrad/kokoro) |
| Animación 2D/3D | [Blender](https://www.blender.org/) | [Glaxnimate](https://glaxnimate.mattbas.org/) |
| Edición y subtítulos | [Kdenlive](https://kdenlive.org/) | [Shotcut](https://shotcut.org/) |
| Audio | [Audacity](https://www.audacityteam.org/) | [FFmpeg](https://ffmpeg.org/) |
| Efectos y música | [Pixabay](https://pixabay.com/) / [Freesound](https://freesound.org/) | Audio original |

## Costos reales

- **Software:** las herramientas de código abierto listadas se pueden usar sin pagar una suscripción.
- **Modelos:** algunos modelos abiertos se descargan gratis, pero sus licencias pueden variar.
- **Hardware:** generar video localmente puede ser lento o imposible en equipos modestos. La nube normalmente cobra o limita el uso.
- **Audio:** cada archivo descargado tiene su propia licencia. No asumas que todo lo que aparece en una biblioteca es apto para cualquier uso.

## Primeros pasos

- Empieza con un video de 20–40 segundos y 4–6 escenas.
- Si el equipo no puede generar video, usa imágenes fijas con zoom, paneo, parallax sencillo y cortes al ritmo de la voz.
- Guarda las referencias del personaje, prompts, semilla, modelo y licencia usada en cada proyecto.
- Exporta primero una prueba a 720x1280; después sube la calidad si el equipo lo permite.

## Aviso sobre derechos

Este repositorio es una guía, no una garantía legal. Revisa por separado la licencia del programa, los pesos del modelo, la voz y cada recurso de audio/imagen. No clones la voz de una persona real sin su permiso y no uses música comercial protegida sin autorización.

## Fuentes principales

- [ComfyUI](https://github.com/Comfy-Org/ComfyUI) · [Documentación](https://docs.comfy.org/)
- [Piper TTS](https://github.com/OHF-Voice/piper1-gpl) · [Licencia de voces](https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/LICENSING.md)
- [Blender Grease Pencil](https://docs.blender.org/manual/en/5.4/grease_pencil/introduction.html)
- [Kdenlive](https://docs.kdenlive.org/en/getting_started/introduction.html)
- [Pixabay Content License](https://pixabay.com/service/license-summary/)
- [Freesound FAQ y licencias](https://freesound.org/help/faq/)
