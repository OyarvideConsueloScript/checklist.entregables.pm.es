# Checklist: ¿mi historia de usuario está lista?

## Formato

> **Como** [rol concreto], **quiero** [acción o capacidad], **para** [resultado que me importa].

Ejemplo: *Como supervisor de turno, quiero ver el scrap acumulado por máquina en la última hora, para decidir si paro la línea antes de cerrar el lote.*

## Checklist

### Contenido
- [ ] El **rol** es específico ("operario de guillotina", no "usuario").
- [ ] La **acción** describe lo que la persona necesita hacer, no una pantalla ni una tecnología.
- [ ] El **para qué** expresa un beneficio real y verificable.
- [ ] Refleja un problema que viste en entrevistas u observación, no una idea nacida en el escritorio.

### Tamaño y claridad (criterios INVEST)
- [ ] **Independiente**: se puede construir sin esperar a otras historias (o la dependencia está anotada).
- [ ] **Negociable**: deja espacio para discutir cómo resolverla.
- [ ] **Valiosa**: entrega valor por sí sola a alguien.
- [ ] **Estimable**: el equipo entiende lo suficiente para estimarla.
- [ ] **Pequeña**: entra en un sprint o ciclo de trabajo.
- [ ] **Testeable**: se puede comprobar si está lograda.

### Para que pueda empezar
- [ ] Tiene criterios de aceptación (ver `criterios-de-aceptacion.md`).
- [ ] Está definido quién la valida (negocio, calidad, planta).
- [ ] Se incluyen diseños, flujos o ejemplos de datos si hacen falta.
- [ ] Se anotaron restricciones (guantes, ruido, sin wifi, tablet compartida, turnos).
- [ ] Se identificaron casos borde y errores esperables.

## Cómo partir una historia grande
1. Por **paso del flujo** (primero cargar, después editar, después reportar).
2. Por **rol** (primero supervisor, después calidad).
3. Por **regla de negocio** (primero el caso común, después las excepciones).
4. Por **dato o variante** (primero una máquina, después todas).
5. Por **nivel de calidad** (primero manual, después automático).

## Errores frecuentes
- "Como usuario quiero un botón de exportar" → es una solución, no una necesidad.
- Historias técnicas disfrazadas ("como desarrollador quiero migrar la base"): llevalas como tareas técnicas aparte.
- Un "para" que repite la acción ("quiero ver el reporte para ver el reporte").
