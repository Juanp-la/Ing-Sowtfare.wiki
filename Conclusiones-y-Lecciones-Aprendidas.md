# Conclusiones y lecciones aprendidas

Parte de [Entrega 2](Entrega-2).

- Separar el sistema en agentes especializados dentro de un grafo de LangGraph permite desarrollar y probar por
  separado cada responsabilidad: extraer, evaluar, emparejar, preparar y validar.
- El cono de la incertidumbre mostró que el riesgo de negocio está en lo que depende de Magneto; aislarlo detrás de un
  adaptador con mock permitió avanzar sin bloqueos.
- Los requisitos no funcionales (veracidad, tiempo de respuesta, costo y trazabilidad) cambiaron la arquitectura: se
  volvieron nodos, tablas y servicios concretos (validador, `EjecucionAgente`, control de cuota).
- Escribir criterios de aceptación y estimar con planning poker antes de empezar hizo más realista el compromiso que en
  el Sprint 1. Queda pendiente validar con el PO los criterios redactados por el equipo.
- Medir con datos es mejor que suponer: la latencia del LLM real debe medirse para confirmar NF01; en esta entrega solo
  se midió con el LLM falso.
- Un núcleo compartido y Features como carpetas independientes permitieron integrar 5 ramas a `Sprint-2` sin conflictos.
