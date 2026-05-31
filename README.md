# DrenaCruz AI — Sistema de Alerta Temprana para Inundaciones Urbanas

> **GDG Santa Cruz — Build with AI Hackathon 2026**
> Santa Cruz de la Sierra, Bolivia

---

## Equipo: YoniCodeo

| Integrante | Rol |
| :--- | :--- |
| Maria Ilse Romero Saavedra | Frontend / UI |
| Marco Guzman Montalvan | Backend / API |
| Alex Ticlla Choque | Mobile / Flutter |
| Adolfo Mendoza Ribera | IA / Integración |

---

## Descripción del Proyecto

**DrenaCruz AI** es una plataforma de dos productos que trabajan en conjunto para combatir el problema de canales obstruidos y el riesgo de inundaciones urbanas en Santa Cruz de la Sierra.

- **App Móvil (ciudadano):** Permite a cualquier persona reportar un canal obstruido con una foto, sin necesidad de crear una cuenta. La IA analiza la imagen, asigna un Score de Riesgo (1–10) y registra la ubicación GPS automáticamente.
- **Panel Web (operador municipal):** Permite a funcionarios del municipio ver los reportes priorizados por IA en un mapa de calor, gestionar tareas de limpieza y cerrar incidentes desde el navegador con login seguro.

Ambos productos comparten la misma base de datos en **Supabase (PostgreSQL)** y el mismo motor de IA: **Google Gemini 1.5 Flash**.

---

## Stack Tecnológico

| Capa | Tecnología |
| :--- | :--- |
| App Móvil | Flutter (Dart) |
| Panel Web | React 18 + Vite + React Leaflet |
| Backend API | Python 3.12 · FastAPI · SQLAlchemy 2.0 · Alembic |
| Base de Datos | Supabase (PostgreSQL) |
| Inteligencia Artificial | Google Gemini 1.5 Flash |

---

## Estructura del Repositorio

```
DrenaCruz/
├── drenacruz-app/        # App móvil en Flutter
├── drenacruz-frontend/   # Panel web en React + Vite
└── drenacruz-backend/    # API REST en FastAPI
```

---

## Videos de Demostración

| Recurso | Enlace |
| :--- | :--- |
| Demo Web (Panel Operador) | [Ver en YouTube](https://youtu.be/16rLoqSmF04) |
| Demo App Móvil | [Ver en YouTube Shorts](https://youtube.com/shorts/13ITpwkpf2I?feature=share) |

---

## Funcionalidades del MVP

- Reporte fotográfico ciudadano sin registro (móvil).
- Geolocalización automática por GPS del dispositivo.
- Análisis de imagen con IA y Score de Riesgo (1–10).
- Mapa de calor público visible desde la app móvil.
- Panel web con login para operadores municipales.
- Triage ordenado por riesgo y cierre de tareas.
- Personalización de marca por cliente (White Label básico).

---

## Instalación y Ejecución

Consulta el README de cada submódulo para instrucciones detalladas:

- [`drenacruz-backend/README.md`](./drenacruz-backend/README.md) — API FastAPI
- [`drenacruz-frontend/README.md`](./drenacruz-frontend/README.md) — Panel Web React

---

## Licencia

Proyecto desarrollado para el **GDG Santa Cruz — Build with AI Hackathon 2026**.
