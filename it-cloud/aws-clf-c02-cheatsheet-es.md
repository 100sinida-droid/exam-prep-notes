# AWS Certified Cloud Practitioner (CLF-C02) — Chuleta para el examen (Edición 2027)

> Guía de estudio independiente. Sin afiliación con AWS ni con Amazon. Todas las preguntas son ejercicios originales.

## 1 · Datos del examen

| Punto | Detalle |
| --- | --- |
| Preguntas | 65 en total — 50 puntúan + 15 no puntúan (no se identifican) |
| Tiempo | 90 minutos |
| Nota de aprobado | 700 / 1000 (escala 100–1000) |
| Tipos | Opción múltiple (1 respuesta) y respuesta múltiple (2+ respuestas) |
| Adivinar | Sin penalización — nunca dejes una en blanco |
| Nota | Compensatoria — solo cuenta el 700 global |

## 2 · Dominios y peso

| Dominio | Peso | Temas clave |
| --- | --- | --- |
| 1. Cloud Concepts | **24 %** | Valor de la nube, Well-Architected, migración |
| 2. Security and Compliance | **30 %** | Responsabilidad compartida, IAM, cifrado, cumplimiento |
| 3. Cloud Technology and Services | **34 %** | Cómputo, almacenamiento, bases de datos, red, IA/ML |
| 4. Billing, Pricing, and Support | **12 %** | Modelos de precio, herramientas de coste, soporte |

Seguridad + Tecnología = **64 %** de la nota.

## 3 · Modelo de responsabilidad compartida

| Capa | AWS | Cliente |
| --- | --- | --- |
| Instalaciones físicas, hardware, red | ✔ | — |
| Hipervisor e infraestructura de servicios gestionados | ✔ | — |
| Datos, cuentas, permisos de acceso | — | ✔ |
| Ajustes de cifrado (S3, EBS, RDS…) | — | ✔ |
| Parches del sistema invitado en EC2 | — | ✔ |
| Parches base de RDS, Lambda, S3 | ✔ | — |
| Reglas de grupos de seguridad, NACL | — | ✔ |

Regla: **AWS protege la seguridad DE la nube; el cliente, la seguridad EN la nube.**

## 4 · Servicio → tarea

| Tarea | Servicio |
| --- | --- |
| Servidores virtuales | Amazon EC2 |
| Funciones sin servidor | AWS Lambda |
| Contenedores | Amazon ECS / EKS |
| Almacenamiento de objetos | Amazon S3 |
| Almacenamiento en bloques | Amazon EBS |
| Archivos compartidos | Amazon EFS |
| BD relacional gestionada | Amazon RDS / Aurora |
| BD NoSQL gestionada | Amazon DynamoDB |
| Data warehouse | Amazon Redshift |
| DNS | Amazon Route 53 |
| CDN | Amazon CloudFront |
| Red virtual | Amazon VPC |
| Balanceo de carga | Elastic Load Balancing (ELB) |
| Escalado automático | EC2 Auto Scaling |
| Identidad y acceso | AWS IAM |
| Gestión de claves | AWS KMS / CloudHSM |
| Métricas y registros | Amazon CloudWatch |
| Auditoría de llamadas API | AWS CloudTrail |
| Historial de configuración | AWS Config |
| Buenas prácticas | AWS Trusted Advisor |
| Multi-cuenta | AWS Organizations / Control Tower |
| Análisis de costes / presupuestos | AWS Cost Explorer / AWS Budgets |
| Calculadora de precios | AWS Pricing Calculator |
| Colas / notificaciones | Amazon SQS / Amazon SNS |
| ML / IA generativa | Amazon SageMaker / Amazon Bedrock |
| Protección DDoS | AWS Shield |
| Firewall de aplicaciones web | AWS WAF |
| VPN | AWS Site-to-Site VPN / Client VPN |

## 5 · Números que memorizar

- **Clases de S3:** Standard → Standard-IA (poco frecuente, milisegundos) → One Zone-IA (una AZ, recreables) → Glacier Instant Retrieval → Glacier Flexible Retrieval (minutos–horas) → Glacier Deep Archive (hasta 12 h). Intelligent-Tiering mueve automáticamente.
- **EBS** = bloques, ligado a una EC2 en una AZ; **EFS** = archivos compartidos entre AZ; **S3** = objetos.
- **Lambda** = sin servidor, por eventos, escala automática.
- **Precios EC2:** On-Demand, Savings Plans/Reserved (1–3 años), Spot (barato, interrumpible), Dedicated Host.
- **AZ** = uno o más centros de datos dentro de una región.
- **Well-Architected — 6 pilares:** Excelencia operativa, Seguridad, Fiabilidad, Eficiencia del rendimiento, Optimización de costes, Sostenibilidad.
- **CAF — 6 perspectivas:** Negocio, Personas, Gobernanza, Plataforma, Seguridad, Operaciones.
- **7 estrategias de migración (7 R):** Retire, Retain, Rehost, Relocate, Replatform, Refactor, Repurchase.
- **Planes de soporte:** Basic (sin soporte técnico) · Developer (email en horario laboral, sistema afectado < 12 h) · Business (24×7, caída de producción < 1 h) · Enterprise On-Ramp (crítico < 30 min) · Enterprise (< 15 min + TAM).

## 6 · Cinco preguntas de calentamiento (respuestas abajo)

1. ¿Quién activa y gestiona el cifrado de los objetos en S3? → El cliente.
2. ¿Qué clase de S3 sirve para acceso poco frecuente con recuperación inmediata? → Standard-IA.
3. ¿Qué servicio fija un presupuesto y envía alertas? → AWS Budgets.
4. ¿Qué herramienta muestra un historial cronológico de llamadas API? → CloudTrail.
5. ¿Qué opción de EC2 da gran descuento si la tarea puede interrumpirse? → Spot Instances.

## 7 · Más práctica (divulgación)

- Muestra gratuita de 8 páginas: https://shinnam.gumroad.com/l/2027-free-sample-pack
- Tests de práctica AWS CLF-C02 — 200 preguntas tipo examen con explicaciones, **3,99 $ / 3,99 €**: https://payhip.com/b/8aYwn
- The Zero-Dollar AI Playbook — 25 casos documentados con IA gratuita, **39 $**: https://payhip.com/b/hJnyf

*Divulgación: soy el autor de los libros enlazados. Las preguntas son ejercicios originales, no preguntas oficiales de AWS.*
