# Plataforma de Banca Digital (Banco Ecuador)

Índice de entrega con los enlaces a cada entregable solicitado. Las rutas son relativas a la raíz del repositorio.

---

## 1. Modelo C4 hasta nivel de componentes

Herramientas de modelado: **draw.io**. Todos los diagramas en draw.io: (archivo combinado: [`00-Banca-Digital-Completo.drawio`](./drawio/00-Banca-Digital-Completo.drawio))

### Diagrama de Contexto (actores y sistemas externos)
- [01-Contexto.png](./diagrams/01-Contexto.png)

### Diagrama de Contenedores (aplicaciones, bases de datos, servicios)
- [02-Contenedores.png](./diagrams/02-Contenedores.png)

### Diagramas de Componentes (detalle interno de los contenedores principales)
| Contenedor | PNG |
|---|---|
| BFF Móvil (orquestación de la capa de integración) | [03a](./diagrams/03a-Componentes-BFF-Movil.png) |
| Servicio de Clientes + caché de clientes frecuentes | [03b](./diagrams/03b-Componentes-Clientes-Cache.png) |
| Servicio de Transferencias | [03c](./diagrams/03c-Componentes-Transferencias.png) |
| Servicio de Onboarding & KYC | [03d](./diagrams/03d-Componentes-Onboarding-KYC.png) |
| Servicio de Notificaciones | [03e](./diagrams/03e-Componentes-Notificaciones.png) |
| Servicio de Auditoría | [03f](./diagrams/03f-Componentes-Auditoria.png) |

### Complementos (diagramas de secuencia)
- [S1 · Login OAuth 2.0 (Auth Code + PKCE + PAR + DPoP) y biometría](./diagrams/S1-login-oauth-pkce-biometria.png)
- [S2 · Onboarding con reconocimiento facial](./diagrams/S2-onboarding-reconocimiento-facial.png)
- [S3 · Transferencia interbancaria + notificación](./diagrams/S3-transferencia-interbancaria-notificacion.png)

---

## 2. Infraestructura cloud (AWS)

Herramienta: **draw.io**.
- [infraestructura-aws.png](./diagrams/infraestructura-aws.png)
---

## 3. Justificaciones

- [Documento de justificaciones de diseño](./docs/01-justificaciones.md):
  - [Frameworks frontend](./docs/01-justificaciones.md#4-frontend-dos-opciones-de-stack)
  - [Flujo OAuth 2.0](./docs/01-justificaciones.md#2-autenticación-y-autorización-flujo-oauth-20-recomendado)
  - [Herramientas de KYC / biometría](./docs/01-justificaciones.md#3-onboarding-digital-kyc-y-biometría)
  - [Patrones de diseño aplicados](./docs/01-justificaciones.md#5-patrones-de-diseño-aplicados)
  - [Canales de notificación](./docs/01-justificaciones.md#7-notificaciones)
- [Consideraciones técnicas](./docs/02-consideraciones-tecnicas.md): normativa, alta disponibilidad, DR, seguridad y monitoreo, escalabilidad, infraestructura cloud.

---
