# ADR 001 — Adopción del enfoque Docs as Code

## Estado

Aprobado

## Fecha

Mayo 2026

## Contexto

El equipo de desarrollo de Andes SCD identificó que los proyectos de software carecen
de documentación técnica estructurada, actualizada y accesible. Los documentos
existentes superan en ocasiones las 60 páginas, residen en formatos estáticos (Word,
PDF) y se desvinculan rápidamente del estado real del código. Esto genera dependencia
de personas específicas, onboarding lento y pérdida de conocimiento ante la rotación
del personal (24,8% promedio en el sector TI colombiano según Fedesoft, 2023).

## Decisión

Se adopta el enfoque **Docs as Code** como base de la metodología de documentación
técnica, integrando la producción y mantenimiento de documentación al flujo de
desarrollo existente (Scrumban) mediante las siguientes herramientas:

- **Git / GitHub** — Control de versiones de la documentación junto con el código
- **Markdown** — Formato de escritura ligero, legible y versionable
- **MkDocs con tema Material** — Generador del sitio web de documentación
- **GitHub Actions** — Pipeline CI/CD para publicación automática

## Alternativas consideradas

### Documentación tradicional (Word / PDF)
Descartada porque genera documentación monolítica desvinculada del código,
difícil de mantener actualizada y prácticamente inutilizable para consulta rápida.

### Wiki centralizada (Confluence / Notion)
Descartada porque mantiene la documentación en un silo separado del código,
requiere inversión adicional en licencias y depende de que el desarrollador
cambie de herramienta para documentar, lo que reduce la adopción sostenida.

## Consecuencias

**Positivas:**
- La documentación queda versionada junto con el código en el mismo repositorio
- Los cambios documentales pasan por el mismo proceso de revisión que el código
- El sitio se actualiza automáticamente con cada push sin intervención manual
- Costo de infraestructura cero (herramientas open source y gratuitas)
- Curva de aprendizaje mínima (el equipo ya usa Git)

**A gestionar:**
- Requiere que el equipo adopte Markdown como formato de escritura
- La documentación como parte del Definition of Done debe reforzarse culturalmente
- La configuración inicial del pipeline CI/CD requiere tiempo de setup (único)

## Referencias

- Gentle, A. (2017). Docs like code. Lulu Press.
- DORA State of DevOps Report (2023). https://dora.dev/research/2023/dora-report/
- Dingsøyr et al. (2012). A decade of agile methodologies.