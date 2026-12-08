# Blast · Sistema interno

Sistema de gestión de **Blast** (audio, iluminación, pantallas LED y estructuras para eventos · Caracas).
Funciona en el navegador, en computadora y celular, sin instalar nada.

**Entrar:** https://blastprosound.github.io/blast-sistema/

> Si no ves los cambios nuevos, agrega `?v=` y un número al final del link (ej. `?v=80`) para saltarte la versión guardada del navegador.

---

## Qué hace

| Módulo | Para qué sirve |
|---|---|
| **Dashboard** | Resumen del año: facturado, utilidad, eventos y pendientes. |
| **Registro** | Todas las transacciones (cobros y pagos) por evento, con código `DDMMAA-XX`. Filas ordenables dentro de cada evento. |
| **Cuentas pendientes** | Por cobrar (con botones *Cobrado* y *Abono*) y por pagar agrupado por persona. |
| **Balance** | Dinero de cada socio y **flujo de caja**: disponible, por cobrar, por pagar, reserva para eventos y proyección. Historial de cambios. |
| **Estadísticas** | Facturación y utilidad por mes, año y tipo de evento. Resumen por persona: honorarios, comisiones y utilidades. |
| **Cotizaciones** | Generador con base de precios, varias propuestas por cliente, PDF (`BLAST COT ddmmaa-XX`) y envío por WhatsApp. |
| **Seguimiento** | Tablero desde la solicitud hasta el cierre: Solicitud → Preparación → Enviada → Producción → Ejecución → Cierre. Motivos y métricas de lo que no se dio. |
| **Logística** | Equipos, personal y lista de carga por evento (PDF y copiar para WhatsApp), con orden de equipos configurable. |
| **Calendario y clientes** | Eventos por fecha y clientes ordenados por utilidad. |
| **Portal del personal** | Cada persona ve sus eventos, la lista de equipos y responde disponibilidad, sin información económica. |
| **Visuales y renders** | Herramienta aparte (`renders.html`) dentro del sistema (ver abajo). |

### Visuales y renders (`renders.html`)

- **Visuales:** contenido animado para pantallas LED. Toma la forma real de las pantallas del escenario 3D y permite poner logos con tiempos y efectos. Exporta MP4 y PNG.
- **Escenario 3D:** armado tipo lego de:
  - truss, esquinas, bases y espaciadores;
  - tarimas, escaleras y barandas;
  - toldos (incluye los de festejo drapeados);
  - pantallas LED, audio y luces;
  - personas y mobiliario.

  Incluye mapa de cobertura de sonido, medidas, PDF de plano de montaje, video y proyectos guardados por evento.

## Roles

`admin` · `gestor` · `productor` · `staff`. Cada usuario ve solo los módulos que tiene permitidos. Los permisos se editan en Configuración.

## Cómo está hecho

- **Archivos:** `index.html` (sistema) y `renders.html` (visuales y 3D). Son páginas únicas con todo adentro.
- **Base de datos y usuarios:** Supabase (tablas con seguridad por fila, archivos en Storage y funciones para correos).
- **Librerías:** supabase-js, three.js, jsPDF y mp4-muxer, cargadas desde CDN.
- **Publicación:** GitHub Pages desde la rama `main`.

## Cómo actualizar

1. Sube el archivo nuevo (`index.html` o `renders.html`) con **Add file → Upload files** y confirma con *Commit changes*.
2. Si la versión trae SQL, córrelo antes en Supabase → SQL Editor.
3. Abre el sistema con `?v=` y un número nuevo para ver los cambios.

---

Uso interno de Blast. No compartir claves ni datos de clientes en este repositorio.
