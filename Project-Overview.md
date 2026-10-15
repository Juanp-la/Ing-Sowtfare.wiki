# Visión general del proyecto

## Descripción
Magneto Copiloto es un asistente web para candidatos de la plataforma de empleo Magneto. El candidato carga su hoja de
vida (HV) y un grupo de agentes especializados orquestados con LangGraph la analiza: el Extractor la convierte en un
perfil estructurado, el Evaluador le asigna un puntaje con hallazgos y explicación, el Matcher ordena las vacantes por
ajuste y muestra qué requisitos se cumplen, y el Coach propone preguntas de entrevista y un plan de mejora. Un
Supervisor decide qué agente actúa según la acción pedida. Responde a la Idea 2 (arquitectura agéntica con LangGraph)
del reto Profile Manager de Magneto.

## Alcance del MVP (Sprint 2)
102 de 167 story points (61 %): HU01, HU02, HU03, HU05, HU06, HU07, HU08, HU09, HU10, HU16, HU17 y NF01 a NF06,
agrupados en las Features 1, 2, 3, 4 y 7. Fuera de alcance (Sprint 3): Features 5, 6 y 8 (HU04, HU11 a HU15, HU18 a
HU20). Magneto se simula con un adaptador (mock) y el LLM es falso y determinista por defecto.

## Estructura del repositorio
Modelo de ramas: `main` ← `Sprint-N` ← `feature-<n>-<descripcion>`. Cada Feature entra a su sprint por Pull Request y el
sprint entra a `main` al cerrarse. Las 5 ramas de feature del Sprint 2 ya están en `Sprint-2` (PR #42 a #46); el ajuste
de interfaz va en la rama `ajuste-ui-ux-sprint2`.

```
backend/   config/ (settings y urls), core/ (núcleo compartido), apps/<feature>/ (una carpeta por Feature)
frontend/  templates/ (base.html, partials/, una carpeta por Feature), static/ (css, js, logos, Bootstrap)
docs/      guías y criterios de aceptación por Feature
```

## Stack
Python 3.12 (pruebas con 3.12.4), Django 5.1, LangGraph 1.2 (langchain-core), Pydantic 2, PyMuPDF, python-docx,
cryptography (Fernet), Bootstrap 5.3.3, pytest con pytest-django y pytest-cov, SQLite en desarrollo y PostgreSQL 16
con Docker Compose y Gunicorn.

## Enlaces
- Repositorio: https://github.com/Juanp-la/Ing-Sowtfare
- GitHub Project: https://github.com/users/Juanp-la/projects/3
- [Entrega 2](Entrega-2)
