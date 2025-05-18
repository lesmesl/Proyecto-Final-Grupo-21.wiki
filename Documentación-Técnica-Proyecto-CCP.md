# Documentación Técnica Proyecto CCP
---
# Documentación Técnica — **Backend** del Proyecto CCP

## 1. Introducción

Este documento describe la arquitectura y funcionamiento del microservicio backend implementado con AWS Lambda, API Gateway y servicios complementarios de AWS. La infraestructura está definida como código (IaC) utilizando AWS CDK en Python.

## 2. Arquitectura General

El sistema es un microservicio serverless basado en AWS Lambda que expone funcionalidades a través de Amazon API Gateway:

- **Lógica de Negocio**: Implementada en `/src`
- **Infraestructura**: Definida en `/iac`

### 2.1 Diagrama de Arquitectura

```
┌─────────────────┐     ┌────────────────┐     ┌─────────────────┐
│  API Gateway    │────▶│  AWS Lambda    │────▶│  PostgreSQL     │
└─────────────────┘     └────────────────┘     └─────────────────┘
        │                       │                      
        ▼                       ▼                      
┌─────────────────┐     ┌────────────────┐            
│  AWS Cognito    │     │  Amazon SQS    │            
└─────────────────┘     └────────────────┘            
                               │                      
                               ▼                      
                        ┌────────────────┐            
                        │  Amazon S3     │            
                        └────────────────┘            
```

## 3. Estructura del Proyecto

```
/
├── src/                          # Código fuente principal
│   ├── lambda_functions/         # Configuración y handlers de Lambda
│   │   ├── api_handler.py        # Handler principal para API Gateway
│   │   ├── auth_handler.py       # Handler para autenticación
│   │   ├── dependencies.py       # Gestión de dependencias
│   │   └── config.py             # Configuración de Lambda
│   └── app/                      # Lógica de negocio
│       ├── admin/                # Módulo de administración
│       ├── client/               # Módulo de clientes
│       ├── logistics/            # Módulo de logística
│       └── [otros módulos]       # Módulos adicionales
├── iac/                          # Infraestructura como código
│   ├── app.py                    # Punto de entrada para CDK
│   ├── config.py                 # Configuración de stacks
│   └── stacks/                   # Definición de stacks CDK
├── tests/                        # Tests automatizados
└── tasks.py                      # Tareas de administración
```

## 4. Estructura del Código

### 4.1 Patrón de Diseño

El código sigue un patrón de diseño en capas con separación clara de responsabilidades:

#### 4.1.1 Estructura de Módulos

Cada módulo funcional (como `reports`, `client`, `product`) sigue esta estructura:

```
module/
├── dto/              # Objetos de transferencia de datos
├── repositories/     # Acceso a datos
├── routes/           # Definición de endpoints API
└── services/         # Lógica de negocio
```

#### 4.1.2 Flujo de Datos

El flujo de datos sigue este patrón:

1. **Routes**: Reciben solicitudes HTTP y llaman a los servicios
2. **Services**: Implementan la lógica de negocio y utilizan repositorios
3. **Repositories**: Acceden a la base de datos
4. **DTOs**: Definen la estructura de los datos de entrada/salida

### 4.2 Ejemplo: Módulo de Reportes

**DTO (src/app/reports/dto/report_dto.py)**
```python
class SellerReportResponse(BaseModel):
    seller_id: str = Field(..., description="ID del vendedor")
    seller_name: str = Field(..., description="Nombre del vendedor")
    # Otros campos...
```

**Repository (src/app/reports/repositories/report_repository.py)**
```python
class ReportRepository:
    def get_seller_reports(self) -> list:
        # Consulta SQL para obtener reportes...
        
    def get_seller_report_by_id(self, seller_id: str) -> dict:
        # Consulta SQL para obtener reporte específico...
```

**Service (src/app/reports/services/report_service.py)**
```python
class ReportService:
    def get_seller_reports(self) -> list:
        # Lógica de negocio y llamada al repositorio...
        
    def get_seller_report_by_id(self, seller_id: str) -> dict:
        # Lógica de negocio y llamada al repositorio...
```

**Routes (src/app/reports/routes/report_routes.py)**
```python
def register_report_routes(app: APIGatewayRestResolver):
    @app.get("/api/reports")
    def get_seller_reports() -> Any:
        # Manejo de solicitud HTTP...
        
    @app.get("/api/reports/<seller_id>")
    def get_seller_report(seller_id: str) -> Any:
        # Manejo de solicitud HTTP...
```

## 5. Componentes de Infraestructura

### 5.1 Funciones Lambda

El sistema utiliza dos funciones Lambda:

1. **Lambda Principal**: Maneja operaciones de negocio y API.
   - Handler: `src/lambda_functions/api_handler.py`
   - Responsabilidades: Procesamiento de solicitudes API, lógica de negocio

2. **Lambda de Autenticación**: Maneja procesos de autenticación.
   - Handler: `src/lambda_functions/auth_handler.py`
   - Responsabilidades: Autenticación y autorización

### 5.2 API Gateway

El API Gateway enruta solicitudes HTTP a las funciones Lambda con:
- Configuración CORS
- Validación de solicitudes
- Integración con Cognito
- Documentación Swagger en `/api/swagger`

### 5.3 Base de Datos

PostgreSQL en Amazon RDS con:
- Grupos de seguridad para acceso restringido
- Credenciales en AWS Secrets Manager
- Conexiones desde Lambda a través de VPC

### 5.4 Autenticación

AWS Cognito para gestión de usuarios:
- User Pool para almacenamiento de usuarios
- Integración con API Gateway para validación de tokens

### 5.5 Almacenamiento y Colas

- **Amazon S3**: Almacenamiento de archivos
- **Amazon SQS**: Gestión de mensajes asíncronos

## 6. Implementación CDK

La infraestructura está definida en stacks CDK:

- **CognitoStack**: User Pool de Cognito
- **SqsStack**: Colas SQS
- **DatabaseStack**: Base de datos PostgreSQL en RDS
- **S3BucketStack**: Bucket S3
- **AuthLambdaStack**: Lambda de autenticación
- **BackendStack**: Lambda principal
- **ApiGatewayStack**: API Gateway

## 7. Despliegue

```bash
poetry run invoke deploy
```

El proceso de despliegue:
1. Limpia directorios de construcción
2. Construye las capas de dependencias para Lambda
3. Sintetiza las plantillas CloudFormation
4. Despliega todos los stacks de AWS

## 8. Pruebas

```bash
docker-compose -f docker-compose.test.yml up -d  # Entorno local
poetry run invoke tests  # Ejecución de tests
```

## 9. Seguridad

- Autenticación con tokens JWT (Cognito)
- Secretos en AWS Secrets Manager
- Acceso basado en mínimo privilegio
- VPC para aislamiento de red
- Grupos de seguridad para control de acceso

---

Esta documentación técnica proporciona una visión general de la arquitectura, estructura del código y funcionamiento del microservicio.

---
# Documentación Técnica — **Frontend Mobile** del Proyecto CCP
---
## 1. Arquitectura General

El proyecto CCP es una aplicación móvil desarrollada con Ionic y Angular, diseñada para dos tipos de usuarios principales: vendedores y clientes. La aplicación sigue una arquitectura modular y está organizada en diferentes capas.

### 1.1 Estructura del Proyecto

```
src/
├── app/
│   ├── client/         # Módulo para funcionalidades de clientes
│   ├── seller/         # Módulo para funcionalidades de vendedores
│   ├── login/          # Módulo de autenticación
│   ├── guards/         # Guardias de ruta
│   ├── services/       # Servicios de la aplicación
│   └── app.module.ts   # Módulo principal
├── assets/            # Recursos estáticos
├── environments/      # Configuraciones de entorno
└── theme/            # Estilos y temas
```

## 2. Módulos Principales

### 2.1 Módulo de Cliente (client/)
* Gestiona todas las funcionalidades específicas para usuarios tipo cliente
* Incluye la página principal del cliente (HomePageClient)

### 2.2 Módulo de Vendedor (seller/)
* Contiene las funcionalidades específicas para vendedores
* Incluye:
  * Página principal del vendedor (HomePage)
  * Componente de visita a clientes (ClientVisitPage)

### 2.3 Módulo de Autenticación (login/)
* Maneja el proceso de inicio de sesión
* Implementa la lógica de autenticación para ambos tipos de usuarios

## 3. Servicios

### 3.1 Servicios de Cliente
* `login-client.service.ts`: Gestiona la autenticación de clientes
* `register.service.ts`: Maneja el registro de nuevos usuarios

### 3.2 Servicios de Vendedor
* `assigned-clients.service.ts`: Administra los clientes asignados a vendedores
* `client-visit.service.ts`: Gestiona las visitas programadas a clientes

### 3.3 Servicios de Entrega
* `deliveries.service.ts`: Maneja la información de entregas
* `scheduled-deliveries.service.ts`: Gestiona las entregas programadas

### 3.4 Servicios de Utilidad
* `translation.service.ts`: Implementa la internacionalización (i18n) de la aplicación

## 4. Características Técnicas

### 4.1 Internacionalización
* Implementada usando @ngx-translate/core
* Soporte para idiomas: inglés (en) y español (es)
* Archivos de traducción ubicados en `assets/i18n/`

### 4.2 Testing
* Implementación de pruebas unitarias para todos los servicios
* Archivos de prueba con extensión `.spec.ts`
* Cobertura de pruebas para:
  * Servicios de autenticación
  * Servicios de gestión de clientes
  * Servicios de entregas
  * Servicios de traducción

### 4.3 Seguridad
* Implementación de guardias de ruta (`guards/`)
* Manejo de autenticación y autorización
* Protección de rutas basada en roles (vendedor/cliente)

## 5. Dependencias Principales
* Ionic Framework
* Angular
* Ngx-Translate para internacionalización
* HttpClient para comunicación con API

## 6. Consideraciones de Desarrollo
* La aplicación está diseñada para ser escalable y mantenible
* Implementación de patrones de diseño como servicios singleton
* Separación clara de responsabilidades entre módulos
* Soporte para 2 idiomas desde el diseño inicial

---

---
# Documentación Técnica — **Frontend Web** del Proyecto CCP
---
* Se informa a los Stakeholders **toda** la información técnica del **Frontend Web** para facilitar onboarding, revisiones de código, auditorías de calidad y transferencias de conocimiento.
---
## Resumen Ejecutivo de implementaciones y tecnologías 

| Aspecto | Descripción |
|---------|-------------|
| **Framework** | Angular 19 |
| **Paradigma** | Modular por dominio funcional |
| **Roles Cubiertos** | Fabricantes, Vendedores, Administradores, Gerentes y Logística|
| **Funciones Principales** | Registro/autenticación, creación y carga de productos, creación y gestión de planes de venta, dashboards de roles, búsqueda de productos, consulta de reporte de desempeño |
| **Persistencia** | HTTPS ⇄ Backend API + AWS API Gateway (JWT Bearer) |
| **i18n** | `ngx-translate` (`es` / `en`) |
| **UI Kit** | Angular Material 19, Bootstrap 5.3 |
| **Notificaciones** | `ngx-toastr` |
| **Pruebas** | Unitarias/integración (Karma + Jasmine),  cobertura ≥ 80 %, E2E (Playwright) |
| **CI/CD** | GitHub Actions → lint → test → build → deploy (AWS Amplify) |

---

## Arquitectura del Sistema
### 🔹 **Componentes Principales**
1. **Frontend Web**: Angular 
2. **Backend**: FastAPI + PostgreSQL + AWS Lambda.
3. **Sistema de Mensajería**: AWS SQS para comunicación entre microservicios.
4. **Base de Datos**:
   - **PostgreSQL (AWS RDS)**: Almacenamiento de datos estructurados.
5. **Infraestructura y Seguridad**:
   - Despliegue en **AWS  lambda** con escalado automático.
   - Autenticación segura con JWT.

## **Stack Tecnológico y Justificación**
| Tecnología | Uso |
|------------|-----|
| **FastAPI** | Backend API de alto rendimiento, asincrónico, con validación automática |
| **Angular** | Desarrollo del frontend web modular y escalable |
| **Playwright** | Pruebas automatizadas en frontend y backend |
| **AWS  lambda** | Para los microservicios |
| **AWS SQS** | Sistema de mensajería asíncrona para eventos |
| **AWS RDS (PostgreSQL)** | Base de datos relacional con alta disponibilidad |

### Principios Aplicados
* Stand-alone Components → menos boilerplate, mejor tree-shaking.
* RxJS con Observables fuertemente tipados.
* Guards para rutas protegidas y manejo global de errores.
* Modelos y servicios.

## Estructura de Carpetas proyecto-final-web/
```text
│
├─ src/
│  ├─ app/
│  │  ├─ seller/              # Módulo Seller
│  │  ├─ manufacturer/        # Módulo Manufacturer
│  │  ├─ performance/         # Reportes
│  │  ├─ app.routes.ts        # Rutas raíz
│  │  └─ app.config.ts        # Config global
│  ├─ assets/
│  │  └─ i18n/                # es.json | en.json
│  └─ styles.scss
```

## Listado Completo de Artefactos

Tipo | Archivo / Carpeta
-- | --
Root | app.component.{ts,html,scss,spec.ts}
Routing | app.routes.ts, app.config.ts
Core | auth.guard.ts, auth.interceptor.ts, auth.service.ts, toast.service.ts
Modelos | seller.model.ts, sales-plan.model.ts, sales-plan-geography.ts, sales-plan-routes.ts, product.model.ts, performance-report.model.ts
Seller | seller-register.component.*, seller-dashboard.component.*, create-sales-plan.component.*, edit-sales-plan.component.*, sales-plan-detail.component.*
Manufacturer | manufacturer-dashboard.component.*, upload-product.component.*, create-product.component.*, edit-product.component.*, product-detail.component.*
Performance | performance-dashboard.component.*
Warehouse (POC) | warehouse.component.*
Servicios | seller.service.ts, sales-plan.service.ts, manufacturer.service.ts, product.service.ts, performance-report.service.ts
Pruebas Unitarias | Todos los *.spec.ts correspondientes (cobertura ≥ 80 %)
E2E | Playwright specs: manufacturer-product-full-flow.spec.ts, seller-sales-plan-full-flow.spec.ts, admin-role-flow.spec.ts, etc.


## Internacionalización (i18n)
* @ngx-translate/core 16 con cargador HTTP (TranslateHttpLoader).
* Archivos es.json y en.json estructurados por dominio.
* Conmutador de idioma en la Navbar (persistencia en localStorage).
* Claves en kebabCase (manufacturer.upload.success).

## Estilos & UX
* Angular Material 19 para UI coherente.
* Bootstrap 5.3: grid y utilidades (d-flex, gx-3, etc.).
* FontAwesome 6: importación selectiva (shaking).
* Toasts: ToastService (wrapper ngx-toastr) — 3 s, top-center.
* Accesibilidad: Roles ARIA, contraste AA, cdkTrapFocus en diálogos.

## Pruebas y Calidad
###  Unitarias — Karma + Jasmine
* Cobertura mínima 80 %.
* Mocks con jasmine-auto-spies.
* Pruebas de pipes, guards, componentes y servicios.
### E2E — Playwright
Proyecto | BaseURL | Flujo Validado
-- | -- | --
Local | http://localhost:4200 | Todos Validados
Producción | [https://main.<hash>.amplifyapp.com](https://main.d2sk28qnzn31cz.amplifyapp.com/) | Todos Validados

## Dependencias y Versionado
* [**Dependencias del Proyecto**](https://github.com/Mayistikar/Proyecto-Final-FE-Web/blob/main/package.json)  

## Automatización CI/CD
* 📂 **Evidencia:** [**Ambiente de trabajo DevOps Frontend Web**](https://main.d2sk28qnzn31cz.amplifyapp.com/)
   * [**Enlace Repositorio Frontend Web**](https://github.com/Mayistikar/Proyecto-Final-FE-Web)
   * [**Repositorio Frontend Web Actions CI/CD**](https://github.com/Mayistikar/Proyecto-Final-FE-Web/actions)
   * [**Repositorio Frontend Web con Workflows CI/CD**](https://github.com/Mayistikar/Proyecto-Final-FE-Web/tree/main/.github/workflows)

## Ejecución & Despliegue
* [**README**](https://github.com/Mayistikar/Proyecto-Final-FE-Web/blob/main/README.md)

