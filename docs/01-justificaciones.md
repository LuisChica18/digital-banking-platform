# Documento de justificaciones de diseño

**Plataforma de Banca Digital - Banco Ecuador**
Rol: Arquitecto de Soluciones · Versión 1.0 · Diciembre 2026

---

## 0. Resumen de la arquitectura

La plataforma sigue un estilo de **microservicios orientados a dominio con integración híbrida**:

- **Canales**: SPA web (React) y app móvil (React Native), servidos detrás de **CloudFront + WAF + Shield Advanced**.
- **Capa de integración**: **Amazon API Gateway** (seguridad perimetral, cuotas, versionado) + **dos BFF** (Web y Móvil) que *orquestan y componen* los servicios de negocio. El gateway no contiene lógica de negocio; la orquestación vive en los BFF y en las sagas de cada servicio.
- **Servicios de negocio** (EKS, Java 21 / Quarkus): Clientes, Cuentas y Movimientos, Transferencias, Onboarding & KYC, Riesgo/Antifraude, Notificaciones, Auditoría y un **Adaptador Core (anti-corruption layer)**.
- **Fuentes de verdad**: el Core Bancario y el Sistema de Datos Extendidos (on-premise, sobre la Base de Datos Principal) siguen siendo dueños del dato; la plataforma los consume vía **Direct Connect** y escucha sus cambios con **CDC** para notificar **todos** los movimientos (también los de cajeros, ventanilla, débitos automáticos).
- **Datos propios**: Aurora PostgreSQL (operacional y auditoría), ElastiCache (caché/idempotencia/sesiones), MSK/Kafka (eventos), S3 Object Lock (auditoría WORM) y S3 cifrado (evidencias KYC).
- **Identidad**: Auth0 o ForgeRock con perfil **FAPI 2.0** (Authorization Code + PKCE + PAR + DPoP), **passkeys/biometría** ligada al dispositivo y step-up por riesgo.

| Servicio | Por qué existe | Dueño de datos |
|---|---|---|
| Clientes (requerido) | Vista 360 que une Core + Datos Extendidos; dueño de la caché de clientes frecuentes | Caché (lectura) |
| Cuentas y Movimientos (requerido) | Consultas paginadas y filtradas; alto volumen de lectura | Caché (lectura) |
| Transferencias (requerido) | Propias, terceros, interbancarias SPI e inmediatas; saga + idempotencia | `transferencias`, `beneficiarios`, `outbox` |
| Onboarding & KYC (adicional) | Requerimiento 3: alta digital con biometría facial | `onboarding`, `consentimientos` |
| Riesgo / Antifraude (adicional) | Decide step-up o bloqueo en login, onboarding y transferencias; obligatorio en canal 100 % digital | Features en caché |
| Notificaciones (adicional) | Requerimiento 4: notificar cada movimiento, multicanal con fallback | `preferencias`, `historial` |
| Auditoría (adicional) | Requerimiento 5: registro inmutable de toda acción del cliente | BD auditoría + WORM |
| Adaptador Core / ACL (adicional) | Aísla el modelo del Core, centraliza timeouts, circuit breaker y protocolos (SOAP/REST/MQ) | — |

---

## 1. Capa de integración: API Gateway + BFF

**Decisión:** Amazon API Gateway (REST, integración privada por VPC Link) como borde de la API, y **un BFF por canal** como orquestador.

| Responsabilidad | API Gateway | BFF Web / Móvil | Microservicio |
|---|---|---|---|
| TLS, WAF, rate limiting, cuotas por cliente/app | Si | | |
| Validación de firma JWT, `aud`, `exp`, scopes | Si | Si (DPoP) | Si |
| Composición de pantallas (perfil + productos + movimientos) | | Si | |
| Step-up / firma de transacciones | | Si | |
| Reglas de negocio, transacciones, sagas | | | Si |

**Por qué:**
- Un gateway con lógica de orquestación se vuelve un monolito difícil de versionar. Con BFF, cada canal evoluciona a su ritmo (la app pide menos datos y otro formato que la web).
- El **BFF Web aplica el patrón Token Handler**: los tokens OAuth no viven en el navegador; la SPA usa una cookie `HttpOnly; Secure; SameSite=Strict` cifrada. Esto elimina el robo de tokens por XSS, una de las principales recomendaciones actuales para SPA.
- El BFF hace **fan-out paralelo** con timeout por llamada y **respuesta parcial** (si el Servicio de Movimientos falla, la pantalla muestra saldos y un aviso, no un error total).

**Orquestación de los 3 servicios requeridos:**
1. `GET /mobile/v1/dashboard` → Clientes (perfil) + Cuentas y Movimientos (productos y últimos 10 movimientos) en paralelo.
2. `GET /mobile/v1/cuentas/{id}/movimientos?desde&hasta&page` → Cuentas y Movimientos.
3. `POST /mobile/v1/transferencias` → Riesgo (score) → step-up si aplica → Transferencias, que según el tipo invoca **Core** (propias / mismo banco) o el **Hub de Pagos** (SPI del BCE o red de pagos inmediatos).

**Alternativas evaluadas:** Kong Enterprise o Apigee (más plugins, portal de desarrolladores para una futura banca abierta). Se prefirió API Gateway por ser administrado, integrarse con WAF/CloudWatch y no requerir operar el plano de datos. Si el banco decide exponer APIs a terceros (Open Finance), Kong o Apigee pueden añadirse delante sin cambiar los BFF.

---

## 2. Autenticación y autorización: flujo OAuth 2.0 recomendado

**Decisión:** **Authorization Code + PKCE (S256)**, endurecido con el **perfil de seguridad FAPI 2.0**, para web y móvil. Servidor de autorización: **Red Hat build of Keycloak** (con soporte comercial), desplegado en EKS en la región primaria y en la de DR.

| Mecanismo | Qué protege |
|---|---|
| **PKCE S256** | Interceptación del código de autorización (cliente público móvil y SPA). |
| **PAR** (Pushed Authorization Requests) | Los parámetros no viajan en la URL del navegador; no se pueden manipular. |
| **DPoP** (tokens ligados a una llave del dispositivo) | Un access token robado no sirve sin la llave privada del Secure Enclave / StrongBox. |
| Access token de **5 min**, refresh token **rotativo** con detección de reutilización | Acota la ventana de abuso. |
| **acr / step-up** | Consultas con sesión normal; transferencias a beneficiario nuevo o sobre umbral exigen firma biométrica. |
| **Dynamic linking** | La firma cubre monto + cuenta destino + nonce (no se puede reusar para otra operación). |

**Flujos descartados:**
- *Implicit* y *Resource Owner Password Credentials*: obsoletos en OAuth 2.1, exponen tokens o credenciales.
- *Client Credentials*: solo para comunicación máquina-a-máquina (BFF → servicios, integración con proveedores). Internamente se usa **mTLS con service mesh (Istio)** + client credentials para identidad de servicio.
- *CIBA*: útil a futuro para autorizar desde la app operaciones iniciadas en otro canal (call center), no para el login principal.

**IdP: Auth0** soporta OIDC, WebAuthn/passkeys, políticas de cliente para perfiles FAPI y DPoP en versiones recientes (validar versión al implementar), es extensible (SPI para integrar el motor de riesgo en el flujo de autenticación) y se puede desplegar dentro de la cuenta del banco, lo que simplifica la residencia de datos. **Alternativas:** Ping Identity (ForgeRock) o Transmit Security si se prefiere un producto comercial con orquestación de riesgo integrada; Amazon Cognito se descartó por su soporte limitado de FAPI.

---

## 3. Onboarding digital, KYC y biometría

### 3.1 Onboarding con reconocimiento facial (ver secuencia `S2`)
1. Datos mínimos + **OTP** a celular y correo (verifica canales de notificación desde el inicio).
2. **Consentimiento expreso** para tratar datos biométricos (dato sensible según la LOPDP), versionado y con hash.
3. Captura de **cédula** (OCR, detección de alteraciones) y **selfie con prueba de vida pasiva** con el SDK on-device.
4. En servidor: verificación del paquete firmado por el SDK (**anti-inyección** de video/cámaras virtuales), **liveness PAD certificado ISO/IEC 30107-3 (iBeta nivel 1 y 2)**, **match facial 1:1** selfie vs. cédula.
5. **Validación contra Registro Civil**, **screening AML/PEP** y **score de fraude** (emulador, root, velocidad de solicitudes).
6. Aprobación automática → alta en Core + creación de identidad en Keycloak; casos dudosos → cola de Backoffice.

### 3.2 Herramientas recomendadas

| Necesidad | Recomendación principal | Alternativas | Criterio |
|---|---|---|---|
| Captura de documento + liveness + match facial | **FacePhi** o **Veridas** | Jumio, Incode, iProov, Entrust (Onfido) | Presencia en banca latinoamericana, SDK nativo iOS/Android con wrapper React Native, certificación iBeta PAD, opción de procesamiento en la nube del banco |
| Validación de identidad oficial | **Registro Civil** (servicios web habilitados para entidades financieras) | — | Fuente de verdad del ciudadano |
| AML / PEP | **Interpol** + listas locales (UAFE) | Dow Jones Risk & Compliance | Cobertura y auditoría del screening |
| Integridad del dispositivo | **Play Integrity API** + **Apple App Attest** | — | Bloquea apps modificadas y emuladores |
| Protección en tiempo de ejecución (RASP) | **Promon SHIELD** o **Guardsquare (DexGuard/iXGuard)** | Appdome | Anti-tampering, anti-hooking, detección de root/jailbreak |
| Antifraude transaccional | Modelo propio en el Servicio de Riesgo, o **Feedzai** | SAS Fraud Management | Scoring en tiempo real < 100 ms |

> Se evita depender de un único proveedor: el `KYC/Biometría Adapter` define una interfaz propia, de modo que cambiar FacePhi por Veridas (o usar uno como respaldo) no impacta al flujo.

### 3.3 Métodos de acceso después del onboarding

| Método | Uso | Implementación |
|---|---|---|
| **Usuario + contraseña + OTP** | Primer acceso en un dispositivo nuevo, recuperación, web sin passkey | Keycloak (política de contraseñas NIST 800-63B, verificación contra contraseñas filtradas) |
| **Biometría local (huella / Face ID)** | Método **recomendado** para el día a día en la app | `BiometricPrompt` **Clase 3 (fuerte)** en Android y `LocalAuthentication` en iOS desbloquean una **llave FIDO2 / passkey** guardada en StrongBox / Secure Enclave. La biometría **nunca sale del teléfono**; el servidor solo verifica una firma criptográfica. |
| **Passkeys (WebAuthn)** | Web sin contraseña, sincronizable entre dispositivos del cliente | WebAuthn nativo de Keycloak |
| **Re-verificación facial** | Cambio de dispositivo, desbloqueo de cuenta, cambio de celular | Mismo proveedor KYC (selfie vs. plantilla del onboarding) |

---

## 4. Frontend: dos opciones de stack

| Criterio | **Opción A (recomendada): React + React Native** | **Opción B: Angular + Flutter** |
|---|---|---|
| Web SPA | React 19 + TypeScript + Vite, TanStack Query, React Router | Angular 20+ (signals, standalone components) |
| Móvil multiplataforma | React Native (New Architecture: Fabric/TurboModules), con prebuild de Expo | Flutter 3 (Dart) |
| Lenguaje | **Un solo lenguaje (TypeScript)** en web, móvil y BFF (NestJS) | Dos lenguajes (TypeScript + Dart) |
| Código compartido | Monorepo (Nx/Turborepo): cliente de API generado de OpenAPI, validaciones, i18n, design tokens, lógica de dominio | Solo contratos OpenAPI |
| Rendimiento UI | Muy bueno con la nueva arquitectura; nativo real | Excelente, render propio (Impeller), UI idéntica en iOS/Android |
| SDK KYC / RASP / biometría | Módulos nativos o wrappers oficiales de los proveedores; acceso directo a Keychain/Keystore | Plugins disponibles; algunos proveedores priorizan RN o nativo (validar) |
| Talento en el mercado | Muy amplio (React es el framework web más usado) | Angular amplio en banca; Flutter en crecimiento |
| Riesgo | Gestión de dependencias npm (mitigado con SCA y lockfiles firmados) | Menor ecosistema de librerías de seguridad bancaria |

**Selección: Opción A.** Un único lenguaje y tooling para web, móvil y BFF reduce el costo de mantenimiento, permite equipos *full-stack por dominio* (squad de Transferencias que hace web + móvil + BFF) y comparte código crítico (validaciones de montos, formato de cuentas, cliente de API). React Native permite integrar los SDK nativos de biometría y RASP sin capas extra.
**Cuándo elegir B:** si el banco ya tiene un equipo fuerte en Angular y busca una UI móvil pixel-perfect idéntica entre plataformas, Flutter es igual de válido.

**Lineamientos comunes:** OWASP ASVS (web) y **MASVS** (móvil), *certificate pinning*, sin datos sensibles en almacenamiento local, ofuscación, CSP estricta y SRI en la SPA, accesibilidad WCAG 2.2 AA, design system propio.

---

## 5. Patrones de diseño aplicados

| Patrón | Dónde | Problema que resuelve |
|---|---|---|
| **API Gateway** | Borde | Punto único de seguridad, cuotas y enrutamiento |
| **Backend for Frontend + Aggregator** | BFF Web / Móvil | Respuestas a la medida de cada canal; menos llamadas desde el dispositivo |
| **Token Handler** | BFF Web | Tokens fuera del navegador |
| **Anti-Corruption Layer + Adapter** | Adaptador Core, adaptadores KYC/RC/AML | Aísla modelos y protocolos legados; permite cambiar de proveedor |
| **Facade** | Customer 360 Facade | Une Core + Datos Extendidos en un agregado |
| **Strategy + Factory** | Transferencias | Un tipo de transferencia = una estrategia; agregar "pagos inmediatos con llave" no toca las demás |
| **Saga (orquestada) + compensación** | Transferencias | Consistencia entre Core y Hub de Pagos sin transacciones distribuidas |
| **Transactional Outbox** | Transferencias, Onboarding | El evento se publica **si y solo si** se confirmó el cambio de estado |
| **Idempotency Key** | Transferencias, Notificaciones, Auditoría | Evita doble débito y notificaciones duplicadas ante reintentos |
| **Circuit Breaker, Retry con backoff, Timeout, Bulkhead** | Clientes de servicio (Resilience4j / opossum) | Contiene fallos del Core o de proveedores |
| **Cache-Aside + Decorator + Refresh-Ahead** | Servicio de Clientes / Movimientos | Caché de clientes frecuentes (ver §6) |
| **Publish/Subscribe + Observer** | Kafka, invalidación de caché, notificaciones | Desacople temporal entre productores y consumidores |
| **Change Data Capture** | Base de Datos Principal → Kafka | Notificar movimientos de cualquier canal sin modificar el Core |
| **Database per service** | Esquemas por servicio en Aurora | Autonomía de despliegue |
| **State Machine** | Onboarding, Saga | Flujos largos, reanudables y auditables |

---

## 6. Auditoría y caché

### 6.1 Base de datos de auditoría
- **Captura**: cada request de negocio en los BFF y cada cambio de estado relevante en los servicios emite un evento `AccionCliente` (quién, qué, cuándo, desde dónde: `clienteId`, `accion`, `recurso`, `resultado`, `ip`, `deviceId`, `appVersion`, `traceId`, `timestamp`, datos *antes/después* enmascarados).
- **Transporte**: tópico Kafka `auditoria.acciones` (replicación 3, `acks=all`, retención 7 días como buffer).
- **Almacenamiento caliente**: Aurora PostgreSQL dedicada, tablas **particionadas por mes**, **append-only** (el rol de la aplicación no tiene `UPDATE/DELETE`), con **encadenamiento hash** (`hash = SHA-256(registro || hash_anterior)`) que permite demostrar que nadie alteró ni borró registros.
- **Archivo**: particiones de más de 13 meses se exportan a Parquet en **S3 Object Lock modo Compliance** (WORM) y se consultan con Athena. La retención final la define Cumplimiento según la normativa vigente.
- **Por qué no QLDB**: AWS terminó el soporte de Amazon QLDB; el encadenamiento hash en PostgreSQL + Object Lock ofrece la misma garantía con tecnología estándar.
- **Componentes**: Audit Publisher (BFF), Audit Event Consumer, Hash Chain Writer, Audit Repository, Archiver, Audit Query API (ver diagrama `03f`).

### 6.2 Caché para clientes frecuentes
- **Patrón base: Cache-Aside** implementado como **Decorator** del repositorio (`CachingCustomerRepository` envuelve al `CoreClient`): en *hit* responde desde Redis; en *miss* consulta el Core y guarda con TTL.
- **Detección de cliente frecuente**: `FrequentClientTracker` incrementa un *sorted set* en Redis por cliente en una ventana deslizante de 30 días. Supera el umbral (p. ej., ≥ 8 sesiones/mes) → cliente frecuente.
- **Refresh-Ahead**: al iniciar sesión un cliente frecuente, el `CacheWarmer` precarga perfil, productos y últimos movimientos de forma asíncrona, y los refresca antes de expirar.
- **TTL diferenciados**: datos de perfil 24 h; productos 1 h; saldos y últimos movimientos 60 s **más invalidación por evento**.
- **Invalidación por eventos (Observer)**: `CacheInvalidationListener` consume `MovimientoRegistrado` (CDC) y `ClienteActualizado` y borra las claves afectadas: el saldo nunca queda desactualizado más allá de la latencia del CDC.
- **Degradación**: si el circuit breaker hacia el Core está abierto, se devuelve la última versión en caché marcada como `stale` ("Saldo al 10:42"); **las transferencias nunca usan saldos de caché**, siempre validan en el Core.
- **Seguridad**: Redis con TLS, AUTH/RBAC y cifrado en reposo; claves por `clienteId` hasheado; sin datos de tarjeta.
- **Componentes**: Cliente API, Customer 360 Facade, Caching Customer Repository, Frequent Client Tracker, Cache Warmer, Cache Invalidation Listener, Core Client y ElastiCache (diagrama `03b`).

---

## 7. Notificaciones

**Requisito normativo:** notificar **cada movimiento**. Por eso la fuente no es solo la plataforma digital (`TransferenciaEjecutada`) sino el **CDC sobre la Base de Datos Principal** (`MovimientoRegistrado`), que captura también cajero, ventanilla, débitos automáticos y transferencias recibidas.

| Canal | Proveedor | Uso | Ventaja |
|---|---|---|---|
| **1. Push** | FCM (Android) + APNs (iOS) | Canal principal, en tiempo real | Inmediato, sin costo por mensaje |
| **2. Correo electrónico** | **Amazon SES** (dominio con SPF, DKIM, DMARC) | Todos los movimientos; constancia | Registro durable para el cliente |
| **3. SMS** | AWS End User Messaging SMS o agregador local con rutas directas a operadoras | Alertas de seguridad, montos altos y **fallback** si el push no se confirma en N segundos | Llega sin internet ni app |
| 4. Buzón in-app | Propio (BD operacional) | Historial consultable | Evidencia ante reclamos |

**Reglas:** el `Channel Router` aplica Strategy por criticidad (seguridad > alto monto > movimiento normal), preferencias del cliente (sin poder desactivar el mínimo regulatorio) y **deduplicación por id de movimiento**. Los push llevan payload mínimo ("Débito de $25,00 en cuenta ****1234"), sin saldos completos ni datos personales. Reintentos con backoff y tópicos DLQ; métricas de entrega por canal para demostrar cumplimiento.
