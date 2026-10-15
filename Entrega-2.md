# Entrega 2: Arquitectura

Proyecto **Magneto Copiloto**, arquitectura agéntica con LangGraph. Equipo 4, Los Troyanos: Miguel Angel Colorado
Castaño, David Santiago Duarte Niño y Juan Pablo Lopera Arrazola. Octubre de 2026.

La jerarquía sigue la del informe de la Entrega 2 (secciones 1 a 6, conclusiones y referencias). El formato oficial
`Entrega2_Template_Arquitectura.docx` no está en los insumos del equipo: Pendiente de contrastar contra él.

## Índice

* [Sección 1: Historias de usuario y cono de la incertidumbre](1.-Historias-de-Usuario-y-Cono-de-Incertidumbre)
  * [1.1. Resumen por fase](1.-Historias-de-Usuario-y-Cono-de-Incertidumbre#11-resumen-por-fase)
  * [1.2. Cono de la incertidumbre](1.-Historias-de-Usuario-y-Cono-de-Incertidumbre#12-cono-de-la-incertidumbre)
  * [1.3. Backlog y estado de requisitos](1.-Historias-de-Usuario-y-Cono-de-Incertidumbre#13-backlog-y-estado-de-requisitos)
  * [1.4. Criterios de aceptación](1.-Historias-de-Usuario-y-Cono-de-Incertidumbre#14-criterios-de-aceptación)
* [Sección 2: Aspectos generales de la entrega](2.-Aspectos-Generales-de-la-Entrega)
* [Sección 3: Evaluación del sprint anterior](3.-Evaluacion-Sprint-Anterior)
  * [3.1. Técnica usada](3.-Evaluacion-Sprint-Anterior#31-técnica-usada)
  * [3.2. Acciones de mejora para el Sprint 2](3.-Evaluacion-Sprint-Anterior#32-acciones-de-mejora-para-el-sprint-2)
* [Sección 4: Planificación del sprint actual](4.-Planificacion-Sprint-Actual)
  * [4.1. Objetivo y duración](4.-Planificacion-Sprint-Actual#41-objetivo-y-duración)
  * [4.2. Sprint backlog](4.-Planificacion-Sprint-Actual#42-sprint-backlog)
  * [4.3. Planning poker](4.-Planificacion-Sprint-Actual#43-planning-poker)
  * [4.4. Seguimiento: daily, weekly y reuniones](4.-Planificacion-Sprint-Actual#44-seguimiento-daily-weekly-y-reuniones)
  * [4.5. Backlog actualizado](4.-Planificacion-Sprint-Actual#45-backlog-actualizado)
* [Sección 5: Aspectos estructurales y arquitectónicos](5.-Aspectos-Estructurales-y-Arquitectonicos)
  * [5.1. Estilos arquitectónicos usados](5.-Aspectos-Estructurales-y-Arquitectonicos#51-estilos-arquitectónicos-usados)
  * [5.2. Vista lógica: diagrama de clases de diseño](5.-Aspectos-Estructurales-y-Arquitectonicos#52-vista-lógica-diagrama-de-clases-de-diseño)
  * [5.3. Vista lógica: diagrama entidad-relación](5.-Aspectos-Estructurales-y-Arquitectonicos#53-vista-lógica-diagrama-entidad-relación)
  * [5.4. Vista física: diagrama de componentes](5.-Aspectos-Estructurales-y-Arquitectonicos#54-vista-física-diagrama-de-componentes)
  * [5.5. Vista física: diagrama de despliegue](5.-Aspectos-Estructurales-y-Arquitectonicos#55-vista-física-diagrama-de-despliegue)
  * [5.6. Árbol de directorios](5.-Aspectos-Estructurales-y-Arquitectonicos#56-árbol-de-directorios)
  * [5.7. Qué cambió respecto a la Entrega 1](5.-Aspectos-Estructurales-y-Arquitectonicos#57-qué-cambió-respecto-a-la-entrega-1)
  * [5.8. Diferencias entre diagramas y código](5.-Aspectos-Estructurales-y-Arquitectonicos#58-diferencias-entre-diagramas-y-código)
* [Sección 6: Avances en funcionalidad y demostración](6.-Avances-Funcionalidad-y-Demostracion)
  * [6.1. Porcentaje desarrollado](6.-Avances-Funcionalidad-y-Demostracion#61-porcentaje-desarrollado)
  * [6.2. Cómo se implementó la arquitectura](6.-Avances-Funcionalidad-y-Demostracion#62-cómo-se-implementó-la-arquitectura)
  * [6.3. Demostración con el PO](6.-Avances-Funcionalidad-y-Demostracion#63-demostración-con-el-po)
  * [6.4. Pruebas](6.-Avances-Funcionalidad-y-Demostracion#64-pruebas)
  * [6.5. Video](Video)
* [Conclusiones y lecciones aprendidas](Conclusiones-y-Lecciones-Aprendidas)
* [Referencias](Referencias)

## Gestión del proyecto
* [Reuniones semanales](Reuniones-Semanales)
* Retrospectiva: No aplica: no hay formulario de retrospectiva. La evaluación del Sprint 1 está en la [Sección 3](3.-Evaluacion-Sprint-Anterior).
