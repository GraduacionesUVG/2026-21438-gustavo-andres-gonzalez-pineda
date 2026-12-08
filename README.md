# Sistema de posicionamiento en interiores con UWB para AR Tour UVG

**Desarrollo de sistema de posicionamiento preciso en interiores mediante sensores UWB para recorridos virtuales con realidad aumentada en la Universidad del Valle de Guatemala.**

Trabajo de graduación (modalidad Trabajo Profesional, Megaproyecto AR Tour UVG). Ingeniería en Ciencias de la Computación y Tecnologías de la Información, Universidad del Valle de Guatemala.

## Descripción

Este proyecto es un sistema de localización precisa en interiores para **AR Tour**, una aplicación de realidad aumentada que guía a los visitantes por el Centro de Innovación y Tecnología (CIT) de la UVG.

Las soluciones anteriores usaban códigos QR o *sensor fusion*, que acumula error con el tiempo. Este sistema usa sensores **Estimote UWB (Ultra‑Wideband)** distribuidos en el edificio:

1. El dispositivo iOS mide la distancia a cada sensor UWB con el SDK de Estimote.
2. Un algoritmo de **trilateración** estima la posición 2D del usuario a partir de esas distancias.
3. Un **filtro de Kalman** combina la trilateración con los datos del acelerómetro (CoreMotion) para reducir el ruido (*jitter*).
4. Un **plugin nativo en Swift** expone la posición filtrada a **Unity**. Unity la usa para dibujar flechas y puntos de interés en realidad aumentada.

Este repositorio contiene el módulo de posicionamiento: el plugin `UWBplugin` y una app de pruebas nativa, `UWBTestApp`.

### Arquitectura

![Arquitectura del sistema](capturas/captura-11.jpg)

### API expuesta a Unity

El plugin exporta estas funciones C (`@_cdecl`), que Unity llama con `[DllImport("__Internal")]`:

| Función | Descripción |
|---|---|
| `setAnchorMap(const char* json)` | Recibe un JSON con la posición `{x, y, z}` de cada sensor UWB, indexado por su ID. |
| `start()` | Inicia el plugin y el coordinador de posición. Antes hay que llamar a `setAnchorMap`. |
| `stop()` | Detiene el plugin y libera las referencias. |
| `getCoords()` | Devuelve la última posición filtrada en JSON, por ejemplo `{"x": 1.2, "y": 3.4}`. |
| `freeCString(char* ptr)` | Libera la cadena que devuelve `getCoords`. |
| `triggerUIRefresh()` | Refresca la interfaz de la app de pruebas. |

## Tecnologías Utilizadas

- **Swift 5** / iOS (UIKit, CoreMotion)
- **Estimote UWB SDK** (`EstimoteUWB.xcframework`, incluido en `src/`)
- **Unity** (consume el plugin nativo para la aplicación de realidad aumentada)
- **Xcode** / `xcodebuild`
- Trilateración y **filtro de Kalman** (implementación propia)

## Requisitos Previos

- macOS con **Xcode 16+**
- Un **iPhone con chip U1/U2** (UWB), por ejemplo iPhone 11 o posterior, con **iOS 18.2+**. El simulador no tiene UWB.
- Una cuenta de desarrollador de Apple para firmar la app en el dispositivo
- **Sensores Estimote UWB** instalados y una configuración física que coincida con el mapa de anclas JSON
- (Opcional) **Unity** con soporte para iOS, para integrar el plugin en la aplicación AR

## Instalación

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/gusanitor8/2026-21438-gustavo-andres-gonzalez-pineda.git
   cd 2026-21438-gustavo-andres-gonzalez-pineda/src
   ```

2. Dependencias: el SDK de Estimote ya viene incluido como `EstimoteUWB.xcframework`, así que no hay que instalar nada más.

3. Variables de entorno: el proyecto no las necesita. `src/.env.example` está solo como referencia.

4. Abrir el proyecto en Xcode:

   ```bash
   open UWBplugin.xcodeproj
   ```

   En *Signing & Capabilities*, seleccionar tu propio *Team* de desarrollo para los targets `UWBplugin` y `UWBTestApp`.

5. Configurar el mapa de sensores: editar o crear un JSON en `UWBplugin/Maps/` (o `UWBTestApp/Maps/`) con el ID y la posición de cada sensor:

   ```json
   {
     "6ff1848c4d8d7aaaa79cf02dab585f17": { "x": 19.541, "y": 20.76, "z": 2 }
   }
   ```

## Ejecución

**App de pruebas nativa (`UWBTestApp`):** seleccionar el scheme `UWBTestApp`, conectar el iPhone y ejecutar con ⌘R. La app se conecta a los sensores y muestra la posición estimada.

**Compilar el plugin para Unity:**

```bash
cd src
xcodebuild -scheme UWBplugin -configuration Release -sdk iphoneos \
  CONFIGURATION_BUILD_DIR=./Products -destination generic/platform=iOS
```

Después, copiar `Products/UWBplugin.framework` y `EstimoteUWB.xcframework` a `Assets/Plugins/iOS/` del proyecto de Unity, y llamar a `setAnchorMap` → `start` → `getCoords` desde C#.

## Capturas

Las capturas están en [`/capturas`](capturas/). Las primeras 10 son de la aplicación AR Tour en funcionamiento y las otras 5 son figuras técnicas del informe.

| # | Descripción |
|---|---|
| [1](capturas/captura-1.jpg) | Menú principal de AR Tour |
| [2](capturas/captura-2.jpg) | Conexión y sincronización con los sensores UWB |
| [3](capturas/captura-3.jpg) | Inicio del recorrido |
| [4](capturas/captura-4.jpg) | Flecha AR guiando hacia Bridge Business School |
| [5](capturas/captura-5.jpg) | Navegación AR con distancia al próximo destino |
| [6](capturas/captura-6.jpg) | Navegación cerca de las gradas |
| [7](capturas/captura-7.jpg) | Punto de interés: Bridge Business School |
| [8](capturas/captura-8.jpg) | Ruta hacia el Aula Inmersiva (50 % completado) |
| [9](capturas/captura-9.jpg) | Flecha AR apuntando al siguiente destino |
| [10](capturas/captura-10.jpg) | Punto de interés: Aula Inmersiva |
| [11](capturas/captura-11.jpg) | Arquitectura final del sistema |
| [12](capturas/captura-12.jpg) | Prueba de concepto en Unity |
| [13](capturas/captura-13.jpg) | Vista superior de la trayectoria del usuario en Unity |
| [14](capturas/captura-14.jpg) | Trayectoria sin filtro de Kalman |
| [15](capturas/captura-15.jpg) | Trayectoria con filtro de Kalman |

<p>
  <img src="capturas/captura-1.jpg" width="160">
  <img src="capturas/captura-4.jpg" width="160">
  <img src="capturas/captura-7.jpg" width="160">
  <img src="capturas/captura-10.jpg" width="160">
</p>

## Demo

El video demostrativo está en [`/demo/demo.mp4`](demo/demo.mp4). Muestra un recorrido real por el CIT de la UVG con la posición calculada por los sensores UWB.

## Documentación

El informe final del proyecto está en [`/docs/informe_final.pdf`](docs/informe_final.pdf).

El consentimiento de uso de foto y video firmado está en [`/docs/consentimiento_firmado.pdf`](docs/consentimiento_firmado.pdf).

## Estructura del repositorio

```
├── capturas/            # Capturas del sistema (15)
├── demo/demo.mp4        # Video demostrativo
├── docs/                # Informe final y consentimiento
└── src/
    ├── UWBplugin/       # Plugin nativo (framework) para Unity
    ├── UWBTestApp/      # App nativa de pruebas
    ├── EstimoteUWB.xcframework
    ├── UWBplugin.xcodeproj
    └── .env.example
```

Repositorio original del código: [AR-Tour-UVG/UWBPlugin](https://github.com/AR-Tour-UVG/UWBPlugin)

## Autores

- Gustavo Andrés González Pineda - 21438

Vo.Bo.: Ing. Dulce María Chacón, Ing. Cecilia Castillo

## Licencia

Uso académico, Universidad del Valle de Guatemala. El SDK de Estimote UWB se distribuye bajo los términos de Estimote, Inc.
