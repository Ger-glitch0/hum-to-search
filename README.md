# Hum-to-Search — Query-by-Humming System

Sistema de búsqueda de canciones por tarareo y por letra cantada, con backend en FastAPI y procesamiento de audio/voz en Python.

> **Nota:** este repositorio contiene la documentación del proyecto como caso de estudio. El código fuente se mantiene privado.

## Resumen

Hum-to-Search es un sistema de recuperación de música por consulta de audio (Query-by-Humming / QbH). El usuario graba un fragmento tarareado o cantado desde el navegador, y el sistema intenta identificar la canción original comparando el contorno melódico o la letra transcrita contra un catálogo de referencia.

El proyecto evolucionó de un catálogo sintético (MIDI) a un catálogo de audio real propio, lo que permitió evaluar el sistema en condiciones representativas y detectar limitaciones no visibles con datos sintéticos.

## Arquitectura

```
Cliente (HTML/CSS/JS, MediaRecorder API)
        │  audio grabado (webm/wav)
        ▼
API REST (FastAPI)
  ├─ Pipeline de audio → extracción de contorno melódico (pYIN)
  ├─ Pipeline de letra → transcripción (faster-whisper) + fuzzy matching
  └─ Motor de matching (DTW de subsecuencia)
        │
        ▼
Persistencia (SQLite + arrays .npz)
```

Tres capas, sin frameworks de frontend (JS vanilla) y sin ORM en el backend (SQL directo), por decisión deliberada de mantener el stack auditable y simple dado el alcance del proyecto.

## Funcionalidades

- **Búsqueda por tarareo:** grabación de audio → extracción de contorno melódico (pitch tracking con pYIN) → comparación contra catálogo mediante Dynamic Time Warping de subsecuencia.
- **Búsqueda por letra cantada:** transcripción automática de voz (faster-whisper) → normalización de texto → comparación difusa (rapidfuzz) contra letras del catálogo, con respaldo de búsqueda en línea (Genius + Deezer) cuando no hay coincidencia local.
- **Separación de fuentes:** aislamiento de voz/instrumental con Demucs como preprocesamiento para mejorar la extracción de contorno en grabaciones reales.
- **Catálogo de referencia:** construido a partir de un conjunto propio de canciones en audio real (no MIDI), con pipeline de conversión, segmentación y extracción de características.

## Resultados — lo que funcionó y lo que no

Una parte importante del proyecto fue evaluar honestamente ambos enfoques frente a audio real, no solo frente a datos sintéticos:

- **Búsqueda por letra cantada:** alto desempeño — más del 95% de las consultas de prueba recuperaron la canción correcta dentro del top-3 de resultados.
- **Búsqueda por tarareo:** con catálogo de audio real, el desempeño no superó al azar. Se diagnosticó un sesgo sistemático relacionado con propiedades del contorno de referencia (correlación estadísticamente significativa entre la posición en el ranking y características del contorno), no explicado únicamente por errores de octava. Se documentaron y descartaron varias correcciones exploratorias (normalización por referencia, plantillas de tarareo, comparación hum-vs-hum) antes de concluir que el enfoque de contorno+DTW, tal como estaba planteado, tenía una limitación estructural frente a audio real.

Este hallazgo llevó a un cambio de enfoque: de un sistema puramente basado en melodía a un sistema híbrido donde la vía de letra cantada es la que efectivamente resuelve el caso de uso.

## Decisiones técnicas destacadas

- **DTW de subsecuencia en vez de DTW clásico:** el DTW estándar fuerza la cobertura completa de la referencia, lo que no discrimina bien cuando el fragmento tarareado es parcial. Se implementó una variante de subsecuencia (matriz de costo propia en NumPy, condición de frontera D(0,j)=0) que compara el fragmento contra cualquier subsegmento de la referencia.
- **Migración de catálogo MIDI a audio real:** el catálogo inicial (subconjunto del Lakh MIDI Dataset) permitió validar la arquitectura rápidamente, pero ocultaba problemas que solo aparecieron al evaluar contra grabaciones reales — una decisión metodológica consciente de empezar simple e iterar.
- **Representación por notas vs. por cuadros:** el contorno melódico se segmenta en notas discretas (suavizado por mediana, umbral de segmentación en semitonos) en vez de usarse cuadro a cuadro, para reducir ruido de pitch tracking.
- **Manejo de fallas en dos capas:** errores de entrada (formato no soportado) devuelven 400; errores de procesamiento (contorno inválido, texto insuficiente) devuelven 422, separando claramente errores de cliente de errores de dominio.

## Capturas

**Búsqueda por letra cantada — resultado con coincidencia de voz resaltada:**

![Resultado de búsqueda por letra](screenshots/resultado-letra.png)

**Flujo de tarareo — aportar grabación para ampliar el catálogo:**

![Aportar tarareo](screenshots/aportar-tarareo.png)

**Tarareo — resultado con comparación de curvas de contorno melódico:**

![Resultado de búsqueda por tarareo](screenshots/resultado-tarareo.png)

**Modo tarareo marcado explícitamente como experimental:**

![Modo tararear experimental](screenshots/modo-tararear.png)

## Stack técnico

**Backend:** Python, FastAPI, Pydantic, SQLite
**Audio/DSP:** pYIN (pitch tracking), NumPy, Demucs (separación de fuentes), FluidSynth
**NLP/Voz:** faster-whisper (transcripción), RapidFuzz (fuzzy matching)
**Frontend:** HTML/CSS/JS vanilla, MediaRecorder API
**Integraciones externas:** Genius API, Deezer API (respaldo de búsqueda en línea)

## Aprendizajes

- Evaluar contra datos sintéticos puede ocultar fallas estructurales que solo emergen con datos reales; el pivote metodológico fue posible por haber dejado el catálogo MIDI reemplazable desde el diseño inicial.
- Documentar y descartar hipótesis negativas (las correcciones exploratorias que no funcionaron) es tan valioso como documentar lo que sí funcionó, especialmente para justificar decisiones de alcance.
- Separar claramente las dos modalidades de búsqueda (melodía / letra) permitió que el fallo de una no bloqueara el proyecto completo.

## Próximos pasos

- Investigar por qué el enfoque de contorno+DTW no generaliza a audio real (posible exploración de embeddings aprendidos en vez de features hechas a mano).
- Ampliar el catálogo de referencia.
- Explorar un modelo híbrido que combine ambas señales (melodía + letra) cuando ambas estén disponibles.
