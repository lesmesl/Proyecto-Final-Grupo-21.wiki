# Documentación Técnica — **Frontend Web** del Proyecto CCP
*Versión 1.0 — 13 de mayo de 2025*  
**Grupo 21 — MISO**

---

## Tabla de Contenido
1. [Propósito](#propósito)  
2. [Resumen Ejecutivo](#resumen-ejecutivo)  
3. [Arquitectura](#arquitectura)  
4. [Estructura de Carpetas](#estructura-de-carpetas)  
5. [Listado Completo de Artefactos](#listado-completo-de-artefactos)  
6. [Internacionalización (i18n)](#internacionalización-i18n)  
7. [Estilos & UX](#estilos--ux)  
8. [Gestión de Estado, Seguridad y Rendimiento](#gestión-de-estado-seguridad-y-rendimiento)  
9. [Pruebas y Calidad](#pruebas-y-calidad)  
10. [Dependencias y Versionado](#dependencias-y-versionado)  
11. [Automatización CI/CD](#automatización-cicd)  
12. [Guías de Contribución](#guías-de-contribución)  
13. [Ejecución Local & Despliegue](#ejecución-local--despliegue)  
14. [Roadmap Próximos Pasos](#roadmap-próximos-pasos)  

---

Se informa a los Stakeholders **toda** la información técnica del **Frontend Web** para facilitar onboarding, revisiones de código, auditorías de calidad y transferencias de conocimiento.

---

## Resumen Ejecutivo de implementaciones y tecnologías 

| Aspecto | Descripción |
|---------|-------------|
| **Framework** | Angular 19 (stand-alone components) + Vite plugin (`@analogjs/vite-plugin-angular`) |
| **Paradigma** | SPA modular con carga perezosa por dominio funcional |
| **Roles Cubiertos** | Fabricantes, Vendedores, Administradores, Gerentes y Logística|
| **Funciones Principales** | Registro/autenticación, creación y carga de productos, creación y gestión de planes de venta, dashboards de roles, búsqueda de productos, consulta de reporte de desempeño |
| **Persistencia** | HTTPS ⇄ Backend API + AWS API Gateway (JWT Bearer) |
| **i18n** | `ngx-translate` (`es` / `en`) |
| **UI Kit** | Angular Material 19, Bootstrap 5.3, FontAwesome 6 |
| **Notificaciones** | `ngx-toastr` |
| **Pruebas** | Unitarias/integración (Karma + Jasmine),  cobertura ≥ 80 %, E2E (Playwright) |
| **CI/CD** | GitHub Actions → lint → test → build → deploy (AWS Amplify) |

---

## Arquitectura
## Arquitectura del Sistema
El sistema se diseñó utilizando Figma para diagramar el prototipo de la solución para visualizar la **arquitectura** propuesta para el desarrollo de la solución, que garantice la **disponibilidad, escalabilidad y desempeño del sistema**.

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
* Guards & Interceptors para rutas protegidas y manejo global de errores.
* Lazy Loading → Time-to-Interactive bajo.
* SOLID / DRY en modelos y servicios.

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
│  ├─ environments/           # Variables de entorno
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
* Cobertura mínima 80 % (npm run coverage).
* Mocks con jasmine-auto-spies.
* Pruebas de pipes, guards, componentes y servicios.
### E2E — Playwright
Proyecto | BaseURL | Flujo Validado
-- | -- | --
Local | http://localhost:4200 | Registro vendedor, subida producto, autorización admin.
Producción | https://main.<hash>.amplifyapp.com | Smoke post-deploy

## Dependencias y Versionado
* [**Dependencias del Proyecto**](https://github.com/Mayistikar/Proyecto-Final-FE-Web/blob/main/package.json)  

## Automatización CI/CD
* 📂 **Evidencia:** [**Ambiente de trabajo DevOps Frontend Web**](https://main.d2sk28qnzn31cz.amplifyapp.com/)
   * [**Enlace Repositorio Frontend Web**](https://github.com/Mayistikar/Proyecto-Final-FE-Web)
   * [**Repositorio Frontend Web Actions CI/CD**](https://github.com/Mayistikar/Proyecto-Final-FE-Web/actions)
   * [**Repositorio Frontend Web con Workflows CI/CD**](https://github.com/Mayistikar/Proyecto-Final-FE-Web/tree/main/.github/workflows)

## Ejecución & Despliegue
* [**README**]https://github.com/Mayistikar/Proyecto-Final-FE-Web/blob/main/README.md

