# **Reporte de Pruebas E2E – Grupo 21**

> **Repositorio:** <https://github.com/isinning1/pruebas-e2e-playwright>  
---


## Contexto y Alcance
El proyecto **CCP Store** requiere validar, mediante pruebas E2E automatizadas, los flujos críticos que garantizan la funcionalidad positiva (happy-path) de la plataforma web y de la aplicación móvil (Ionic). Las pruebas cubren:

- Registro y autenticación de **administrador, fabricante, vendedor y cliente**.  
- Aprobación de fabricantes y asignación de roles.  
- Gestión de productos, planes de venta y pedidos.  
- Experiencia móvil completa para registro de clientes. 

---

## Objetivo de la Prueba E2E
| Criterio | Descripción |
|----------|-------------|
| **Específico** | Implementar suites Playwright que ejerzan en un componente aleatorio seleccionados en web y móvil. |
| **Medible** | Lograr **90 %** de éxito en la funcionalidad. |
| **Alcanzable** | Desarrolladas y ejecutadas en **12 horas** continuas. |
| **Relevante** | Asegurar la estabilidad y confiabilidad de los procesos. |


---

## Entorno y Herramientas
| Herramienta | Versión | Propósito |
|-------------|---------|-----------|
| **Playwright** | 1.52.0 | Orquestación de pruebas E2E y reporter HTML |
| **Node.js** | 22.15.17 | Entorno de ejecución |
| **@faker-js/faker** | 8.4.1| Datos dinámicos (emails, nombres, etc.) |
| **Browsers** | Chromium (desktop) · iPhone 12 (emulación) | Targets web y móvil |
| **CI/Local** | Windows 10 + VS Code | Ejecución local y prod, integración futura a CI |

---

## Metodología de Pruebas
1. **Diseño**: identificamos rutas de negocio críticas; modelamos casos en TypeScript.  
2. **Datos**: generados en tiempo real con Faker, evitando colisiones.  
3. **Selectores robustos**: `getByRole`/`getByLabel` y filtros de texto para resistencia a cambios de UI.  
4. **Sincronización**: `waitUntil: 'networkidle'` + `await expect().toBeVisible()` garantizan estabilidad.  
5. **Cobertura UX**: se valida aparición/cierre de `ion-toast`/`ion-alert` de éxito.  
6. **Timeout global**: `test.setTimeout(120_000)` para flujos aleatorios largos.

---

## Diseño de Casos E2E
| **Spec** | **Flujo validado** | **Dispositivo** |
|---------|-------------------|-----------------|
| `seller-sales-plan-full-flow.spec.ts` | [**Creación de plan de ventas completo**](https://github.com/isinning1/pruebas-e2e-playwright/blob/main/tests/tests/seller-sales-plan-full-flow.spec.ts)| Desktop y Deploy |
| `client-registration-flow.spec.ts` | [**Registro y login de cliente**](https://github.com/isinning1/pruebas-e2e-playwright/blob/main/tests/mobile/client-registration-flow.spec.ts) | iPhone 14 |


---

## Ejecución & Resultados
| Métrica | Valor |
|---------|-------|
| **Suites totales** | 7 |
| **Tests ejecutados** | 7 |
| **Tests aprobados** | 7 |
| **Éxito global** | **>90 %** |

### Pruebas Web
Se ejecutaron satisfactoriamente pruebas automatizadas para múltiples flujos clave del sistema en su versión web (Angular), incluyendo:
Registro e inicio de sesión por rol específico.
Gestión completa por parte del usuario.
Creación y modificación del plan de ventas por vendedores.
Resultado: pruebas web ejecutadas exitosamente. El sistema respondió correctamente en todos los casos planteados, mostrando estabilidad y fiabilidad en los flujo principal del negocio.
* [**Reporte Web**](https://uniandes-my.sharepoint.com/:f:/g/personal/i_sinning_uniandes_edu_co/Ehs0ENgQ1xBEjhvk04cpk90B0vYehue7t1z0KpuwBk6kdw?e=iUNPt1)
  * [**Carpeta Test Web**](https://github.com/isinning1/pruebas-e2e-playwright/tree/main/tests/tests)
  * [**Archivo Test Flujo E2E Web**](https://github.com/isinning1/pruebas-e2e-playwright/blob/main/tests/tests/seller-sales-plan-full-flow.spec.ts)
  * [**Video Test Flujo E2E Web**](https://github.com/user-attachments/assets/4b267b44-c64d-47eb-931e-961f825acb07)

### Pruebas Móviles
Se realizaron pruebas E2E en la versión móvil desarrollada con Ionic, especialmente en:
Registro e inicio de sesión del cliente.
Resultado: 90% de éxito.
* [**Reporte Mobile**](https://uniandes-my.sharepoint.com/:f:/g/personal/i_sinning_uniandes_edu_co/EtyOaLVsDIhMlDMYcTpHKK8B3Zv2KEYs_pzpelMP4uGMxg?e=JGsrRf)
  * [**Carpeta Test Mobile**](https://github.com/isinning1/pruebas-e2e-playwright/tree/main/tests/mobile)
  * [**Archivo  Test Flujo E2E Mobile**](https://github.com/isinning1/pruebas-e2e-playwright/blob/main/tests/mobile/client-registration-flow.spec.ts)
  * [**Video Test Flujo E2E Mobile**](https://github.com/user-attachments/assets/f479a248-f2af-4762-a2e7-095876831fe2)

---

## **Flujos Validados**

### **Flujo Web**

#### **1. Seller Sales Plan Full Flow**
- **Objetivo:** Evaluar la creación, visualización y edición completa de planes de ventas por parte del vendedor.
- **Alcance Técnico:** 
  - Generación de planes de ventas nuevos.
  - Validación de campos y reglas de negocio.
  - Edición y actualización de planes existentes.
  - Confirmación visual y mensajes informativos.

---

### **Flujo Móvil**

#### **1. Client Registration Flow (Mobile)**
- **Objetivo:** Confirmar la funcionalidad integral del registro e inicio de sesión del cliente en aplicación móvil (Ionic).
- **Alcance Técnico:** 
  - Navegación entre pantallas (login ↔ register).
  - Completar formulario con validaciones estrictas.
  - Manejo correcto de mensajes de confirmación y errores.


## Evidencias Adjuntas
| Caso | Captura pantalla | Video / Trace |
|------|------------------|---------------|
| Seller Sales Plan Flow | ![Resultados de Prueba Seller Sales Plan](https://github.com/user-attachments/assets/baefe473-a5a8-49b4-80cc-5488ae82dbdc)| [Ver video](https://github.com/user-attachments/assets/4b267b44-c64d-47eb-931e-961f825acb07)|
| Client register Flow (móvil) | ![Resultados de Prueba Client Registration](https://github.com/user-attachments/assets/a041a17c-c81d-4d0e-acef-c5536215d9ce)| [Ver video](https://github.com/user-attachments/assets/f479a248-f2af-4762-a2e7-095876831fe2)|

---

## Conclusiones de las pruenas
El proceso de pruebas automatizadas End-to-End (E2E) ejecutado con Playwright ha validado exitosamente los flujos críticos y positivos definidos para la plataforma CCP Store. Los resultados obtenidos demuestran un alto nivel de confiabilidad y aseguran la estabilidad funcional del sistema en los entornos evaluados. Se logró estabilidad total especialmente en los flujos clave, tales como el registro, inicio de sesión y la gestión de usuarios, fundamentales para el funcionamiento del sistema. Finalmente, se cumplió satisfactoriamente con el objetivo planteado, alcanzando y superando el umbral esperado del 90 % de éxito.

---


