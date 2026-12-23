# Archival — Contexto del Proyecto

**Dominio:** archival.mx
**Infraestructura:** VPS con Cloudflare
**Modelo en uso:** GPT-6.3 Astra Pro (Alto)
**Fecha de última actualización:** 2024-12-22

## Qué es

Plataforma web para negocios locales (Villahermosa, Tabasco) que ofrece:

1. **Tiendas en línea** — catálogo de productos, búsqueda, mayoreo, pedidos
2. **Agenda en vivo** — sistema de citas con calendario semanal/mensual
3. **Video intro "Archie"** — personaje animado de bienvenida con barra de progreso y efectos de sonido

## Agenda en vivo — Funcionalidades

- Colores: verde (disponible), naranja (pendiente), rojo (ocupado)
- Vista semanal y mensual, desglose vertical por horas
- Contador de visitantes en vivo
- Multi-sucursal (Villahermosa, Cárdenas, etc.)
- Servicios con duración personalizable (ej: corte 1h, ondulado 4h)
- Tolerancia: si un servicio de 4h solo tiene 3h disponibles, se manda a revisión del dueño
- Bloqueo de 24h por inasistencia
- Integración con Google Calendar
- Login con cuenta Archival o Google
- Link personalizado por tienda: archival.mx/agenda/[nombre]
- QR para compartir tienda y agenda
- Previsualización antes de publicar
- Google Maps embebido para ubicación del negocio

## WhatsApp Cloud API

- Solicitud de cita por WhatsApp
- Botones de aprobación/rechazo para el dueño
- Ubicación incluida en el mensaje
- Pendiente: conectar cuenta empresarial y aprobar plantilla

## Panel Admin

- Habilitar/deshabilitar Premium y Agenda
- Pruebas de 24 horas sin cobro
- Autorizar hasta 10 sucursales
- Confirmación visual de cambios guardados
- Vencimiento automático de pruebas
- Personalización de colores, fondos, horarios, descansos, días libres

## Precios

| Concepto | Mensualidad |
|---|---|
| Archival Premium | $699 MXN |
| Agenda en vivo | $499 MXN |
| Total | $1,198 MXN |
| Sucursales extra | Cotización |

## Testing

- 100 pruebas automáticas
- 17 recorridos de navegador (Chromium + WebKit)
- Verificación en producción desde dominio público
- Pendiente: pruebas en iPhone físico, GPS real

## Optimización (22 dic 2024)

| Métrica | Antes | Después |
|---|---|---|
| Carga inicial portada (sin video) | 1.25 MB | 346 KB |
| Tipografía | 659 KB | 189 KB |
| Solicitudes catálogo | 18 | 14 |
| Búsqueda rápida (renders) | 11 | 1 |
| Consultas agenda | 2 | 1 |

72% menos datos iniciales. Video de Archie sigue siendo el recurso más pesado.

## Tienda ejemplo

- Loma Verde (lomaverde, sin guion)
- 1 sucursal autorizada
- Agenda habilitada y publicada
