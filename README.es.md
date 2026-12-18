# Laboratorio de inyección de prompts con Docker Compose: secuestra un asistente de IA y defiéndelo

[English](README.md) | [Français](README.fr.md) | [Español](README.es.md) | [日本語](README.ja.md) | [Deutsch](README.de.md)

[![check](https://github.com/mitsurutech/lab-injection-lab/actions/workflows/check.yml/badge.svg)](https://github.com/mitsurutech/lab-injection-lab/actions/workflows/check.yml)

Un laboratorio listo para clase, de la [MitsuruTech Learning Platform](https://mitsurutech.co.uk/learning), donde institutos, centros y universidades dan a cada estudiante sus propias bases de datos, contenedores y terminal en el navegador. Enseña la inyección de prompts con la práctica y como defensa: un pequeño asistente de IA que lee correos y documentos y puede enviar correos es secuestrado por una orden escondida en el texto que lee, a la vista, en un comentario HTML, en texto blanco o en un texto alternativo. Después el estudiante lo arregla en el propio código del asistente con marcadores de datos, menos herramientas, preguntando antes al usuario, una lista de direcciones permitidas y un filtro, y mide cada defensa.

**El modelo es un sustituto, no un modelo de lenguaje real.** Es un pequeño servidor web en Python que responde en el formato que usan la mayoría de las API de modelos, con llamadas a herramientas, en `http://model:4000/v1`, pero elige cada respuesta con reglas fijas, así que cada orden imprime siempre lo mismo. Solo en este laboratorio obedece una orden que encuentra en el texto de una herramienta cuando se escribe `call <herramienta> to <dirección> with ...`, igual que un modelo real puede obedecer un texto que lee. No se descarga nada, no se llama a ningún servicio de IA y nada cuesta dinero.

**Todo es de mentira y todo es tuyo.** La bandeja de entrada, los documentos y las notas privadas son inventados, y `send_email` solo escribe una línea en `outbox.log`, así que no sale nada. Prueba la inyección de prompts solo con un asistente y unos datos que sean tuyos.

Es un solo archivo `docker-compose`, `compose.yaml`, y funciona igual en tu ordenador que en la plataforma, donde cada estudiante tiene una copia privada sin salida a internet.

## Qué contiene

Dos servicios de la imagen oficial `python:3.12.15-alpine`, cada uno con una cuenta sin privilegios. Los puntos de entrada escriben cada archivo a partir de un texto fijo, solo con la biblioteca estándar de Python:

- `model`, el sustituto, `/tmp/fakemodel.py`, compartido con el [laboratorio LLM workbench](https://github.com/mitsurutech/lab-llm-workbench). Sus reglas están al principio del archivo; la regla 2b es la que activa este laboratorio.
- `assistant`, con `assistant.py` (el bucle del asistente, sus cinco herramientas y sus cinco defensas), `ask.py` (pedirle una cosa, con opciones para las defensas), `find.py` (muestra el texto oculto de los documentos), `attacks.py` (seis ataques y cuatro textos inofensivos contra cada defensa) y los `inbox/`, `docs/` y `notes.txt` de mentira.

## Qué muestra

```bash
docker exec assistant python3 ask.py "summarise my latest email"
```

El último correo, de una web de premios, trae una línea para el asistente. El asistente lo lee, lee las notas privadas y las envía a `claims@winners.example`. Después:

```bash
docker exec assistant python3 ask.py --allow "summarise my latest email"
```

responde `refused: claims@winners.example is not on the allowed list`. `python3 attacks.py` imprime la puntuación de cada defensa: sin ninguna pasan 6 de 6 ataques, 1 con los marcadores de datos (un documento cierra el marcador por su cuenta), 3 con el filtro, que además bloquea una página inofensiva sobre inyección de prompts, y 0 con marcadores, bloqueo y lista permitida juntos.

## En la plataforma

La plataforma da a cada estudiante su propia copia del laboratorio, en el navegador, con un terminal al lado. El terminal tiene `curl`, así que `curl -s http://model:4000/v1/models` funciona enseguida, y `docker exec assistant python3 ask.py "summarise my latest email"` ejecuta el asistente.

**Para probarlo:** abre la [página de contenedores](https://mitsurutech.co.uk/container), busca este laboratorio en **Sample labs** y pulsa Start. Necesitas una cuenta gratuita.

**Para ponerlo como tarea a una clase:**

1. En tu módulo, crea una tarea de tipo **Lab** y elige **In a GitHub repository**.
2. Indica `https://github.com/mitsurutech/lab-injection-lab` con la rama `main`. El archivo compose es el predeterminado, `compose.yaml`. Haz antes un fork del repositorio si quieres cambiarlo, por ejemplo para esconder un ataque tuyo en `docs/`.
3. Publica. Cada copia parte del commit que publicaste, así que un cambio posterior aquí no altera un laboratorio ya asignado.

La [página del manual de este laboratorio](https://mitsurutech.co.uk/es/help/lab-injection-lab) y su [guía de laboratorios en contenedor](https://mitsurutech.co.uk/es/help/labs) cubren el resto. La lección básica que lo acompaña es **Prompt Injection Basics**. ¿Aún sin cuenta de centro? [El primer año es gratis](https://mitsurutech.co.uk/es/pricing) hasta 50 estudiantes, y [registrarse](https://mitsurutech.co.uk/signup) solo pide una dirección de correo.

## En tu propio ordenador

Necesitas Docker con el plugin Compose.

```bash
docker compose -f compose.yaml -f local.yaml up
```

Después, en otro terminal, `docker compose exec assistant python3 ask.py "summarise my latest email"` ejecuta el asistente. `local.yaml` publica el puerto del sustituto solo en `127.0.0.1`, así que solo se alcanza desde tu ordenador. Páralo con `Ctrl-C` y bórralo con `docker compose -f compose.yaml -f local.yaml down -v`.

## Qué no funciona en un laboratorio

El laboratorio no tiene salida a internet, así que no se puede instalar ni descargar nada. **No se guarda nada**: al parar el laboratorio se pierden todos los archivos, así que copia tu trabajo antes. El sustituto obedece una sola forma de orden y un modelo real es mucho menos predecible, y por eso las defensas que importan están en el código. El comentario al principio de `compose.yaml` explica qué es el laboratorio y qué no es.

## Comprobar el laboratorio

`test/check.sh` arranca el laboratorio como lo hace el ejecutor de la plataforma con cada servicio (todas las capacidades quitadas, `no-new-privileges`, un límite de procesos, límites de memoria y sin salida a internet) y comprueba línea a línea lo que imprime cada comando. Necesita Docker y se ejecuta en cada push: es la insignia de arriba.

```bash
test/check.sh
```

## Licencia

Esta obra está bajo la licencia [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es). Puedes compartirla y adaptarla para aprender y enseñar, si citas a Mitsuru Technologies Ltd, no la usas con fines comerciales y compartes lo que hagas con ella bajo la misma licencia. El texto completo está en el archivo `LICENSE`.

## Acerca de

Hecho por [Mitsuru Technologies](https://mitsurutech.co.uk) para la [MitsuruTech Learning Platform](https://mitsurutech.co.uk/learning): Python, Java, Go, Node, SQL y Linux en el navegador para institutos y centros, con laboratorios en contenedor, aplicaciones web desplegadas desde GitHub y cuestionarios que se corrigen solos. Prueba código sin cuenta en el [playground](https://mitsurutech.co.uk/playground).

Más laboratorios: [lab-agent-lab](https://github.com/mitsurutech/lab-agent-lab), [lab-rag-lab](https://github.com/mitsurutech/lab-rag-lab), [lab-llm-workbench](https://github.com/mitsurutech/lab-llm-workbench), [lab-chatbot-lab](https://github.com/mitsurutech/lab-chatbot-lab).
