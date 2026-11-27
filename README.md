# Sistema autónomo de evasión de obstáculos para DJI Air 2S

[![Python 3.12](https://img.shields.io/badge/Python-3.12-blue.svg)](https://www.python.org/)
[![MAVSDK](https://img.shields.io/badge/Protocol-MAVLink%20%2F%20MAVSDK-orange.svg)](https://mavsdk.mavlink.io/)
[![OpenCV](https://img.shields.io/badge/Vision-OpenCV%204.10-green.svg)](https://opencv.org/)
[![TensorFlow Lite](https://img.shields.io/badge/AI-MiDaS%20v2.1%20TFLite-red.svg)](https://www.tensorflow.org/lite)
[![Status](https://img.shields.io/badge/Taller_Inv_Semana_07-Implementacion_Incremental-purple.svg)]()

Proyecto de tesis en Ingeniería de Sistemas para navegación reactiva, seguimiento de personas y evasión autónoma de postes, cableado y árboles en entornos urbanos mediante visión monocular en laptop.

## Documentación académica (Taller de Investigación - Glen Rodríguez)

Documentos correspondientes al avance desde la Semana 07:

* [Plan de implementación incremental](docs/PLAN_IMPLEMENTACION.md): descomposición por módulos (entradas, procesamiento, salidas), cronograma de tres hitos y métricas técnicas.
* [Matriz de gestión de riesgos](docs/MATRIZ_RIESGOS.md): riesgos técnicos, metodológicos y de gestión según las diapositivas 5 a 8.
* [Informe de pruebas y demostraciones (EXP-01 a EXP-06)](docs/INFORME_PRUEBAS_Y_DEMOSTRACIONES.md): registro de pruebas con parámetros de red (IP, puertos, pérdida de paquetes, FPS), latencias y mediciones de seguimiento y evasión.
* Bitácoras de prototipos:
  * [Prototipo v0.1](docs/prototipos/v0.1_README.md): pipeline base Sense-Plan-Act, normalización de tensores y VFH+.
  * [Prototipo v0.2](docs/prototipos/v0.2_README.md): enlace físico con DJI Air 2S, RosettaDrone y MAVSDK, despegue en prueba y corrección de bloqueos WDAC/OpenCV.
  * [Prototipo v0.3](docs/prototipos/v0.3_README.md): máquina de estados finitos (FSM), HUD, telemetría y diagnóstico RTSP.
  * [Prototipo v1.0 (Semana 10)](docs/prototipos/v1.0_README.md): vuelo a 1.50 m, seguimiento de persona, evasión reactiva con MiDaS v2.1, freno de emergencia y arranque H.264 en 28 ms.
* [Gráficos de validación (300 DPI) y métricas](docs/graficos_tesis/tabla_metricas_tesis.md): curvas de altitud, evasión lateral, guiñada y latencia de punta a punta.

## Arquitectura del puente hardware-software

Como el DJI Air 2S es cerrado y no ejecuta scripts propios a bordo, el sistema opera mediante un puente inalámbrico:

1. **Dron DJI Air 2S:** transmite por enlace OcuSync hacia el control remoto.
2. **Puente Android (RosettaDrone):** teléfono o tablet conectado por USB al control; traduce el SDK de DJI hacia MAVLink (`UDP 19980`) y retransmite video H.264 por RTSP (puerto `8554`).
3. **Estación en tierra (laptop):** procesa el video en Python y envía comandos de velocidad en modo Offboard mediante MAVSDK.

```text
[DJI Air 2S] <== Radio OcuSync ==> [Control Remoto] <== USB ==> [Tablet RosettaDrone]
                                                                        ||
                                                              (Wi-Fi UDP / RTSP)
                                                                        ||
                                                                        \/
                                                       [Laptop: Pipeline Python]
                                                       (MiDaS + HOG + VFH+ + FSM)
```

## Pipeline Sense-Plan-Act

```mermaid
flowchart LR
    A[Cámara RTSP\ny Telemetría UDP] --> B(Captura sin buffer)
    B --> C{Percepción}
    C -->|RGB| D[Rastreo de persona\nOpenCV HOG]
    C -->|RGB| E[Profundidad 3D\nMiDaS v2.1 TFLite]
    E --> F[Histograma polar 1D\nDensidad de obstáculos]
    D & F --> G[Planificador VFH+\nFunción de costo]
    G --> H[Máquina de estados FSM\nSeguimiento / Evasión]
    H --> I[Controlador Offboard\nVelocityBodyYawspeed]
    H --> J[(Bitácora CSV\nLogs y Profiler)]
```

### Estados de la máquina (FSM)

La transición entre seguimiento y escape corre en cuatro estados:

* `BUSQUEDA`: si la persona sale de cuadro, el dron espera o gira de forma controlada.
* `SEGUIMIENTO`: cuando el frente está libre, orienta la guiñada hacia la persona y avanza.
* `EVASION`: toma prioridad cuando la distancia mínima estimada cae por debajo de $1.5\text{ m}$ o si el ángulo VFH+ diverge más de $8^\circ$.
* `REANUDANDO`: realinea la cámara con el objetivo después de esquivar hasta quedar en $|\theta_{evasion} - \theta_{objetivo}| \le 3^\circ$ antes de volver a seguimiento.

## Versiones y prototipos

| Versión | Qué implementa | Estado | Enlaces |
| :---: | :--- | :---: | :--- |
| `v0.1` | Pipeline modular, VFH+ inicial y ajuste de disparidad monocular | Completado | [Código y README v0.1](prototipos/v0.1/) |
| `v0.2` | Enlace real DJI Air 2S, MAVSDK 3.17, HOG frente a WDAC y primer despegue | Completado | [Código y README v0.2](prototipos/v0.2/) |
| `v0.3` | FSM, registro de métricas a 30 Hz y prueba de flujo RTSP | Completado | [Código y README v0.3](prototipos/v0.3/) |
| `v1.0` | Ascenso a 1.50 m, persecución humana, evasión MiDaS, freno de emergencia y bootstrap H.264 | Completado | [prototipo_completo_tesis.py](prototipo_completo_tesis.py) \| [Manual](docs/prototipos/v1.0_README.md) |

## Instalación y ejecución

```bash
git clone https://github.com/Gus7Ghost/Tesis-Evasion-Air2S.git
cd Tesis-Evasion-Air2S
python -m venv venv
# Windows PowerShell:
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Coloca el modelo `midas_v21_small_256.tflite` dentro de `models/` y revisa los puertos en `config.yaml`:

```yaml
network:
  mavsdk_connection: "udp://:19980"
  video_stream_uri: "rtsp://192.168.43.54:8554/fpv"
```

Modos de ejecución de `prototipo_completo_tesis.py`:

* Vuelo real con motores a 1.50 m (opcional `--auto-takeoff` tras cuenta de 3 s):

```bash
python prototipo_completo_tesis.py --drone --fly
```

* Prueba en tierra sin encender hélices (cámara y sensores activos):

```bash
python prototipo_completo_tesis.py --drone
```

* Simulación local usando la webcam de la laptop:

```bash
python prototipo_completo_tesis.py --webcam
```

Teclas disponibles durante la ejecución (consola o ventana OpenCV):

* `[T]`: despegue y ascenso a 1.50 m.
* `[O]`: activa o desactiva el control Offboard.
* `[ESPACIO]`: freno de emergencia y hover.
* `[L]`: aterrizaje inmediato.
* `[Q]`: aterrizaje y salida del programa.

## Scripts de análisis e informes

* Gráficos de tesis a 300 DPI en `docs/graficos_tesis/`:

```bash
python generar_graficos_tesis.py
```

* Informe Word en formato APA 7 (Semana 10):

```bash
python generar_informe_semana10_docx.py
```
