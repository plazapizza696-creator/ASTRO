# Mapa de Chats y Tareas Codex

> Inventario completo de los chats en ChatGPT Codex (GPT-6.3 Astra Pro). Los chats fijados son los hubs principales; los subchats Codex comparten workspace y reciben broadcast del mismo contenido.

## Chats Fijados (Hubs)

| Chat | Función |
|---|---|
| Juez General | Coordinación central, aprobaciones y decisiones |
| Juez Archival | Gestión de archival.mx (tiendas + agenda) |
| FENIX · Pendientes de hoy | Lista de pendientes diarios y seguimiento |
| Automatiza Phone Panel y contenido | Panel de llamadas y automatización |
| VIDEO MANAGER | Gestión de videos, edición, Social Publisher |
| DROP SHIPING | E-commerce con Dropi, productos, Meta Ads |

## Subchats Codex (Tareas Locales)

Todos estos comparten el mismo workspace Codex conectado a la Mac. Reciben mensajes broadcast desde los chats fijados (principalmente DROP SHIPING).

### Relacionados con Drop Shipping / Ecom
| Subchat | Contexto |
|---|---|
| Genio Drop SHIPING | Metodología del curso Ecom Cursos (Rogelio Herrera), análisis de productos, umbrales de rendimiento |
| WININIG PRODUCTS | Análisis de productos ganadores (mismo contenido que Genio) |
| Analizar productos de Dropy | Chat regular — análisis de productos Dropi, referencia a Meta Ads |

### Relacionados con Video / Contenido
| Subchat | Contexto |
|---|---|
| Video EDITOR | Edición de video para anuncios |
| Crear guiones detallados para videos | Guiones de 30s para productos (Pliega, Volca, Porciona) |
| Virality Predictor | Predicción de viralidad de contenido |
| ANIMACIÓN · Historias y movimiento | Animación para contenido |
| BLENDER | Modelado 3D / renders |
| HIGGSFIELD · Seedance y WAN | Herramientas de video AI (Seedance, WAN) |
| Investiga edición profesional de podcast | Investigación de edición de podcast |

### Relacionados con Archival
| Subchat | Contexto |
|---|---|
| Archival · Seguridad defensiva y continuidad | Seguridad de archival.mx |

### Relacionados con Phone Panel
| Subchat | Contexto |
|---|---|
| Phone Panel · Estadísticas en segundo… | Estadísticas y métricas del panel de llamadas |

### Otros / Soporte
| Subchat | Contexto |
|---|---|
| AYUDADOR | Asistente general |
| iPhone X · Wi-Fi sin reiniciar | Soporte técnico iPhone |
| iPhone 15 · TikTok y YouTube | Configuración de apps en iPhone |
| Calendario de vacaciones JCF | Calendario laboral |
| Confirmar acceso al celular | Configuración de acceso remoto |
| Hola Chat (Teams) | Problemas con Microsoft Teams |
| Hola Chat (ayuda del día) | Asistencia general diaria |
| 2 | (sin nombre claro) |
| Gallardo · Estudio, voz y plan de videos | Producción de contenido con Gallardo |

## Chats Regulares (No Codex)
- Respuesta profesional de renta
- Lugares elegantes para cenar
- Copias de llaves en Villahermosa
- Comunicado vacacional
- Desviar llamadas de oficina
- Seleccionar respuestas correctas
- Uso de Ludlev
- Convertir minutos a horas
- Pronunciación en francés
- Rímel Prosa ideal
- Código Mastercard Cinépolis 2x1

## Arquitectura

```
ChatGPT Codex (GPT-6.3 Astra Pro)
├── Chats Fijados (6 hubs)
│   ├── Juez General ──────────── coordinación
│   ├── Juez Archival ─────────── archival.mx
│   ├── FENIX ─────────────────── pendientes
│   ├── Automatiza Phone Panel ── llamadas
│   ├── VIDEO MANAGER ─────────── video
│   └── DROP SHIPING ──────────── ecom ──┐
│                                        │ broadcast
├── Codex Tasks (workspace compartido) ◄─┘
│   ├── Genio Drop SHIPING (curso Rogelio)
│   ├── WININIG PRODUCTS
│   ├── Video EDITOR
│   ├── Crear guiones
│   ├── Virality Predictor
│   ├── ANIMACIÓN
│   ├── BLENDER
│   ├── HIGGSFIELD
│   ├── Archival · Seguridad
│   ├── Phone Panel · Estadísticas
│   └── ... (19+ tareas)
│
└── Chats Regulares (consultas puntuales)
```

## Notas
- Los Codex tasks comparten workspace: un mensaje enviado desde DROP SHIPING llega a todos
- El contexto pesado (curso de Rogelio) está en archivos del workspace Codex, no en los mensajes
- Referencia de archivos internos: `operacion/aprobar/YYYY-MM-DD/JUEZ_CODEX.md`, `trafico/DIAGNOSTICO_*.md`
