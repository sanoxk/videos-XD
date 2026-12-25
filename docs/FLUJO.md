# Flujo completo: del guion al video vertical

## Meta

Crear un video explicativo corto con ilustraciones tipo caricatura, narrador en español, personajes recurrentes, música discreta, efectos puntuales y subtítulos grandes.

## Etapa 1: guion

Para un primer video, apunta a 20–40 segundos y 4–6 escenas.

Estructura sugerida:
1. Gancho: una pregunta o afirmación que despierte curiosidad.
2. Contexto: explica el tema en una frase.
3. Desarrollo: 2–3 ideas visuales.
4. Cierre: conclusión breve.

Escribe frases que suenen naturales al leerlas en voz alta. Evita párrafos largos: una idea por frase.

## Etapa 2: storyboard

Crea una tabla por escena:

| Escena | Narración | Personaje/objeto | Fondo | Movimiento |
|---|---|---|---|---|
| 1 | Gancho | Personaje mirando a cámara | Fondo simple | Zoom de entrada |
| 2 | Idea principal | Personaje señalando objeto | Fondo contextual | Paneo lateral |
| 3 | Ejemplo | Objeto/diagrama | Fondo limpio | Elementos aparecen |
| 4 | Conclusión | Personaje vuelve a cámara | Fondo inicial | Zoom suave |

No generes todas las escenas al azar. Primero define el orden y el propósito de cada plano.

## Etapa 3: diseño consistente del personaje

1. Escribe una ficha: especie/edad ficticia, silueta, colores, ropa, accesorios y personalidad.
2. Genera una imagen de referencia frontal y otra de tres cuartos.
3. Conserva esas imágenes como referencias en todos los workflows.
4. Mantén el mismo prompt base, modelo y parámetros cuando sea posible.
5. Genera expresiones/poses por separado: neutral, feliz, sorprendido, explicando y señalando.
6. Guarda los archivos con nombres ordenados: personaje_ref.png, personaje_habla.png, personaje_senala.png.

La consistencia no está garantizada por un prompt. Usa referencias visuales, control de pose o herramientas de referencia compatibles.

## Etapa 4: crear escenas

En ComfyUI:
- Crea un workflow de imagen con el modelo elegido.
- Usa la ficha del personaje y la referencia visual.
- Genera el fondo por separado cuando sea posible.
- Mantén espacio libre donde aparecerán los subtítulos.
- Genera una imagen clave por escena antes de intentar animarla.

Si el equipo no puede generar video:
- separa personaje y fondo en capas;
- anima escala y posición;
- usa paneos, zooms y parallax moderado;
- alterna planos y primeros planos;
- añade pequeñas animaciones de objetos.

## Etapa 5: narración

1. Corrige el guion.
2. Divide la narración por escena.
3. Genera WAV con Piper o una alternativa local.
4. Escucha nombres propios, números y pronunciación mexicana.
5. Regenera frases que suenen robóticas.
6. Normaliza el volumen en Audacity.

No clones la voz de personas reales sin consentimiento.

## Etapa 6: sonidos y música

- Usa música instrumental suave, sin competir con la voz.
- Añade efectos solo cuando tengan una función: aparición, transición, sorpresa o movimiento.
- Baja la música durante la narración.
- Guarda nombre, autor, URL y licencia de cada recurso en un archivo de créditos.
- Comprueba si la licencia permite monetización y publicación en la plataforma elegida.

## Etapa 7: edición

En Kdenlive:
1. Configura el proyecto en 1080x1920 o 720x1280, 9:16.
2. Importa narración, imágenes/clips y efectos.
3. Coloca la voz primero y sincroniza escenas con ella.
4. Añade subtítulos de 1–2 líneas, grandes y legibles.
5. Usa cortes y transiciones breves, sin marear.
6. Mantén el texto lejos de los bordes donde la interfaz de la plataforma lo tapa.
7. Exporta MP4 H.264 con audio AAC.

## Etapa 8: revisión

Antes de publicar:
- ¿La voz se entiende en el teléfono?
- ¿El texto se puede leer sin pausar?
- ¿El personaje conserva su apariencia?
- ¿La música tapa la narración?
- ¿Hay fotogramas deformados o saltos?
- ¿Tienes guardadas las licencias y atribuciones?
- ¿El video tiene 9:16 y el audio está sincronizado?

## Preset de inicio

- Relación: 9:16.
- Resolución de prueba: 720x1280.
- Duración: 20–40 s.
- Escenas: 4–6.
- Subtítulos: frases cortas, alto contraste.
- Voz: español mexicano si existe un modelo adecuado.
- Música: baja y sin letra.
- Exportación final: MP4 H.264/AAC.
