# Laboratorio #9 – Panel de Domótica por Comandos de Voz (Audio + TensorFlow.js)

Prototipo web de control manos libres por comandos de voz directamente en el navegador mediante espectrogramas de audio (`BROWSER_FFT`), **TensorFlow.js (`1.3.1`)** y **`@tensorflow-models/speech-commands` (`0.4.0`)**.

- **Institución:** SENATI — Escuela de Tecnologías de la Información
- **Carrera:** Ingeniería de Software con IA
- **Curso:** Seminario IA 502 (Taller de Desarrollo de Aplicaciones con Machine Learning)
- **Docente:** Giancarlos Barboza
- **Estudiante:** CRUZ LLOCYA ALEJANDRO ALFREDO
- **Año:** 2026
- **Demo en vivo (GitHub Pages):** https://drocuxdev.github.io/lab09-domotica-voz-tfjs/

## Comandos soportados

| Clase del modelo | Acción en el panel | Indicador visual |
|---|---|---|
| `ENCENDER` | Activa la luz principal | Foco iluminado en amarillo (`💡`) + registro en historial |
| `APAGAR` | Apaga la luz principal | Foco en reposo (`🌙`) + registro en historial |
| `ALERTA` | Activa el modo alarma visual | Foco rojo parpadeante (`🚨`) + registro en historial |
| `Background Noise` | Ruido de fondo / silencio | Sin activación de dispositivos |

## Estructura del proyecto

```text
lab09-domotica-voz/
├── index.html                  # Interfaz web, estilos y lógica de inferencia Speech Commands
├── my_audio_model/
│   ├── metadata.json           # Etiquetas de clases y versión tfjsSpeechCommands (0.4.0)
│   ├── model.json              # Topología Conv2D de espectrogramas [43, 232, 1]
│   └── weights.bin             # Pesos entrenados del modelo (5.75 MB)
├── .gitignore
└── README.md
```

## Atribución del modelo base

El modelo de audio preentrenado (`my_audio_model/`) proviene del repositorio público [`DanielaMendoza4/DOMOTICA-VOZ`](https://github.com/DanielaMendoza4/DOMOTICA-VOZ/tree/main/my_audio_model), entrenado con Google Teachable Machine (Audio) para las 4 clases requeridas (`ALERTA`, `APAGAR`, `Background Noise`, `ENCENDER`).
