# Requerimientos

Fuentes:
- "Contrato de Servicios" (Google Drive, 26/11/2026).
- Diseño aprobado: **Opción B, PWA a la medida**, en el canvas
  https://claude.ai/artifact/YSqXnCZshev4yQRqXW3Z5s (pantallas B1 Agenda, B2 Evento y estimación, B3 Recetario e inventario).
- Solicitudes posteriores del cliente (Manuel Reyna), registradas abajo con su fecha.

## Atributos de calidad (contrato)
Práctico · Intuitivo · Rápido · Accesible desde móvil (mobile-first, pantalla base 390×844).

---

## RF-01 Agenda de eventos (TPTEV)
- Calendario/agenda de eventos (vista semanal + lista de próximos eventos).
- Cada evento: nombre, fecha/hora, lugar, número de invitados, equipo asignado y avance del checklist.
- Asignación de **utilería**, **insumos** y **empleados** a cada evento.
- Diseño B: integración con Google Calendar (el equipo recibe la invitación).

## RF-02 Checklist del evento
- Lista marcable de lo que se lleva al evento, con responsable por artículo.
- Barra de avance ("3 de 5 listos").
- Acciones: "Avisar al equipo" y "Lista de compras".

## RF-03 Recetario, inventario y estimación (Gominolas)
- Recetario: cada receta tiene un **rendimiento base** (p. ej. "rinde 10 porciones") y sus ingredientes con cantidad por receta.
- Inventario básico: existencia y mínimo por ingrediente; alerta "Por surtir" cuando está bajo el mínimo.
- Estimación por evento: cantidad necesaria vs. existencia, con estado "Alcanza" / "Faltan X".

## RF-04 Multiusuario
- Acceso con cuenta de Google para todo el equipo.
- Roles: **Administrador** (Manuel) crea y edita; **Equipo** consulta y marca el checklist el día del evento.
- Objetivo: delegar la planificación de los eventos.

## RF-05 Estimación por producto y porciones (solicitud del 30/11/2026)
> Propuesta de número: el cliente lo dejó "sin clasificar". Amplía RF-02 y RF-03.

**Descripción:** al evento se le agregan productos del recetario, cada uno con su número de porciones.
Con eso el sistema calcula solo lo que hay que preparar y lo que hay que llevarse.

### CU-01: Evento con 150 esquites
Palabras del cliente:
> "Que lleva el evento: Esquites. Cuántas porciones: 150. Y en automático marque que llevan esos 150 esquites.
> Y ya aquí que abra 2 apartados: **Recetario**, que lleva ese esquite de 150 personas.
> **Que debes llevarte para tu evento**, y ahí va: Caja, 150 esquites, 150 vasos, 150 cucharas, servilletas y todo así."

Flujo:
1. En el evento, el usuario elige un producto (Esquites) y escribe las porciones (150).
2. El sistema escala la receta: `cantidad = cantidad_por_receta × porciones / rendimiento_base`.
3. Se muestran dos apartados:
   - **Recetario (preparación):** ingredientes escalados para 150 porciones, comparados con el inventario (Alcanza / Faltan).
   - **Qué debes llevarte:** el producto terminado (150 esquites), los materiales de servicio
     (150 vasos, 150 cucharas, servilletas…) y el equipo/utilería (caja). Esta lista alimenta el checklist del evento (RF-02).

Reglas derivadas:
- Una receta tiene **dos tipos de componentes**: *ingredientes* (se consumen al preparar) y *materiales para llevar*
  (desechables y utilería, con su propia proporción por porción, p. ej. 1 vaso/porción, 2 servilletas/porción, 1 caja por evento).
- Un evento puede llevar **varios productos**, cada uno con sus propias porciones; las listas se suman.
- Las porciones se capturan con un campo numérico (no solo con botones de ±10).
- Piezas se redondean hacia arriba; peso/volumen con hasta 2 decimales.
