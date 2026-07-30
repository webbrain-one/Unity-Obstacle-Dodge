

# Esquivar Obstáculos

Este repositorio es mi implementación del proyecto de tutorial "Object Dodge" del curso de Udemy: "Complete C# Unity 3D Game Development in Unity 6".


## Demo del Progreso Actual

https://github.com/user-attachments/assets/3132aa82-27dd-4b3e-8e6f-e3c05f716ad6

## Resumen

Es un proyecto sencillo de Unity donde el jugador mueve un objeto y debe esquivar obstáculos que caen/se desplazan. Este repositorio es un proyecto de aprendizaje/ejemplo que reproduce los ejercicios del tutorial y demuestra conceptos básicos de Unity:
- movimiento
- colisiones
- puntuación simple
- habilitación/deshabilitación de comportamientos de física
- etiquetado dinámico.

## Versión de Unity

Construido en la versión de Unity (desde `ProjectSettings/ProjectVersion.txt`):

```
m_EditorVersion: 6000.3.3f1
m_EditorVersionWithRevision: 6000.3.3f1 (ef04196de0d6)
```

Utilice Unity Editor 6.x (el mismo canal/compilación) al abrir este proyecto para obtener la mejor compatibilidad.

## Requisitos / Paquetes

- El proyecto utiliza los ejes de entrada integrados de Unity (`Input.GetAxis("Horizontal")` / `Input.GetAxis("Vertical")`) para el movimiento del jugador (teclas WASD o flechas).
- Se incluye un archivo `Assets/InputSystem_Actions.inputactions`; sin embargo, el script de movimiento actual utiliza la API de entrada legada. Si pretende utilizar el nuevo paquete Input System, conecte esas acciones y actualice el código de movimiento.
- La configuración del proyecto incluye la configuración de URP (`ProjectSettings/URPProjectSettings.asset`): es posible que necesite tener instalado el paquete Universal RP para coincidir con la configuración de renderizado. Si al abrir el proyecto ve advertencias relacionadas con paquetes, abra Window > Package Manager e instale los paquetes que falten (Input System, Universal RP) según sea necesario.

## Controles

- Movimiento: WASD o teclas de flecha (asignadas a los ejes `Horizontal` y `Vertical` a través del Input Manager de Unity).

## Scripts (resumen)

Los scripts principales del juego se encuentran en `Assets/Scripts/`:

- `Mover.cs` — Gestiona el movimiento del jugador. Utiliza `Input.GetAxis("Horizontal")` y `Input.GetAxis("Vertical")` para mover el GameObject. Registra instrucciones simples en la consola en `Start()`.
- `Dropper.cs` — Oculta las mallas y desactiva la gravedad inicialmente; tras un retraso configurable, habilita el renderizador de malla y la gravedad para que los objetos caigan en la escena.
- `ObjectHit.cs` — Cuando el jugador colisiona con un objeto que lleva este script, el objeto cambia de color a rojo y su etiqueta se establece como `Hit`.
- `Scorer.cs` — Controla la puntuación: incrementa cuando el jugador colisiona con objetos que no han sido marcados previamente como `Hit` y registra el contador en la consola.

Estos scripts son intencionalmente pequeños y centrados para ajustarse al alcance de aprendizaje del tutorial.
