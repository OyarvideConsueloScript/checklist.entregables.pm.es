# Checklist: ¿mi PRD está completo?

Usala antes de compartir un PRD con ingeniería, planta o dirección. Si no podés tildar un punto, anotá por qué (a veces la respuesta correcta es "todavía no se sabe").

## 1. Problema
- [ ] El problema está escrito **sin mencionar la solución**.
- [ ] Dice a quién le pasa (usuario o rol concreto) y en qué situación.
- [ ] Tiene evidencia: datos, entrevistas, observación en planta, reclamos, tickets.
- [ ] Dice cuánto cuesta no resolverlo (tiempo, dinero, scrap, riesgo, reclamos).

## 2. Objetivo y métricas
- [ ] Hay 1 objetivo principal, no 5.
- [ ] Cada métrica tiene **línea de base**, **meta** y **fecha**.
- [ ] Está definido cómo y quién mide cada métrica, y con qué frecuencia.
- [ ] Hay al menos una métrica de control (para detectar que mejorar una cosa no empeora otra).

## 3. Usuarios y contexto
- [ ] Están nombrados los roles afectados (quién usa, quién decide, quién se ve impactado).
- [ ] Se describe el proceso o la planta donde ocurre (turnos, máquinas, línea).
- [ ] Se aclaran restricciones del entorno: ruido, guantes, conectividad, turnos, idioma, nivel de capacitación.

## 4. Alcance
- [ ] Hay una lista de lo que **entra**.
- [ ] Hay una lista de lo que **no entra** (fuera de alcance) y por qué.
- [ ] Hay una primera versión mínima (MVP / piloto) distinguida de las versiones siguientes.

## 5. Solución propuesta
- [ ] Describe qué hace la solución, no cómo se programa.
- [ ] Las historias de usuario o requisitos están priorizados.
- [ ] Cada requisito importante tiene criterios de aceptación.
- [ ] Se incluyen flujos, pantallas o diagramas cuando ayudan.

## 6. Riesgos, supuestos y dependencias
- [ ] Hay una lista de supuestos que, si fallan, cambian el plan.
- [ ] Cada riesgo tiene probabilidad, impacto y mitigación.
- [ ] Se nombran dependencias (áreas, proveedores, sistemas, datos, permisos).
- [ ] Se consideran seguridad industrial, calidad y normativa aplicables.

## 7. Plan y lanzamiento
- [ ] Hay hitos con fechas tentativas y responsables.
- [ ] Hay plan de piloto, capacitación y comunicación al personal afectado.
- [ ] Hay plan de vuelta atrás si el piloto sale mal.

## 8. Gobierno del documento
- [ ] Tiene dueño, fecha, versión y estado (borrador, en revisión, aprobado).
- [ ] Hay una lista de quién revisa y quién aprueba.
- [ ] Hay una sección de preguntas abiertas con responsable y fecha.

## Señales de alerta
- El problema es en realidad una solución disfrazada ("necesitamos un dashboard").
- Métricas sin línea de base.
- Nadie de planta leyó el documento antes de que se escribiera el alcance.
- La sección "fuera de alcance" está vacía.
