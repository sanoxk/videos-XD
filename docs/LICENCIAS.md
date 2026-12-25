# Licencias, uso gratuito y atribución

Este documento es una lista de verificación práctica, no asesoría legal.

## Regla básica

Comprueba por separado:
1. licencia del programa;
2. licencia de los pesos del modelo;
3. licencia de cada voz/modelo TTS;
4. licencia de cada música, efecto, imagen o video;
5. condiciones de la plataforma donde publicarás.

Que una herramienta sea gratuita o de código abierto no significa que todos sus modelos, complementos o recursos tengan los mismos permisos.

## ComfyUI y modelos visuales

- ComfyUI: https://github.com/Comfy-Org/ComfyUI
- Revisa la licencia del repositorio y la licencia del checkpoint/LoRA/video model que descargues.
- Registra nombre, versión, URL, fecha de descarga y licencia.
- Algunos modelos pueden limitar usos comerciales o imponer condiciones adicionales.

## Piper y modelos de voz

- Motor: https://github.com/OHF-Voice/piper1-gpl
- Guía de licencias de voz: https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/LICENSING.md
- El motor Piper es GPL-3.0-or-later.
- Cada voz tiene su propia tarjeta MODEL_CARD y licencia de datos/modelo. Verifica esa tarjeta antes de publicar.
- No imites ni clones la voz de una persona real sin permiso.

## Música y efectos

### Pixabay
- Licencia: https://pixabay.com/service/license-summary/
- El contenido puede utilizarse gratuitamente bajo las condiciones de Pixabay.
- No redistribuyas el archivo sin transformar como producto independiente.
- Revisa los usos prohibidos y conserva la URL del recurso.

### Freesound
- FAQ: https://freesound.org/help/faq/
- CC0: normalmente permite reutilización amplia sin atribución obligatoria, aunque no puedes atribuirte la autoría.
- CC BY: exige atribución.
- CC BY-NC: no permite usos comerciales.
- Revisa la licencia individual de cada sonido y no descargues basándote solo en el título.

## Plantilla de registro de recursos

| Recurso | Autor | URL | Licencia | ¿Atribución? | Fecha revisada |
|---|---|---|---|---|---|
| [archivo] | [autor] | [enlace] | [licencia exacta] | [sí/no] | [AAAA-MM-DD] |

## Plantilla de créditos

```text
Recursos de audio:
- "[Nombre del sonido]" — [Autor], [URL], [Licencia].
- "[Nombre de la música]" — [Autor], [URL], [Licencia].

Modelos:
- [Nombre y versión] — [URL], [licencia del modelo].
Voces:
- [Nombre de voz] — [URL de MODEL_CARD], [licencia].
```

## Antes de monetizar

- Confirma que cada recurso permite el uso previsto.
- Evita licencias No Comercial (NC).
- Cumple atribuciones y obligaciones de compartir adaptaciones cuando aplique.
- No redistribuyas modelos o recursos si su licencia lo prohíbe.
- Conserva copias de las licencias y tarjetas de modelo consultadas.
