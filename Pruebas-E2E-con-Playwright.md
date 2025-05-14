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

## Objetivo SMART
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
| **Playwright** | 1.41 | Orquestación de pruebas E2E y reporter HTML |
| **Node.js** | 20  | Entorno de ejecución |
| **@faker-js/faker** | 8| Datos dinámicos (emails, nombres, etc.) |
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
| `admin-role-flow.spec.ts` | Alta de admin → asignación de rol | Desktop |
| `login-roles.spec.ts` | Login multi-rol → redirección | Desktop |
| `manufacturer-registration-flow.spec.ts` | Registro de fabricante → aprobación → login | Desktop |
| `manufacturer-product-full-flow.spec.ts` | Crear & editar producto | Desktop |
| `seller-registration-flow.spec.ts` | Registro de vendedor → login | Desktop |
| `seller-sales-plan-full-flow.spec.ts` | Creación de plan de ventas completo | Desktop |
| `client-registration-flow.spec.ts` | Registro y login de cliente | iPhone 14 |


---

## Ejecución & Resultados
| Métrica | Valor |
|---------|-------|
| **Suites totales** | 7 |
| **Tests ejecutados** | 7 |
| **Tests aprobados** | 7 |
| **Éxito global** | **>90 %** |


[Reporte Web](https://uniandes-my.sharepoint.com/:u:/g/personal/i_sinning_uniandes_edu_co/EcqIkonaQtNLirurtE3CS0YBoKcaQ_ehvf3xY-ReEa7spA?e=9ABsM5)
[Reporte Mobile](https://uniandes-my.sharepoint.com/:u:/g/personal/i_sinning_uniandes_edu_co/EWMOtaedhkdMiS72Y0xhseYBppvGHIOJXQaBxQufXC7UOg?e=CMJc6d)
---

## Evidencias Adjuntas
| Caso | Captura pantalla | Video / Trace |
|------|------------------|---------------|
| Seller Sales Plan Flow | ![Resultados de Prueba Seller Sales Plan ](https://github.com/user-attachments/assets/baefe473-a5a8-49b4-80cc-5488ae82dbdc)| [Ver video](https://github.com/user-attachments/assets/4b267b44-c64d-47eb-931e-961f825acb07)|
| Client register Flow (móvil) | ![Resutlados de Prueba Client Registration](https://github.com/user-attachments/assets/a041a17c-c81d-4d0e-acef-c5536215d9ce)| [Ver video](https://github.com/user-attachments/assets/f479a248-f2af-4762-a2e7-095876831fe2)|

---

## Conclusionesde las pruenas
* El sistema alcanzó **estabilidad total** en los flujos principales: registro, login, y gestion de usuarios vitales para el sistema . 
* El objetivo **≥ 90 %** se alcanzó lo esperado con éxito**.  


---


