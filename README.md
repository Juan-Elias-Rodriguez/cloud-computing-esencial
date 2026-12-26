# Cloud computing esencial: despega en la nube

Curso de Coderhouse completado en **2026**. Este repositorio reúne el certificado y los trabajos del curso, todos sobre un mismo caso **ficticio**: PizzaYa Litoral, una pizzería de Entre Ríos que quiere dejar su servidor propio y pasar a AWS.

## Ejercicios

| # | Trabajo | Nota | Carpeta |
|---|---|---|---|
| 01 | Comparativa IaaS, PaaS y SaaS (Excel) y recomendación para el caso | 80 % la primera entrega (borrador sin el análisis del caso); acá está la versión mejorada | [`01-comparativa-iaas-paas-saas/`](01-comparativa-iaas-paas-saas/) |
| 02 | Checkpoint 1 | 95 % | [`02-checkpoint-1/`](02-checkpoint-1/) |
| 03 | Clasificación de gastos CapEx y OpEx | 98 % | [`03-capex-opex/`](03-capex-opex/) |
| 04 | Qué compone una factura cloud | 99 % | [`04-factura-cloud/`](04-factura-cloud/) |
| 05 | Estimación de costos con AWS Pricing Calculator | 94 % | [`05-estimacion-aws/`](05-estimacion-aws/) |
| 06 | Análisis de cuándo usar serverless (AWS Lambda) | 97 % | [`06-analisis-serverless/`](06-analisis-serverless/) |
| 07 | Checkpoint 3: hoja de ruta de migración (6 Rs) y propuesta serverless | 93 % | [`07-checkpoint-3-migracion/`](07-checkpoint-3-migracion/) |
| 08 | Entrega final: informe ejecutivo de adopción cloud (4 páginas) | 95 % | [`08-informe-ejecutivo-final/`](08-informe-ejecutivo-final/) |

Las observaciones del Ticher eran opcionales. Las que apliqué después de la devolución están anotadas en [`NOTAS.md`](NOTAS.md).

## El caso en una mirada

- **Problema:** caídas los viernes y sábados, costos fijos y mantenimiento del servidor, y falta de respaldo.
- **Modelo elegido:** PaaS, y SaaS para correo y documentos.
- **Estimación en AWS (región São Paulo):** EC2 t3.small + S3 + soporte Business Support+ = **61,99 USD por mes** (743,88 USD al año), sin inversión inicial. No incluye impuestos, el disco del servidor ni una base de datos administrada.
- **Migración (6 Rs):** Rehost del sitio y la base de datos, Replatform de las fotos a S3, Repurchase de correo y documentos, Refactor de tareas automáticas a Lambda, Retire del servidor físico y Retain de la caja.
- **Oleadas:** Ola 1 con lo simple (fotos y correo), Ola 2 con el sitio crítico, y la modernización con Lambda como hito posterior.

## Qué es real y qué no

- **Real:** la estimación se armó en la AWS Pricing Calculator y la captura es de esa pantalla. No se creó ningún recurso en AWS ni se pagó nada.
- **Ficticio:** PizzaYa Litoral y sus datos. Los volúmenes (horas, GB, solicitudes) son supuestos que están indicados en cada documento.
- **No estimado:** el costo de Lambda y de monitoreo. Quedó pendiente para validar con tráfico real.

## Uso de IA

Estos trabajos se hicieron con ayuda de Claude (IA), que redactó los documentos y armó los archivos, y yo los revisé y entregué en la plataforma. La estimación se cargó en la calculadora de AWS y la captura es real.
