# Documentación Técnica del Prototipo CCP

El **Proyecto CCP** es una solución tecnológica diseñada para optimizar la gestión de **compras, inventarios, ventas y logística** en una empresa de consumo masivo con presencia en múltiples países. La aplicación consta de **dos plataformas principales**:

- **Aplicación Web**: Para fabricantes, administradores, gerentes de ventas y gerente de logística.
- **Aplicación Móvil**: Para la fuerza de ventas y clientes finales.

## Arquitectura del Sistema
El sistema se diseñó utilizando Figma para diagramar el prototipo de la solución para visualizar la **arquitectura** propuesta para el desarrollo de la solución, que garantice la **disponibilidad, escalabilidad y desempeño del sistema**.

### 🔹 **Componentes Principales**
1. **Frontend Web**: Angular 
2. **Aplicación Móvil**: Ionic
3. **Backend**: FastAPI + PostgreSQL + AWS ECS.
4. **Sistema de Mensajería**: AWS SQS para comunicación entre microservicios.
5. **Base de Datos**:
   - **PostgreSQL (AWS RDS)**: Almacenamiento de datos estructurados.
   - **AWS Timestream**: Análisis de datos de series temporales.
6. **AWS Kinesis**: Procesamiento de Datos en Tiempo Real para captura de eventos GPS.
7. **Infraestructura y Seguridad**:
   - Despliegue en **AWS ECS** con escalado automático.
   - Autenticación segura con JWT.

## **Stack Tecnológico y Justificación**
| Tecnología | Uso |
|------------|-----|
| **FastAPI** | Backend API de alto rendimiento, asincrónico, con validación automática |
| **Angular** | Desarrollo del frontend web modular y escalable |
| **Ionic** | Aplicación móvil con compatibilidad para Android, iOS y PWA |
| **Playwright** | Pruebas automatizadas en frontend y backend |
| **AWS ECS** | Orquestación de contenedores para microservicios |
| **AWS SQS** | Sistema de mensajería asíncrona para eventos |
| **AWS Kinesis** | Procesamiento de datos en tiempo real (rastreo GPS y optimización logística) |
| **AWS RDS (PostgreSQL)** | Base de datos relacional con alta disponibilidad |
| **AWS Timestream** | Almacenamiento de eventos históricos y análisis de tendencias |
| **Locust** | Pruebas de carga y estrés para garantizar escalabilidad |
| **boto3** | Interacción con servicios AWS desde Python |
| **Geopy** | Geolocalización y generación de rutas |
| **Faker** | Simulación de datos para pruebas |

## **Funcionalidades del Prototipo**
El prototipo abarca múltiples funcionalidades para distintos perfiles de usuario:

### **Aplicación Web**
#### **1️⃣ Registro de Fabricantes y Carga de Productos**
- Permite a los fabricantes registrarse y cargar productos en la plataforma.
- Validación en tiempo real y confirmación por parte del administrador.
- Sincronización automática con los módulos de **inventario y compras**.

#### **2️⃣ Panel de Administración para Validación de Fabricantes**
- Permite a los administradores aprobar o rechazar registros de fabricantes.
- Garantiza que solo actores validados puedan operar en la plataforma.

#### **3️⃣ Creación y Gestión de Planes de Venta**
- Permite a los vendedores definir objetivos diarios/semanales y gestionar su agenda de visitas.
- Integrado con herramientas de geolocalización.

#### **4️⃣ Consulta de Reportes e Indicadores de Desempeño**
- Panel con métricas clave sobre ventas y clientes.
- Posibilidad de aplicar filtros y obtener reportes personalizados.

#### **5️⃣ Búsqueda y Localización de Productos en Bodegas**
- Permite consultar **ubicación y stock** en tiempo real.
- Optimización del despacho de productos según demanda y logística.

#### **6️⃣ Generación de Rutas de Entrega**
- Algoritmo basado en **geolocalización** para optimizar rutas de entrega.
- Mapas interactivos con seguimiento en tiempo real.

### **Aplicación Móvil**
#### **1️⃣ Consulta de Clientes y Rutas de Visita**
- Visualización de clientes asignados y rutas diarias.
- Uso de geolocalización para optimizar tiempos de recorrido.

#### **2️⃣ Registro de Actividades y Gestión de Pedidos**
- Permite registrar visitas y resultados en la app.
- Creación de pedidos con verificación de stock en tiempo real.

#### **3️⃣ Recepción de Recomendaciones de Productos Basadas en Ubicación**
- Algoritmo de recomendación que sugiere productos en función de la ubicación del vendedor y eventos locales.

#### **4️⃣ Procesamiento de Video para Análisis Comercial**
- Análisis de grabaciones en puntos de venta para mejorar la distribución de productos.
- Generación de recomendaciones automáticas con base en inteligencia artificial.

### **Aplicación Móvil – Clientes**
#### **1️⃣ Registro y Creación de Pedidos**
- Permite a los clientes registrarse y gestionar sus compras.
- Validación automática de stock antes de confirmar pedidos.

#### **2️⃣ Seguimiento de Pedidos y Pagos**
- Consulta del estado del pedido con actualizaciones en tiempo real.
- Notificaciones automáticas en cada etapa del proceso.

#### **3️⃣ Rastreo en Tiempo Real de Entregas**
- Muestra la **ubicación del repartidor** en un mapa interactivo.
- Actualización de la información cada 1 segundo.

#### **4️⃣ Programación de Entregas**
- Permite a los clientes consultar y modificar entregas programadas.
- Interfaz de calendario con notificaciones automáticas.

## **Atributos de Calidad**
El sistema fue diseñado con énfasis en los siguientes atributos de calidad:

### **Desempeño**
- Validación en menos de **2 segundos** en transacciones críticas.
- Consulta de stock y reportes en el menor tiempo posible de acuerdo a los requerimientos del negocio. 
- Uso de **FastAPI y AWS ECS** para optimizar latencia.

### **Disponibilidad**
- **99.9% uptime** garantizado con **infraestructura en la nube**.
- Redundancia en bases de datos y balanceo de carga entre servicios.

### **Seguridad**
- **Autenticación con JWT** y control de acceso por roles.

### **Escalabilidad**
- Arquitectura basada en **microservicios**.
- **Autoescalado en AWS ECS** para manejar carga variable.


El **prototipo del Proyecto CCP** ha sido diseñado para abordar los principales desafíos en **gestión de compras, inventarios, ventas y logística** en un entorno de consumo masivo. 

📌 **Referencias:**
- [Prototipo Web en Figma](https://www.figma.com/design/r7zBPdTeN6hkcnbRu9soCJ/Proyecto-CCP-Grupo-21?node-id=0-1)
- [Prototipo Móvil en Figma](https://www.figma.com/design/r7zBPdTeN6hkcnbRu9soCJ/Proyecto-CCP-Grupo-21?node-id=1-2)