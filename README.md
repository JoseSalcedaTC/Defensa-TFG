# Diseño e implementación de una arquitectura middleware para la gestión eficiente y optimización de costes en entornos corporativos

## Misión FinOps para un CAIO Virtual

# 1. Contexto

**¿Dónde encaja?** El TFG no construye toda la plataforma; se centra en una misión FinOps dentro de un producto empresarial de gobierno de IA.

![Encaje empresarial del TFG](diagramas/svg/00-encaje-tfg.svg)

[PUML](diagramas/puml/00-encaje-tfg.puml)

> Nota: diagrama específico para la defensa.

**Dominio:** organizaciones, usuarios, agentes, costes, uso LLM, auditoría y credenciales.

![Modelo de dominio](diagramas/svg/02-modelo-dominio.svg)

[PUML](diagramas/puml/02-modelo-dominio.puml)

# 2. Requisitos y alcance

**¿Qué se acota?** Primero se identifican actores, después alcance funcional, y al final se muestra cómo encajan en el recorrido del sistema.

![Actores del sistema](diagramas/svg/actores-sistema.svg)

[PUML](diagramas/puml/actores-sistema.puml)

> Nota: diagrama específico para la defensa.

![Casos de uso y alcance](diagramas/svg/casos-uso-alcance.svg)

[PUML](diagramas/puml/casos-uso-alcance.puml)

> Nota: diagrama específico para la defensa.

![Contexto de las misiones FinOps](diagramas/svg/03-contexto-misiones.svg)

[PUML](diagramas/puml/03-contexto-misiones.puml)

# 3. Caso representativo A - CU-09

**Pregunta:** ¿hay una desviación relevante de gasto?

![CU-09 especificación](diagramas/svg/10-cu09-especificacion.svg)

[PUML](diagramas/puml/10-cu09-especificacion.puml)

![CU-09 análisis MVC](diagramas/svg/11-cu09-analisis-mvc.svg)

[PUML](diagramas/puml/11-cu09-analisis-mvc.puml)

![CU-09 flujo de demo](diagramas/svg/13-cu09-flujo-demo.svg)

[PUML](diagramas/puml/13-cu09-flujo-demo.puml)

**Claves:** línea base de 14 días, día observado, umbral local, severidad y auditoría.

# 4. Caso representativo B - CU-12

**Pregunta:** ¿se puede aplicar prompt caching sin prometer ahorro automático ni mutar AWS sin control?

![CU-12 especificación](diagramas/svg/14-cu12-especificacion.svg)

[PUML](diagramas/puml/14-cu12-especificacion.puml)

![CU-12 análisis MVC](diagramas/svg/15-cu12-analisis-mvc.svg)

[PUML](diagramas/puml/15-cu12-analisis-mvc.puml)

![CU-12 flujo de demo](diagramas/svg/17-cu12-flujo-demo.svg)

[PUML](diagramas/puml/17-cu12-flujo-demo.puml)

**Claves:** elegibilidad, dry-run, administrador, confirmación, compatibilidad real y auditoría.

# 5. Diseño técnico

**¿Cómo se materializa?** Puente entre requisitos y código: qué datos son factura AWS, qué datos son estimación interna y qué acciones pueden modificar agentes.

![Fuentes de datos FinOps](diagramas/svg/01-fuentes-datos-finops.svg)

[PUML](diagramas/puml/01-fuentes-datos-finops.puml)

> Nota: diagrama específico para la defensa.

![Despliegue del módulo FinOps](diagramas/svg/07-despliegue.svg)

[PUML](diagramas/puml/07-despliegue.puml)
