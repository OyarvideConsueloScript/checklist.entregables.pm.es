# Checklist: criterios de aceptación

Los criterios de aceptación dicen **cuándo una historia está terminada**, en términos que cualquiera pueda comprobar.

## Dos formatos

**A. Dado / Cuando / Entonces (Given / When / Then)**

> **Dado** que el operario inició sesión en la tablet de la línea 2,
> **cuando** registra un descarte indicando el motivo,
> **entonces** el sistema suma la cantidad al scrap del lote y muestra el nuevo total en menos de 2 segundos.

**B. Lista de reglas**

- El motivo del descarte es obligatorio.
- La cantidad debe ser un entero mayor que 0.
- Si no hay conexión, el registro se guarda y se sincroniza al reconectar.

Usá A para flujos con pasos; B para reglas y validaciones.

## Checklist

- [ ] Cada criterio es **verificable**: alguien puede decir "pasa" o "no pasa".
- [ ] Evita palabras vagas: "rápido", "fácil", "intuitivo", "amigable". Si aparecen, se reemplazan por un número o una prueba ("lo completa un operario nuevo en menos de 1 minuto sin ayuda").
- [ ] Cubre el **camino feliz**.
- [ ] Cubre **errores y casos borde** (datos vacíos, valores fuera de rango, sin conexión, permisos).
- [ ] Incluye **datos concretos** (valores, formatos, unidades, límites).
- [ ] Incluye **requisitos no funcionales** cuando importan: tiempo de respuesta, accesibilidad, idioma, dispositivos.
- [ ] Hay criterios sobre **trazabilidad** si aplica (quién, cuándo, qué cambió).
- [ ] Hay un criterio de **medición** si la historia depende de una métrica (por ejemplo, "se registra el evento X para medir uso").
- [ ] Están redactados en lenguaje que entiende negocio, planta y desarrollo.
- [ ] Nadie ve la solución técnica obligada dentro del criterio.
- [ ] Hay entre 3 y 8 criterios por historia (si hay más, probablemente la historia es grande).

## Definition of Ready vs. Definition of Done

| | Definition of Ready | Definition of Done |
|---|---|---|
| Pregunta | ¿Podemos empezar? | ¿Terminamos? |
| Incluye | Historia clara, criterios, diseño, dependencias resueltas | Criterios cumplidos, probado, documentado, aprobado por quien valida |

## Ejemplo de mala vs. buena redacción

| Mala | Buena |
|---|---|
| La pantalla carga rápido. | La pantalla muestra los datos en menos de 3 segundos con 200 registros. |
| El operario puede cargar descartes fácilmente. | Un operario que nunca usó la tablet registra un descarte en menos de 1 minuto siguiendo solo la pantalla. |
| El reporte es correcto. | El total del reporte coincide con la suma de los registros del turno (diferencia 0). |
