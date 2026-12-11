# Nahuel · Portfolio de proyectos

Desarrollo aplicaciones para resolver problemas concretos: organizar salidas, gestionar un aula, planificar viajes y simplificar procesos operativos. Trabajo en la interfaz, la lógica de negocio y la puesta en funcionamiento de cada flujo.

| Proyecto | Qué resuelve | Qué podés ver |
| --- | --- | --- |
| [WAYOUT](#wayout) | Descubrir eventos y encontrar estacionamiento comercial. | App pública y captura |
| [Sion](#sion) | Organizar inscripciones, asistencia y calificaciones. | Captura y código público |
| [FamilyTrip](#familytrip) | Planificar un viaje por días con un mapa interactivo. | Captura y caso técnico |
| [Operations Management System](#operations-management-system) | Centralizar ruteos, vacaciones y procesos administrativos. | Resumen funcional |

## WAYOUT

Soy cofundador de WAYOUT. La app conecta planes y eventos con estacionamientos comerciales. Desde el mapa se puede abrir la ficha de un plan y buscar cocheras cercanas. Para eventos con venta habilitada, el flujo de entradas se integra con Mercado Pago.

**Tecnologías:** Flutter y Dart para la app, Google Maps para exploración, Supabase para datos y autenticación, y Firebase Hosting y Cloud Functions para publicación y servicios.

**Decisión técnica:** separar el acceso a la compra de la confirmación de pago. Abrir el checkout no confirma una entrada; la confirmación se procesa del lado del servidor.

[Abrir WAYOUT](https://wayoutapp.com.ar/) · [Ver captura completa](assets/wayout-agenda.png)

<img src="assets/wayout-agenda.png" alt="Captura histórica de la agenda móvil pública de WAYOUT, con fecha, imagen y precio de un evento" width="280">

*Captura del catálogo público de un evento de diciembre de 2026.*

## Sion

Plataforma web de gestión académica. Permite organizar materias, inscribir alumnos, llevar asistencia y registrar calificaciones. También incluye un módulo de recibos con historial y exportación a PDF.

**Tecnologías:** HTML, CSS, JavaScript, Supabase Auth y PostgreSQL.

**Qué mirar en el código:** la interfaz web, el modelo de datos que vincula alumnos y materias, y la separación entre el acceso autenticado y la gestión académica.

[Ver el código público de Sion](https://github.com/NahuelYaiir/Sion-educational-platform)

![Tablero docente de Sion con materias, inscripciones y asistencia de ejemplo](assets/sion-docente.png)

*Demostración: materias, estudiantes y registros ficticios.*

## FamilyTrip

Planificador de viajes con itinerario por día, mapa interactivo, búsqueda de lugares y organización de gastos. Permite mover actividades entre días sin perder el resto del itinerario.

**Tecnologías:** React, TypeScript, Google Maps y Places API, Cloudflare D1 y Drizzle ORM.

**Decisión técnica:** mantener una copia local del itinerario y una cola de cambios para sincronizar cuando vuelve la conexión. La app y los datos del viaje son privados.

![Itinerario de FamilyTrip con selector de día, actividades y estados de visita ficticios](assets/familytrip-itinerario.png)

*Demostración: fechas, actividades y presupuestos ficticios, sin direcciones privadas.*

## Operations Management System

Sistema de gestión operativa que reúne ruteos, vacaciones y tareas administrativas. El objetivo es reducir el trabajo manual y dar un lugar común para seguir los pendientes de cada proceso.

**Alcance:** gestión de rutas operativas, organización de vacaciones y automatización de tareas administrativas. No se incluyen capturas internas, datos del equipo ni código de este sistema.

---

Este portfolio incluye únicamente material apto para compartir. Los repositorios privados y los datos de usuarios, familias y organizaciones no forman parte de esta publicación.
