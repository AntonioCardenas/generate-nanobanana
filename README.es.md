# nanobanana-skill — Skill de Nano Banana 3 para imágenes y video (Nano Banana 3, Pro, 2.1 y Gemini 4) en Claude Code, Cursor y Antigravity

*Leer en otros idiomas: [English](README.md), [Español](README.es.md).*

[![License: MIT](https://img.shields.io/github/license/AntonioCardenas/generate-nanobanana?color=blue)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/AntonioCardenas/generate-nanobanana?style=flat&color=yellow)](https://github.com/AntonioCardenas/generate-nanobanana/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/AntonioCardenas/generate-nanobanana)](https://github.com/AntonioCardenas/generate-nanobanana/commits/main)
[![Instalación vía skills CLI](https://img.shields.io/badge/instalar-npx%20skills%20add-brightgreen)](https://github.com/vercel-labs/skills)
[![Destacado en Agentic Awesome Skills](https://img.shields.io/badge/Destacado%20en-Agentic%20Awesome%20Skills-8A2BE2)](https://github.com/sickn33/agentic-awesome-skills)

> Skill de Nano Banana (`/generate`) para la generación de imágenes, videos y razonamiento visual con IA usando Google Gemini (Nano Banana 3 con salida 1K–8K, transparencia RGBA, descomposición en capas, segmentación, upsampling, SVG por capas y edición por máscara; Nano Banana 2 Lite, Nano Banana 2.1, Nano Banana Pro, Gemini Omni 1.2 Flash y Gemini 4 Carbon, Argon, Neon, Hydrogen). Compatible con **Antigravity**, **Antigravity CLI**, **Claude Code**, **Cursor** y otros entornos de agentes. Control de costos antes de ejecuciones de pago, imágenes de referencia reales y un registro de prompts al lado de cada archivo.

Un solo comando que genera imágenes, videos, storyboards y visuales por código a través de los modelos de medios y razonamiento de Gemini de Google, que nunca te sorprende con una factura inesperada y archiva cada resultado —con el prompt exacto que lo generó— en una sola carpeta.

[![Ejemplo de Póster Y2K Nano Banana 3](nanobanana_y2k_poster.png)](nanobanana_y2k_poster.png)
*Ejemplo de resultado generado con Nano Banana 3 y Gemini 4: estética de campaña Y2K cyber-couture (`GENERATE NANO BANANA 3` · `GEMINI 4 // CARBON · NEON · HYDROGEN` · `8K STUDIO MEDIA · RGBA LAYERS · OMNI 1.2`).*

**Por qué la gente prefiere esto en lugar de llamar a la API directamente:**

- **Control de aprobación + Razonamiento del Prompt en cada llamada de pago** — imagen, video o razonamiento, la skill transforma ideas vagas o listas de etiquetas (*tag soup*) en un prompt en lenguaje natural de nivel estudio, explica **`WHY THESE CHOICES`**, cotiza el modelo y el costo esperado y espera tu aprobación (o ejecuta `/generate prompt` a costo $0.00 solo para diseñar prompts). Sin facturas sorpresa.
- **Referencias reales, traducción 2D a 3D y control por wireframes** — tu logotipo, rostro, capturas de estilo, planos arquitectónicos 2D o bocetos de composición se cargan con detección real de MIME, nunca aproximados en texto.
- **Tipografía en imagen y localización visual** — renderizado exacto de texto `"entre comillas"` más traducción visual en un turno (`/generate localize`) preservando iluminación y diseño.
- **Un registro de prompt al lado de cada archivo** — mismo nombre base, sidecar `.json`, así que "¿qué prompt generó esto?" siempre tiene respuesta, meses después.
- **Borrador económico, acabado de calidad** — alterna automáticamente entre Lite, Nano Banana 2.1, Pro y la familia Gemini 4 (Argon, Neon, Hydrogen) según si estás iterando, finalizando o armando storyboards.
- **Exclusivo para Google, funciones desde el primer día** — una sola clave de API, una sola factura, y las relaciones de aspecto panorámicas de Nano Banana 2.1, la fusión de múltiples imágenes de Nano Banana Pro, el video de 3s–15s en 1080p/4K y audio sincronizado de Omni 1.2 Flash, o el razonamiento de storyboards y código visual de 1M de tokens de Gemini 4 Argon, Neon y Hydrogen el mismo día de su lanzamiento, sin intermediarios.
- **Funciona donde ya trabajas** — Antigravity, Antigravity CLI, Claude Code, Cursor y cualquier agente que lea archivos de skill.

## Tabla de Contenidos

- [Modelos](#modelos)
- [Instalación y Agentes Compatibles](#instalación-y-agentes-compatibles)
- [Cómo fluye una generación](#cómo-fluye-una-generación)
- [Conjuntos de referencia — "generate on brand"](#conjuntos-de-referencia--generate-on-brand)
- [Las reglas y límites (Guardrails)](#las-reglas-y-límites-guardrails)
- [Qué hay aquí](#qué-hay-aquí)
- [Lo que esto no es](#lo-que-esto-no-es)
- [Seguridad](#seguridad)
- [Star History](#star-history)
- [Licencia](#licencia)

## Modelos

| Tarea | Modelo | ID del Modelo | Costo Estimado |
|---|---|---|---|
| Imagen (borrador) | Nano Banana 2 Lite | `gemini-3.1-flash-lite-image` | ~$0.034 / imagen (solo 1K) |
| Imagen (estándar, 8K, transparencia RGBA, capas, upscale, SVG, máscaras) | Nano Banana 3 | `gemini-nano-banana-3` | $0.0336 (1K), $0.0504 (2K), $0.113 (4K), $0.3402 (8K) |
| Imagen (compatible 1K–4K) | Nano Banana 2.1 | `gemini-nano-banana-2.1` | $0.034–0.113 / imagen (1K–4K) |
| Imagen (5 personajes y slots de estilo) | Nano Banana Pro | `gemini-3-pro-image` | $0.134–0.24 / imagen (1K/2K–4K) |
| Video (3s–15s, extensión hasta 30s) | Gemini Omni 1.2 Flash | `gemini-omni-1.2-flash` | ~$0.10 / segundo (720p) — cotizado previamente |
| Storyboard / Visuales por código (rápido diario) | Gemini 4 Hydrogen | `gemini-4-hydrogen` | $1.50/1M entrada, $7.50/1M salida+thinking (Free tier disponible en AI Studio) |
| Storyboard / Visuales por código (frontera veloz) | Gemini 4 Neon | `gemini-4-neon` | $3.00/1M entrada, $15.00/1M salida+thinking |
| Storyboard / Visuales por código (enruta a Carbon desde el 15 dic 2026) | Gemini 4 Argon | `gemini-4-argon` | $4.00/1M entrada, $20.00/1M salida+thinking |
| Storyboard / Visuales por código (máxima profundidad y 3D/shaders) | Gemini 4 Carbon | `gemini-4-carbon` | $4.00/1M entrada, $20.00/1M salida+thinking |

Las cifras anteriores son el precio publicado por Google para el nivel Standard (síncrono) a diciembre de 2026 — ver https://ai.google.dev/gemini-api/docs/pricing. Cada llamada pasa por la Interactions API de Google (`client.interactions.create`) y todas se facturan — cotiza el precio actual y obtén aprobación antes de cualquiera de ellas, no solo antes de video. Cada modelo tiene su propio archivo de receta en `models/` que contiene la estructura exacta de la solicitud, el manejo de respuestas y las consideraciones especiales. Cuando Google lanza un mejor modelo, simplemente agregas un archivo markdown y la skill lo aprende. Nada más cambia.

## Instalación y Agentes Compatibles

Requisitos: una [clave de API de Google AI Studio](https://aistudio.google.com/apikey) (o la integración de la herramienta integrada sin clave de **Antigravity**), y **Antigravity**, **Antigravity CLI**, **Claude Code** o cualquier otro agente que lea archivos de skill.

Instala directamente usando [`npx`](https://docs.npmjs.com/cli/v7/commands/npx) mediante el [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add AntonioCardenas/generate-nanobanana
export GEMINI_API_KEY=your_key_here   # o agrégalo a tu perfil de shell
```

Esto utiliza `npx` con el [skills CLI](https://github.com/vercel-labs/skills), que resuelve `owner/repo` directamente a este repositorio y coloca la skill en el directorio de configuración de tu agente. Es compatible con **Antigravity**, **Antigravity CLI**, **Claude Code**, **Cursor**, **Codex**, **OpenCode** y otros — selecciona tu objetivo con `-a claude-code` o `-a antigravity-cli`, o agrega `-g` para instalar de forma global en lugar del proyecto actual.

**Configurar la clave.** Esto depende de ti, no de la skill — ella solo lee `GEMINI_API_KEY`, nunca crea ni edita ningún archivo para configurarla. Dos formas de hacerla disponible:

- **Export de shell** (arriba) — rápido, pero limitado a la terminal actual a menos que también lo pegues en tu perfil de shell (`~/.zshrc`, `~/.bash_profile`) para que sobreviva a nuevas sesiones.
- **Un archivo `.env`** — para trabajo en proyectos, colócalo en la raíz del proyecto en el que estás generando (no dentro de la carpeta de instalación de la skill):

  ```
  # .env
  GEMINI_API_KEY=tu_clave_aquí
  ```

  Si ese proyecto es un repositorio git, agrega `.env` a su `.gitignore` tú mismo para que la clave nunca se suba al repositorio. La skill revisa `.env` automáticamente una vez que existe, junto con la variable de entorno normal — solo necesitas configurarlo una vez por proyecto.

Si prefieres hacerlo manualmente:

```bash
git clone https://github.com/AntonioCardenas/generate-nanobanana ~/tools/nanobanana-skill
mkdir -p ~/.claude/skills
cp -R ~/tools/nanobanana-skill/plugins/nanobanana-skill/skills/generate ~/.claude/skills/generate
```

La skill vive en `plugins/nanobanana-skill/skills/generate/`, así que copia esa carpeta y no el repositorio completo. **¿Vienes de una versión anterior a esta estructura?** Si clonaste el repositorio directamente en `~/.claude/skills/generate`, un `git pull` ahora deja esa carpeta sin `SKILL.md` en su raíz — bórrala y reinstala con `npx skills add` o con los pasos de arriba.

**Reinicia tu sesión del agente solo si esta es la primera skill que instalas.** La mayoría de los agentes (Claude Code incluido) vigilan un directorio de skills ya existente y detectan skills nuevas o actualizadas a mitad de sesión sin reiniciar — pero la primerísima instalación crea ese directorio, y el detector de cambios solo cubre directorios que ya existían cuando comenzó la sesión. Si `/generate` no aparece justo después de instalar, reinicia una vez; después de eso, las actualizaciones se aplican en caliente.

**Actualizar después** es un solo comando — pídeselo al agente:

```
/generate update
```

Refresca la copia instalada desde este repositorio (re-ejecutando `npx skills add`, o volviendo a copiar `plugins/nanobanana-skill/skills/generate/` desde un clon nuevo), te dice qué cambió y nunca toca tu carpeta `generations/` ni tus conjuntos de referencia. Reinicia la sesión después, igual que tras instalar. Volver a ejecutar el comando `npx skills add` manualmente también funciona.

Luego simplemente pregunta:

```
/generate a 16:9 thumbnail for my Angular signals article, use refs/logo.png
```

El proyecto se llama `nanobanana-skill` (repositorio en GitHub: `AntonioCardenas/generate-nanobanana`) para que sea fácil de encontrar; la skill se instala bajo la carpeta `generate` (ver los pasos de instalación arriba), que es lo que agentes como Claude Code convierten en el comando `/generate` — así el comando se mantiene corto sin importar el nombre del proyecto.

## Cómo fluye una generación

1. **Ruteo (Route)** — selecciona el modelo para el trabajo y lee su archivo de receta antes de realizar cualquier llamada.
2. **Carga de referencias (Load references)** — carga logotipos, rostros y capturas de estilo reales desde `generations/refs/`, o un conjunto completo con nombre cuando dices "on brand" o `/generate frf <conjunto>`. Un logotipo descrito con palabras suele salir mal; los píxeles reales no fallan.
3. **Generación (Generate)** — llama a la API de Gemini según la receta. Las imágenes responden en una sola llamada; el video requiere un proceso de envío y consulta continua (submit-then-poll).
4. **Registro (Log)** — verifica que la imagen realmente llegó al disco y luego escribe el archivo JSON de registro (sidecar) junto a ella. Sin imagen no hay sidecar — una entrada de registro es la prueba de que el archivo existe.

## Conjuntos de referencia — "generate on brand"

Registra una carpeta de recursos de marca una sola vez, y luego úsala completa con una sola frase:

```
/generate link ~/empresa/recursos-de-marca as brand
/generate on brand un banner 16:9 para el lanzamiento de la venta de otoño
/generate frf brand una tarjeta de producto cuadrada para la misma campaña
```

`frf` siempre se escribe como argumento de `/generate` — una skill solo registra un comando de barra, tomado del nombre de su carpeta de instalación (`generate`), así que un `/frf` sin prefijo devuelve "Unknown command" en agentes como Claude Code que enrutan los comandos de barra de forma estricta. El lenguaje natural también funciona en todos lados: "generate from reference brand una tarjeta de producto cuadrada…".

Dos formas de registrar una carpeta:

- **Vincular (link)** — registra la ruta de la carpeta en `generations/refs/sets.json`. Las imágenes se leen en vivo desde donde ya están, por lo que los nuevos recursos aparecen sin volver a registrar nada.
- **Importar (import)** — copia las imágenes a `generations/refs/<nombre>/` como una instantánea estable que sobrevive si la carpeta original se mueve.

`on brand` es el atajo para el conjunto llamado `brand`; cualquier otro conjunto funciona con `/generate frf <conjunto> …` (una ruta de carpeta directa también funciona, y la forma hablada "generate from reference `<conjunto>`" se enruta igual). La skill selecciona las imágenes relevantes para el trabajo en lugar de enviar la carpeta completa — hasta el límite de referencias de cada modelo (1-2 para borradores rápidos en Lite, hasta 14 en Nano Banana 2.1 y Pro) — y el JSON de registro (sidecar) documenta exactamente qué archivos se enviaron.

Un conjunto también puede incluir un `style.md` — una descripción corta y fija del estilo visual del conjunto (paleta, iluminación, cámara, estilo de renderizado). Cuando existe, su texto se antepone **literalmente** a cada prompt generado desde ese conjunto, de modo que una serie comparte un solo lenguaje visual en lugar de desviarse un poco con cada reformulación.

¿Primera ejecución sin carpeta todavía? La skill crea `generations/refs/brand/`, te dice dónde está y espera a que agregues imágenes — no inventará tu marca a partir de una descripción de texto. Además, cada conjunto puede declarar una carpeta de salida (`output`, por ejemplo `public/images/` de tu proyecto), para que los resultados "on brand" lleguen exactamente a donde el proyecto los necesita en lugar de la carpeta `generations/` predeterminada del workspace. Las referencias y los resultados nunca se mezclan.

## Las reglas y límites (Guardrails)

Casi todo en esta skill es una restricción, y son estas restricciones las que la hacen útil en el día a día en lugar de limitarla:

- **Cotización antes de cada llamada de pago — imagen, video o razonamiento.** El video es el flujo más costoso, pero las imágenes y el razonamiento de frontera tampoco son gratis. La skill indica el modelo y los dólares esperados (y la duración, en video), y luego espera un consentimiento explícito. Una aprobación cubre exactamente una ejecución.
- **Borrador económico, acabado de calidad.** Itera en Nano Banana 2 Lite; vuelve a ejecutar tu favorito en Nano Banana 2.1 (con 2K/4K, relaciones panorámicas y fusión de hasta 4 personajes / 10 objetos), o en Pro cuando el trabajo necesite consistencia de 5 personajes, referencias dedicadas de estilo o razonamiento denso de composición. Usa la familia Gemini 4 (**Gemini 4 Hydrogen** para prototipado rápido, **Gemini 4 Neon** para ejecución de frontera veloz o **Gemini 4 Argon** para razonamiento profundo de storyboards y 3D/shaders) cuando necesites storyboards de múltiples tomas, planificación de textos para infografías o visuales por código (SVG / Three.js / shaders GLSL). Dejas de pagar precios premium por borradores desechables.
- **Referencias reales, nunca descritas.** Si falta una imagen de referencia necesaria, la skill se detiene y la solicita en lugar de aproximar tu marca a partir de una descripción de texto.
- **Registrado, para que una repetición parta de lo real y no de la memoria.** Ningún modelo aquí documenta un parámetro de seed — nada garantiza una repetición idéntica — así que el sidecar registra el prompt exacto, las referencias y el ID de la respuesta en su lugar. "La misma imagen pero cambia el titular" reutiliza ese prompt y esas referencias registradas y cambia solo eso — en lugar de volver a sortear toda la composición a partir de una descripción a medias. Para series que deben coincidir entre sí (un personaje, una línea de productos), la primera imagen aprobada vuelve a entrar como referencia en cada imagen posterior.
- **Una carpeta plana, en tu workspace.** Cada archivo generado se guarda en una carpeta `generations/` en la raíz del proyecto en el que estás trabajando, sin subcarpetas — tus imágenes viven junto al código que las usa, no perdidas en tu directorio home. Cualquier galería, script o búsqueda simple en la carpeta puede leer toda la biblioteca de medios del proyecto sin configuración adicional. (¿Trabajando fuera de un proyecto? Se usa `~/generations` como respaldo para que los archivos sigan teniendo un hogar predecible.)
- **Un archivo de registro (sidecar) al lado de cada archivo.** Mismo nombre base, extensión `.json`. Ese es todo el contrato, lo que significa que ningún prompt se pierde:

```json
{
  "model": "gemini-3.1-flash-lite-image",
  "prompt": "el prompt exacto enviado",
  "reference_images": ["generations/refs/brand/logo_dark.png"],
  "reference_set": "brand",
  "response_id": "v1_...",
  "params": { "aspect_ratio": "16:9", "image_size": "1K" },
  "cost": "$0.04",
  "created": "2026-07-31T14:20:00Z",
  "approved_by_user": true
}
```

## Qué hay aquí

```
plugins/nanobanana-skill/                el plugin de Claude Code (la carpeta enviada al directorio de plugins)
  .claude-plugin/plugin.json             manifiesto del plugin
  .claude-plugin/icon.png                ícono PNG 1024x1024 para el directorio de plugins
  skills/generate/                       la skill en sí — esta carpeta es la que se instala como `generate`
    SKILL.md                             el cerebro: tabla de ruteo, reglas, contrato de registro
    references/
      prompt-engineering.md              reglas de oro, descubrimiento en 9 dimensiones, 2D a 3D, localización y validador $0
    models/
      nano-banana-2-lite.md              receta de borrador de imagen — síncrono, 1K, latencia <2s
      nano-banana-3.md                   receta principal — Nano Banana 3 (1K-8K, RGBA, capas, upscale, SVG, máscaras)
      nano-banana-2.md                   receta compatible — Nano Banana 2.1 (1K-4K, panorámico, hasta 14 refs)
      nano-banana-pro.md                 receta de 5 personajes y estilo — hasta 14 referencias (5 personajes, 6 objetos, 3 estilo)
      gemini-omni-flash.md               receta de video — Gemini Omni 1.2 Flash (3s-15s, 360p-4K, interpolación, extensión hasta 30s)
      gemini-4-hydrogen.md               receta de razonamiento rápido y prototipado UI/SVG — uso diario (contexto 1M, thinking xhigh)
      gemini-4-neon.md                   receta de razonamiento de frontera veloz y código visual — storyboards, SVG/Three.js (contexto 1M)
      gemini-4-argon.md                  receta de razonamiento de frontera eficiente — enruta a Carbon el 15 dic 2026 (contexto 1M)
      gemini-4-carbon.md                 receta de máxima profundidad de razonamiento y 3D/shaders — Three.js, GLSL shaders (contexto 1M)
```

Las pruebas (`tests/`), las imágenes, `package.json` y los README quedan en la raíz del repositorio, fuera de la carpeta del plugin. Después de instalar, verifica que la carpeta `models/` se haya colocado junto a `SKILL.md` en tu directorio de skills. La tabla de ruteo apunta a esos archivos de recetas, por lo que si solo se transfirió `SKILL.md`, las generaciones fallarán en el paso de "leer la receta".

## Lo que esto no es

**No es un reemplazo de Flow.** Google Flow es la interfaz creativa para estos mismos modelos: construcción de escenas toma por toma, controles de cámara, edición precisa de fotogramas. Flow es una interfaz web sin API, por lo que cuando un trabajo necesita herramientas al estilo de Flow, la skill lo indica y te redirige allí en lugar de simularlo mediante llamadas a la API.

**No es gratuito.** Las imágenes cuestan centavos cada una, pero no son cero, y el video se factura por segundo y unos pocos clips pueden acumularse rápidamente. Es precisamente por eso que el paso de aprobación cubre cada llamada de pago, no solo video, y por qué la skill nunca ejecutará una de forma especulativa. Monitorea tu uso durante el primer día.

**No es multiproveedor.** Sin Kling, sin Seedance, sin Sora, sin enrutamiento de respaldo entre agregadores. Esta es una decisión deliberada: una única ruta de autenticación y acceso inmediato a las funciones de Gemini, a costa de la variedad de modelos. Si necesitas modelos que no sean de Google bajo una misma clave, considera usar envoltorios tipo Higgsfield en su lugar — diferente herramienta, diferente decisión.

**No garantiza resultados reproducibles.** Ningún modelo aquí documenta un parámetro de seed en la Interactions API de Google. Cada repetición es una generación nueva y no determinista, no una copia — el sidecar existe para que reutilices el prompt y las referencias exactas (o encadenes ediciones mediante `previous_interaction_id`) en lugar de prometer resultados idénticos.

**Los IDs de modelo cambian según el calendario de Google, no el de esta skill.** `gemini-3.1-flash-image` (Nano Banana 2) fue descontinuado en favor de `gemini-nano-banana-2.1`, `gemini-omni-flash-preview` y `veo-3.1-*-preview` fueron apagados en favor del GA `gemini-omni-1.1-flash`, y `gemini-3-pro-image-preview` fue apagado en favor de `gemini-3-pro-image`. Si una llamada devuelve "model not found" (modelo no encontrado), consulta la [documentación de la API de Gemini](https://ai.google.dev/gemini-api/docs) para obtener el ID actual y actualiza el archivo de receta correspondiente. Ese es el único mantenimiento que requiere este sistema.

## Seguridad

Marketplaces como [skills.sh](https://skills.sh) ejecutan auditorías automatizadas (con Gen, Socket y Snyk) y pueden mostrar esta skill como **riesgo medio**. Eso es esperado, no una señal de alarma que ignorar — proviene de lo que la skill realmente hace, no de algo oculto:

- **Llamadas de red** — cada generación es una solicitud HTTPS real a `generativelanguage.googleapis.com` de Google, que lleva tu prompt, tus referencias y tu clave de API. Nunca se contacta ningún otro endpoint.
- **Manejo de secretos** — solo lee `GEMINI_API_KEY`, desde el entorno o un archivo `.env` que tú mismo configuraste (ver Configurar la clave arriba); nunca crea ni edita `.env`, `.env.example` ni `.gitignore`. La clave nunca sale de tu máquina excepto en la llamada directa a Google.
- **Una instalación de paquete** — si el paquete oficial de PyPI `google-genai` no está ya presente, la skill lo instala después de avisarte — la única dependencia de este sistema, y es el SDK propio de Google, no un envoltorio de terceros.
- **Escrituras de archivos** — limitadas al workspace: `generations/` y `generations/refs/`. Nada fuera del proyecto actual, y nada relacionado con la configuración de la clave.

La forma exacta de cada solicitud está en `models/*.md` por si prefieres verificarla tú mismo en lugar de confiar en esta lista.

## Star History

Si esto te ahorra una factura sorpresa o un prompt perdido, una estrella ayuda a que otras personas que trabajan con los modelos de medios de Gemini la encuentren también.

[![Star History Chart](https://api.star-history.com/svg?repos=AntonioCardenas/generate-nanobanana&type=Date)](https://star-history.com/#AntonioCardenas/generate-nanobanana&Date)

## Licencia

MIT (consulta el archivo `LICENSE` para más detalles).
