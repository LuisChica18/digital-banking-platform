# Consideraciones técnicas

**Plataforma de Banca Digital - Banco Ecuador** · Versión 1.0 · Diciembre 2026

---

## 1. Normativa

> Referencias a validar con las áreas de Cumplimiento y Legal (verificar versiones vigentes y codificaciones actualizadas).

| Marco | Implicación en el diseño |
|---|---|
| **Ley Orgánica de Protección de Datos Personales (LOPDP, 2021)** y su **Reglamento General (2023)** | Base legal y consentimiento; los **datos biométricos son datos sensibles** → consentimiento explícito, **evaluación de impacto (EIPD)**, Delegado de Protección de Datos, minimización (solo se guarda la plantilla/evidencia necesaria), derechos de acceso, rectificación, eliminación y portabilidad (Audit Query API + procesos), notificación de vulneraciones. |
| **Norma de la Superintendencia de Protección de Datos Personales sobre transferencias nacionales e internacionales (2026)** | Al alojar datos en una región de AWS fuera de Ecuador, se requiere un mecanismo válido de transferencia internacional (nivel adecuado, cláusulas contractuales modelo u otra garantía). Se incluye en el contrato con AWS y proveedores KYC. |
| **Código Orgánico Monetario y Financiero** y **Codificación de Normas de la Superintendencia de Bancos** (gestión de riesgo operativo, continuidad del negocio, seguridad de la información y **marco de ciberseguridad**, servicios provistos por terceros) | Gobierno de seguridad, análisis de riesgo de proveedores cloud, plan de continuidad y DR probado, gestión de incidentes, reportes al supervisor, auditorías. |
| **Banco Central del Ecuador - Sistema Central de Pagos / Norma Técnica del SPI** | Formato de órdenes interbancarias (incluidos los datos del ordenante exigidos en la versión 2 de la norma técnica), cortes de liquidación y la evolución hacia transferencias inmediatas. Encapsulado en la estrategia SPI y el Hub de Pagos. |
| **Prevención de lavado de activos (UAFE)** | Debida diligencia en onboarding (KYC + PEP/listas), monitoreo transaccional, reportes; conservación de evidencias. |
| **PCI DSS v4.0.1** | Si la plataforma muestra o gestiona tarjetas: **no almacenar PAN** (tokenización en el procesador), enmascarado, segmentación del CDE fuera de la plataforma, MFA, registros de auditoría. El diseño reduce el alcance PCI al mínimo. |
| Estándares de referencia | ISO/IEC 27001/27017/27018, NIST CSF 2.0, OWASP ASVS/MASVS, **OpenID FAPI 2.0**, ISO/IEC 30107-3 (liveness), NIST SP 800-63B (autenticación). |

---

## 2. Alta disponibilidad y tolerancia a fallos

**Objetivo de disponibilidad:** 99,95 % para login, consulta y transferencias.

- **Multi-AZ en todo**: EKS con nodos en 3 zonas de disponibilidad (Karpenter, `topologySpreadConstraints`, `PodDisruptionBudgets`); Aurora Multi-AZ con failover automático; ElastiCache en cluster mode con réplicas en otras AZ; MSK con 3 brokers (uno por AZ, `replication.factor=3`, `min.insync.replicas=2`); NAT Gateway por AZ.
- **Sin estado en los servicios**: sesiones en Redis, escalado horizontal automático (HPA por CPU y latencia).
- **Aislamiento de fallos**: circuit breaker, timeouts y bulkheads por dependencia (Core, Hub de Pagos, KYC). La caída del proveedor KYC detiene el onboarding pero no afecta consultas ni transferencias.
- **Degradación elegante**: dashboard con respuestas parciales; saldos en caché marcados como *stale* si el Core no responde; transferencias interbancarias aceptadas por el Hub se procesan aunque la plataforma se reinicie (estado persistido + outbox).
- **Mensajería confiable**: entrega *at-least-once* con consumidores idempotentes; DLQ y reprocesamiento.
- **Conectividad híbrida redundante**: 2 Direct Connect en ubicaciones distintas + VPN IPsec de respaldo.
- **Despliegues sin downtime**: blue/green o canary (Argo Rollouts) con rollback automático por SLO.
- **Pruebas de resiliencia**: chaos engineering con AWS Fault Injection Service (caída de AZ, latencia del Core).

---

## 3. Recuperación ante desastres

**Estrategia:** **warm standby multi-región** (us-east-1 primaria → us-east-2 DR), gobernada con **Route 53 Application Recovery Controller**.

| Componente | Mecanismo de replicación / respaldo |
|---|---|
| Aurora (operacional y auditoría) | **Aurora Global Database** (replicación asíncrona, típicamente < 1 s) + backups automáticos con PITR (35 días) |
| ElastiCache | Global Datastore (la caché se puede reconstruir; no es fuente de verdad) |
| MSK | MSK Replicator hacia el clúster DR |
| S3 (auditoría, evidencias) | Cross-Region Replication; Object Lock también en destino |
| EKS / aplicaciones | Clúster DR siempre activo con capacidad mínima; GitOps (Argo CD) despliega las mismas versiones en ambas regiones; ECR con replicación |
| Keycloak | Base de datos sobre Aurora Global; llaves de firma en KMS multi-región |
| Respaldos | **AWS Backup** con *vault lock* en **cuenta aislada** (protección contra ransomware y borrado malicioso) |

| Nivel | Servicios | RTO | RPO |
|---|---|---|---|
| Tier 1 | Login, consulta de saldos/movimientos, transferencias, notificaciones | **≤ 30 min** | **≤ 1 min** |
| Tier 2 | Onboarding, auditoría de consulta | ≤ 2 h | ≤ 5 min (eventos retenidos en Kafka y reprocesables) |
| Tier 3 | Reportes, analítica | ≤ 24 h | ≤ 24 h |

- **Failover**: el runbook (automatizado) promueve la Aurora secundaria, escala EKS en DR, cambia el control de enrutamiento en Route 53 ARC. Al ser el Core on-premise, **el DR de la plataforma se coordina con el DC alterno del banco** (Direct Connect desde ambas regiones a ambos centros de datos).
- **Consistencia tras failover**: la saga reconcilia transferencias en estado intermedio consultando al Core y al Hub de Pagos (idempotencia por id de transferencia).
- **Pruebas**: simulacro completo de DR al menos **semestral** y pruebas de restauración de backups mensuales, con evidencias para el supervisor.

---

## 4. Seguridad y monitoreo

**Datos en tránsito**
- TLS 1.3 en el borde (CloudFront, ACM); TLS 1.2+ mínimo en integraciones.
- **mTLS entre servicios** con service mesh (Istio) e identidades SPIFFE; políticas de autorización por servicio.
- mTLS con proveedores externos (KYC, Registro Civil); **certificate pinning** en la app.
- Tráfico al Core solo por Direct Connect (con MACsec o IPsec sobre DX).

**Datos en reposo**
- Cifrado con **KMS (llaves administradas por el cliente)** por dominio de datos (auditoría, KYC, operacional) y rotación anual; **CloudHSM** para llaves de firma críticas.
- Cifrado a nivel de campo para datos sensibles (cédula, celular) y **tokenización**; enmascarado en logs.
- Evidencias biométricas en bucket dedicado, acceso solo del Servicio de Onboarding, retención definida y borrado seguro.
- Secretos en **Secrets Manager** con rotación automática; nada de secretos en imágenes ni repositorios.

**Protección perimetral y de aplicación**
- AWS WAF (reglas OWASP, *rate-based*, Bot Control, ATP para *credential stuffing*), Shield Advanced (DDoS).
- Network Firewall con *allowlist* de dominios para todo el tráfico saliente.
- Aplicación móvil: RASP, App Attest / Play Integrity, detección de root/jailbreak, ofuscación.
- **DevSecOps**: SAST, SCA, DAST, escaneo de contenedores (Inspector), firma de imágenes (cosign) y políticas de admisión (Kyverno), IaC con Terraform y revisión de políticas (Checkov); pentest anual y ante cambios mayores.
- Modelo de cuentas con **AWS Organizations + Control Tower** y SCPs (producción, DR, seguridad, log archive, backups aislados); acceso humano con SSO + MFA y *just-in-time*.

**Monitoreo continuo**
- **Observabilidad**: OpenTelemetry en todos los servicios (trazas con `traceId` propagado desde el BFF hasta el Core), métricas en Amazon Managed Prometheus, tableros en Managed Grafana, logs en CloudWatch. **SLOs** por journey (p. ej., p95 del dashboard < 800 ms, éxito de transferencias > 99,9 %) con alertas por consumo del *error budget*.
- **Seguridad**: CloudTrail organizacional, GuardDuty (incluido EKS Runtime Monitoring), Security Hub, Config, Macie (descubrimiento de datos personales en S3), Security Lake → **SIEM / SOC 24x7** del banco.
- **Negocio y fraude**: monitoreo en tiempo real de tasas de rechazo, intentos de login fallidos, onboarding rechazados por liveness y entregas de notificación por canal.

---

## 5. Escalabilidad y desacoplamiento

- **Microservicios por dominio** con contratos **OpenAPI** (sincrónicos) y **AsyncAPI + Schema Registry** (eventos, compatibilidad *backward*). Un nuevo servicio se suscribe a eventos existentes **sin modificar a los productores**.
- **Extensión sin modificación (Open/Closed)**: un nuevo tipo de transferencia = nueva `Strategy`; un nuevo canal de notificación = nuevo `Sender`; un nuevo proveedor KYC = nuevo `Adapter`.
- **Versionado de APIs** en el gateway (`/v1`, `/v2`) y *feature flags* (AppConfig) para liberar funcionalidades por segmento.
- **Escalado independiente**: cada servicio escala por su propia métrica (las consultas escalan distinto que el onboarding); Kafka absorbe picos (fin de mes, pago de sueldos) y protege al Core.
- **Protección del Core**: caché + *rate limiting* en el Adaptador Core para no exceder su capacidad; las lecturas pesadas pueden moverse a réplicas de lectura o a un *read model* alimentado por CDC (CQRS) sin cambiar los consumidores.
- **Plataforma interna**: plantillas de servicio (golden path) con observabilidad, seguridad y CI/CD incluidos para que agregar un componente sea repetible.

---

## 6. Infraestructura cloud y latencia

**Proveedor:** AWS (ver `diagramas/infraestructura-aws.png`).

| Decisión | Justificación |
|---|---|
| **Región primaria us-east-1 (N. Virginia)** | Ecuador no tiene región de AWS. Desde Ecuador, la ruta de red habitual hacia Estados Unidos pasa por los cables submarinos que llegan a Miami, lo que normalmente ofrece menor latencia que São Paulo; además us-east-1 tiene el catálogo de servicios más completo. **Validar con mediciones reales** desde las redes de las operadoras ecuatorianas antes de decidir. |
| **Región DR us-east-2 (Ohio)** | Misma jurisdicción y latencia similar; aislamiento geográfico. |
| **CloudFront** | La SPA y los recursos estáticos se sirven desde ubicaciones de borde, y las conexiones TLS se terminan cerca del usuario. |
| **Direct Connect** redundante al DC del banco | Latencia estable y privada hacia el Core (el componente más sensible a latencia). |
| **Caché de clientes frecuentes** | Elimina la mayoría de los viajes al Core en las pantallas más usadas. |
| Alternativa a evaluar | **Región AWS de Chile** (abierta a clientes seleccionados, con disponibilidad general prevista para fines de 2026) para una opción de residencia de datos en Sudamérica, y **Local Zones** (Lima, Bogotá) para cargas sensibles a latencia. |
| Equivalente en Azure | Front Door + WAF, API Management, AKS, Azure Database for PostgreSQL, Azure Cache for Redis, Event Hubs (Kafka), Entra / Keycloak, Blob immutable storage; regiones de EE. UU. + región pareada para DR. |

**Presupuesto:** al haberlo, se priorizan servicios administrados (menos operación), **Shield Advanced**, **Direct Connect dedicado** y warm standby (en lugar de *pilot light*) para cumplir el RTO de 30 minutos.
