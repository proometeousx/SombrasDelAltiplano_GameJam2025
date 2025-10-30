# 🌑 Sombras del Altiplano – Game Jam Horror Fest 2025 🎮

Juego 2D de **terror psicológico y sigilo** inspirado en los mitos del altiplano boliviano.  
Desarrollado por el equipo **“Las Sombras del Altiplano”** durante la **Game Jam Horror Fest 2025 – UNIFRANZ La Paz**.

---

## 👥 EQUIPO DE DESARROLLO

| Rol | Integrante | Responsabilidades |
|-----|-------------|-------------------|
| 🧭 **Líder / Integración / Entorno / Sonido / Narrativa** | **Vicente Claros** | Organización general, entorno, luces, sonido ambiental, commits de control (`master`). |
| 🎮 **Jugador / Control / Interacción** | **Marcelo Escobar** | Movimiento del jugador, colisiones, control y animaciones. |
| 👁️ **IA / Enemigos / Patrullas / Comportamiento** | **Ignacio** | Comportamiento de enemigos, detección y rutinas de IA. |
| 🎨 **Arte / Escenarios / UI / Sonido** | **Carla** | Fondos, sprites, música, efectos y elementos visuales. |

---

## ⚙️ REQUERIMIENTOS TÉCNICOS

- **Motor:** Godot Engine 4.3 (renderer: *Standard → Mobile*)
- **Lenguaje:** GDScript
- **Estilo visual:** 2D side-view o cenital (terror andino nocturno)
- **Iluminación:** CanvasModulate + PointLight2D global
- **Control de versiones:** GitHub (Desktop)

---

## 🧭 ESTRUCTURA DEL REPOSITORIO

SombrasDelAltiplano_GameJam2025/
│
├── assets/ → Recursos optimizados (arte, música, SFX)
│ ├── art/ → Sprites, fondos y tilesets
│ ├── music/ → Música ambiental (.ogg)
│ ├── sfx/ → Efectos de sonido (viento, pasos, eco)
│ └── fonts/ → Tipografías
│
├── assets_raw/ → Archivos originales pesados (NO se suben a GitHub)
│ ├── psd/ → Archivos de Photoshop/Krita
│ └── wav/ → Audios sin comprimir
│
├── scenes/ → Escenas principales del juego
│ ├── world/ → Entorno principal (Main.tscn, luces)
│ ├── characters/ → Jugador y NPCs
│ ├── enemies/ → Enemigos e IA
│ └── ui/ → Menús y HUD
│
├── scripts/ → Código GDScript
│ ├── player/ → Lógica del jugador
│ ├── enemies/ → IA y rutinas
│ ├── system/ → Lógica global, ambiente, sonido
│ └── ui/ → Scripts de interfaz
│
├── addons/ → Plugins (si se usan)
│
├── .gitignore → Archivos/carpetas excluidas de Git
├── project.godot → Configuración principal del proyecto
├── README.md → Descripción general (este archivo)
└── WORKFLOW.md → Flujo de trabajo en GitHub


---

## 🔄 FLUJO DE TRABAJO EN GITHUB

### Estructura de ramas

master → Rama de control del jurado (Vicente)
└── main → Rama de integración general del equipo
├── feature/entorno-vicente
├── feature/jugador-marcelo
├── feature/ia-ignacio
└── feature/arte-carla


### Regla de commits
| Tipo | Prefijo | Ejemplo |
|------|----------|----------|
| Nueva función | `feat:` | `feat: agrega animación del jugador` |
| Corrección | `fix:` | `fix: corrige bug de colisión` |
| Mantenimiento | `chore:` | `chore: limpia estructura del proyecto` |
| Control (Vicente) | `control:` | `control: integración revisada hasta 11:45` |

---

## 📋 PASOS PARA CLONAR Y TRABAJAR

1. **Clonar repositorio:**  
   `https://github.com/proometeousx/SombrasDelAltiplano_GameJam2025.git`
2. **Crear rama personal:**  
   `feature/ia-ignacio`, `feature/arte-carla`, etc.
3. **Commit y Push frecuentes:**  
   mínimo cada hora o bloque de avance.
4. **Vicente integra en `main`.**
5. **Vicente hace commit de control en `master`** con mensaje:

---

## 🎯 CONTROL DEL JURADO

| Rama | Revisión | Responsable | Frecuencia |
|-------|------------|-------------|-------------|
| `master` | Control oficial | Vicente | Cada hora o bloque de evaluación |
| `main` | Integración | Vicente | Continua |
| `feature/*` | Trabajo individual | Cada miembro | Permanente |

> ⏱️ Tolerancia de 15–20 minutos por control.  
> ❌ Los últimos 10 equipos con menor puntaje en GitHub serán eliminados.

---

## 💬 CREDITS

> Creado por estudiantes de Ingeniería de Sistemas – UNIFRANZ La Paz  
> Equipo: **Las Sombras del Altiplano**  
> Game Jam Horror Fest 2025  
> “Cuando el viento del altiplano sopla, las sombras cobran vida...”

---
