# 📌 Visión de Arquitectura - CCP

## 📍 Problema a Resolver
CCP es una compañía dedicada a la comercialización y distribución de productos de consumo masivo en cinco países, con una infraestructura operativa compuesta por más de 30 bodegas estratégicamente ubicadas.

Su modelo de negocio se fundamenta en la compra de productos a fabricantes nacionales e internacionales, el almacenamiento de inventario en sus bodegas y la posterior venta a supermercados, autoservicios y tiendas de barrio.

Actualmente, los procesos internos de CCP enfrentan desafíos significativos en términos de gestión de inventario, eficiencia logística, optimización de compras y ventas, y control de fraudes. La falta de información en tiempo real, la ineficiencia en la distribución y la dificultad para predecir la demanda han generado pérdidas significativas en productos perecederos y en insatisfacción del cliente.

El objetivo de la nueva arquitectura es desarrollar un sistema de apoyo a las áreas de compras, ventas y logística, proporcionando herramientas tecnológicas que optimicen las operaciones de CCP y mejoren la experiencia del cliente, asegurando la integración eficiente de procesos comerciales, administrativos y operativos.

## 🎯**Objetivos de los Stakeholders**
* **Stakeholder: Director General de CCP**
  * Expandir la cuota de mercado de CCP en un 3% anual durante los próximos 4 años, alcanzando una cobertura más amplia en zonas rurales y urbanas en los países donde opera.
  * Reducir en un 10% los costos asociados a errores en entregas (productos en mal estado, cantidades incorrectas o envíos erróneos) dentro de los próximos 2 años mediante la implementación de controles automatizados y trazabilidad en las entregas.
  * Reducir en un 60% las pérdidas por productos perecederos en un año mediante la implementación de un sistema de monitoreo de inventarios en tiempo real y algoritmos de predicción de demanda.

* **Stakeholder: Director de Compras**
  * Diseñar e implementar un módulo de proveedores web que permita el registro centralizado de fabricantes y su portafolio de productos, asegurando integración con los módulos de inventarios y ventas. Este módulo debe permitir la carga masiva de información en menos de 3 segundos y garantizar que los datos de proveedores y productos sean actualizados en menos de 10 horas/hombre.
  * Desarrollar un algoritmo de optimización de compras que analice el inventario actual, las ventas proyectadas y eventos comerciales en cada zona para calcular automáticamente la cantidad óptima de productos a adquirir. Este algoritmo deberá generar su resultado en menos de 4 segundos y permitir ajustes o modificaciones en menos de 30 horas/hombre.

* **Stakeholder: Director de Ventas**
  * Dotar a la fuerza de ventas con una aplicación móvil que permita consultar en tiempo real el inventario disponible y registrar pedidos en línea, asegurando que las cantidades solicitadas sean reservadas automáticamente. El sistema debe actualizar la información en menos de 2 segundos y garantizar la disponibilidad del servicio 24/7/365.
  * Implementar un algoritmo de recomendación de productos basado en geolocalización, eventos locales y patrones de consumo. Este algoritmo deberá procesar información en menos de 2 segundos y ser capaz de manejar hasta 100 solicitudes por minuto en períodos de alta demanda.
  * Optimizar la programación de visitas de los vendedores mediante una funcionalidad en la aplicación móvil que calcule las rutas más eficientes y sugiera cambios en la programación en tiempo real. El sistema debe reducir en un 25% el tiempo de desplazamiento en los primeros 6 meses de implementación.

* **Stakeholder: Director de Logística**
  * Desarrollar una aplicación web logística que permita gestionar y localizar productos en bodegas en menos de un segundo, asegurando que los pedidos sean preparados y enviados con la menor cantidad de errores posible.
  * Implementar un sistema de generación de rutas óptimas para entregas, asegurando que los pedidos sean enviados en un solo viaje siempre que sea posible. Este sistema debe calcular las mejores rutas en menos de 5 segundos y actualizar la información en menos de 500 milisegundos.
  * Reducir en un 10% el porcentaje de errores en entregas en los próximos 2 años mediante la implementación de un sistema de validación en tiempo real en el punto de entrega, con escaneo de códigos de barras.

## ⚠️ Riesgos Identificados
* Fallos de seguridad en la protección de datos y control de accesos.
* Vulnerabilidades de seguridad en la información financiera y de inventario.
* Fallos en la integración con proveedores externos y sistemas internos.
* Desafíos en la integración de sistemas internos con módulos de inventarios, ventas y logística.
* Errores en la gestión de inventarios, generando sobrestock o desabastecimiento de productos.
* Dependencia de terceros para la gestión de pagos y proveedores.
* Resistencia al cambio por parte del equipo de ventas y logística.
* Escalabilidad limitada si la arquitectura no se diseña adecuadamente desde el inicio.
* Mala planificación en la logística de entregas, afectando tiempos de distribución y satisfacción del cliente.
* Poca adopción del nuevo sistema por parte de vendedores y operadores logísticos.

## 📌 Restricciones de Negocio
* Tiempo para diseño de arquitectura: 8 semanas.
* Tiempo para implementación del MVP: 8 semanas.
* Presupuesto asignado: Equipo de arquitectura (4 personas) + equipo de desarrollo (4 personas) por 16 semanas.
* El equipo de trabajo no podrá exceder 4 personas en arquitectura y 4 en desarrollo
* Fecha límite inamovible: Se debe presentar un prototipo funcional en la semana 16 para inversión de riesgo.
* La aplicación debe operar 24/7 con una disponibilidad garantizada del 99.9%.


## 🔧 Restricciones de Tecnología
* Soporte para dispositivos móviles y web.
* Debe permitir integración con sistemas existentes de CCP.
* Debe garantizar escalabilidad para gestionar el crecimiento futuro del negocio.
* Monitoreo y registro de actividad para detectar anomalías o accesos no autorizados.
* El sistema debe poder **desplegarse en la nube (AWS o GCP)**.
* Posible Uso de **contenedores Docker** para facilitar despliegues y gestión del sistema.
* Posible uso de **Kubernetes o servicios serverless** según los requerimientos de escalabilidad.
* Infraestructura adaptable en la nube, considerando **AWS o Google Cloud Platform (GCP)**.
* Automatización del despliegue con CI/CD utilizando GitHub Actions y servicios nativos de la nube como AWS CodeBuild/CodeDeploy o GCP Cloud Build. 

#### 🚀 **Stack Tecnológico Recomendado**
Para garantizar el cumplimiento de las restricciones tecnológicas, se utilizará el siguiente **stack tecnológico**:

* **📌 Backend**
  - **Lenguaje y Framework:** Python con Flask.
  - **Base de Datos:** PostgreSQL o SQLite(por definir).
  - **API:** RESTful.

### **📌 Frontend**
  - **Framework:** Angular.

### **📌 Infraestructura**
  - **Nube:** AWS o Google Cloud Platform (GCP)(por definir).
  - **Orquestación:** Docker (con posibilidad de Kubernetes en el futuro)(por definir).
  - **Despliegue Automatizado:** CI/CD con GitHub Actions o AWS o GCP (por definir).

## 🕒 Esfuerzo Estimado

La compañía CCP requiere un sistema con múltiples módulos interconectados en las áreas de compras, ventas, logística y seguridad. Para la planificación, gestión de desarrollo y esfuerzo aplicaremos la metodología **SCRUM**.

Bajo **SCRUM**, el desarrollo se dividirá en **sprints iterativos de 3 semanas**, lo que permitirá:
* Adaptabilidad ante cambios en los requisitos del negocio.
* Entrega temprana de valor mediante la priorización de funcionalidades clave.
* Monitoreo constante del progreso a través de métricas como **Burn-down Chart** y herramientas como **Jira o GitHub Projects**.
* Colaboración cercana entre equipos de arquitectura, desarrollo y negocio.

Dado que CCP ha definido un equipo de **4 arquitectos y 4 desarrolladores**, el esfuerzo se organizará en dos fases clave:

- **Fase 1 - Diseño de Arquitectura (8 semanas)**
- **Fase 2 - Desarrollo e Implementación del MVP (8 semanas)**
* Cada fase sigue un **Backlog de Producto** priorizado con épicas y **user stories**, asegurando que las funcionalidades más críticas sean desarrolladas primero.

* 📌 **Estimación aproximada del Esfuerzo**
- **Duración total:** 16 semanas (**8 semanas de planificación + 3 sprints de 3 semanas cada uno + pruebas finales**).
- **Equipo:** 4 personas (arquitectura y desarrollo).
- **Dedicación en Planificación:** **12 horas semanales por persona (48 horas semanales en equipo)**.
- **Dedicación en Desarrollo:** **24 horas por sprint (3 semanas) por persona (96 horas en equipo por sprint)**.
- **Total de puntos de historia:** 100.
- **Total de horas estimadas:** 480 horas.
- **Total de horas hombre:** 1,920 horas.

* **Hitos del Proyecto y Esfuerzo Estimado**

***🟢 Fase 1 - Diseño de Arquitectura (Semana 1-8)**
| **Hito**     | **Código** | **Semana** | **Descripción** | **Horas Estimadas (Equipo)** | **Puntos de Historia** | **Horas Hombre (4 personas)** |
|-------------|------------|------------|-----------------|---------------------|------------------------|-----------------------------|
| **Inicio del Proyecto** | PROY-001 | 1  | Aprobación del Acta de Constitución | **48 horas** | **5**  | **192 horas** |
| **Diseño de Arquitectura** | PROY-002 | 2  | Inicio del diseño de arquitectura | **48 horas** | **5**  | **192 horas** |
| **Especificaciones** | PROY-003 | 3  | Especificación de requisitos | **48 horas** | **5**  | **192 horas** |
| **Revisión de Diseño** | PROY-004 | 4  | Revisión inicial del diseño de arquitectura | **48 horas** | **5**  | **192 horas** |
| **Gestión de Riesgos** | PROY-005 | 5  | Análisis de riesgos inicial | **48 horas** | **5**  | **192 horas** |
| **Pruebas de Concepto** | PROY-006 | 6  | Desarrollo de pruebas de concepto | **48 horas** | **5**  | **192 horas** |
| **Evaluación de Avance** | PROY-007 | 7  | Validación de resultados intermedios | **48 horas** | **5**  | **192 horas** |
| **Cierre de Diseño** | PROY-008 | 8  | Finalización de pruebas de concepto y aprobación de diseño | **48 horas** | **5**  | **192 horas** |

---

### **🔵 Fase 2 - Desarrollo del MVP (Semana 9-16)**
| **Sprint**     | **Código** | **Semana(s)** | **Descripción** | **Horas Estimadas (Equipo)** | **Puntos de Historia** | **Horas Hombre (4 personas)** |
|-------------|------------|------------|-----------------|---------------------|------------------------|-----------------------------|
| **Sprint 1** | PROY-009 | 9 - 11  | Inicio del desarrollo del prototipo (Módulo Compras) | **96 horas** | **30** | **384 horas** |
| **Sprint 2** | PROY-010 | 12 - 14  | Desarrollo iterativo del prototipo (Módulos Ventas y Logística) | **96 horas** | **35** | **384 horas** |
| **Sprint 3** | PROY-011 | 15 - 16  | Pruebas, seguridad y optimización del MVP | **96 horas** | **35** | **384 horas** |
| **Total** | - | **16 semanas** | **Cierre del Proyecto** | **480 horas** | **100** | **1,920 horas** |


## 🏗️ **Modelos de Arquitectura**
* 📂 **Evidencia:** [**PDF Vistas de Arquitectura**](https://github.com/user-attachments/files/18635571/MISW4501-ProyectoFinal-Grupo.21-Vistas.de.Arquitectura.-.Modelos.pdf) 
### 🔍 **Modelo de Contexto**
* ![**Modelo de contexto**](https://github.com/user-attachments/assets/0e62c937-ddae-4a9a-be23-7cf17305c1b6)
* 📂 **Evidencia:** [**Modelo de contexto**](https://github.com/user-attachments/assets/0e62c937-ddae-4a9a-be23-7cf17305c1b6)
* 📂 **Evidencia:** [**Explicación de Modelo de Contexto**](https://github.com/lesmesl/Proyecto-Final-Grupo-21/wiki/Diagrama-de-Contexto-Proyecto-CCP)
### 📌**Modelo de Dominio**
* ![**Modelo de dominio**](https://github.com/user-attachments/assets/bb97264e-bfd4-4718-a1c3-3386c303aed4)
* 📂 **Evidencia:** [**Modelo de dominio**](https://github.com/user-attachments/assets/bb97264e-bfd4-4718-a1c3-3386c303aed4)
* 📂 **Evidencia:** [**Explicación de Modelo de dominio**](https://github.com/lesmesl/Proyecto-Final-Grupo-21/wiki/Diagrama-de-Dominio-Proyecto-CCP)
### 🛠️ **Modelo de Componentes**
* ![**Modelo de componentes**](https://github.com/user-attachments/assets/f663ff44-9cee-41e4-ba44-2bdae540651c)
* 📂 **Evidencia:** [**Modelo de componentes**](https://github.com/user-attachments/assets/f663ff44-9cee-41e4-ba44-2bdae540651c)
* 📂 **Evidencia:** [**Explicación de Modelo de Componentes**](https://github.com/lesmesl/Proyecto-Final-Grupo-21/wiki/Diagrama-de-Componentes-de-Proyecto-CCP)
### 🌍 **Modelo de Despliegue**
* ![**Modelo de despliegue**](https://github.com/user-attachments/assets/2c2ec8ad-eacc-4d2b-9be4-acc78dc1d7ef)
* 📂 **Evidencia:** [**Modelo de despliegue**](https://github.com/user-attachments/assets/2c2ec8ad-eacc-4d2b-9be4-acc78dc1d7ef)
* 📂 **Evidencia:** [**Explicación de Modelo de Despliegue**](https://github.com/lesmesl/Proyecto-Final-Grupo-21/wiki/Diagrama-de-Despliegue-Proyecto-CCP)

## 🚀 **Funcionalidades Claves del Sistema**
🖥️** Aplicación Web**
* Registro de fabricantes y carga de productos (individual y masivo).
* Registro de vendedores y creación de planes de venta.
* Consulta de reportes e informes de los vendedores.
* Consulta y localización de productos en bodegas
* Generación de rutas de entrega 

📱 **Aplicación Móvil - Fuerza de Ventas**
* Consulta de clientes por parte de los vendedores
* Consulta de ruta de visita por fecha
* Registro de la visita de un cliente  
* Creación de un pedido en línea con consulta de inventario en tiempo real
* Procesamiento de video de la tienda del cliente y generación de recomendación de ubicación de productos y otros productos a ofrecer al tendero  
* Registro de pedidos en línea con stock en tiempo real.
* Algoritmo de recomendación de productos según ubicación y eventos.

📱 **Aplicación Móvil - Clientes**
* Registro de clientes.
* Creación de pedidos.
* Consulta de los estados de los pedidos.
* Registro de pedidos y pagos electrónicos.
* Rastreo en tiempo real de la entrega de productos.
* Consulta de las entregas programadas. 

## 📊 Requisitos de Calidad y Seguridad
El sistema deberá implementar tácticas que favorezcan los siguientes atributos:
* Seguridad: Control de acceso y detección de fraudes en tiempo real.
* Integración: APIs para conectar con otros sistemas de CCP.
* Confidencialidad: Encriptación de datos financieros y de clientes.
* Disponibilidad: Operación 24/7 con mínima latencia y 99.9% uptime garantizado.
* Escalabilidad: Soporte para crecimiento de usuarios y transacciones.
* Latencia: Consultas y actualizaciones en menos de 2 segundos.