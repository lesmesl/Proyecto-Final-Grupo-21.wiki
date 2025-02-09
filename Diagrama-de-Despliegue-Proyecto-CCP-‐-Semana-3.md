# Diagrama de Despliegue Proyecto CCP - Semana 3

## **Visión de Arquitectura**

De acuerdo con retroalimentaciones recibida se procede a la actualización del diagrama o modelo de despliegue propuesto, para El **Sistema Integrado de Gestión CCP**,  para garantizar **operatividad**. 

El modelo de despliegue posterior a los cambios, refleja cómo los componentes están distribuidos e interconectados dentro de la infraestructura basada en servicios en la nube, asegurando una operación confiable y de alto rendimiento.

## **Diagrama de Despliegue**

* ![Visión de arquitectura - Modelo de despliegue](https://github.com/user-attachments/assets/34ec9458-8c6b-4a8d-9473-34d8ca15a3ee)

* [**Enlace**](https://github.com/user-attachments/assets/34ec9458-8c6b-4a8d-9473-34d8ca15a3ee)

* [**PDF Vistas de Arquitectura**](https://github.com/user-attachments/files/18726614/MISW4501-Proyecto.Final.Grupo.21-.Vista.Diagramas.Actualizados.Semana.3.pdf)

## **Servicios de Instancias Frontend**

Las interfaces de usuario permiten a los actores interactuar con el sistema de manera óptima a través de diversas plataformas:

### **Mobile Client (AWS Web Hosting)**
- Diseñado para vendedores y clientes que requieren movilidad.
- Permite la **gestión de pedidos y consulta de inventarios**.
- Comunicación segura mediante **TCP/IP** con el **Gateway**.

### **Web Client (Android Build)**
- Utilizado por directores, proveedores y clientes.
- Facilita la gestión de compras, ventas y reportes.
- Comunicación segura mediante **TCP/IP** con el **Gateway**.

Ambos clientes dependen del **Gateway** para garantizar el acceso seguro a los servicios backend.


## **Servicio de Seguridad, Redirección y Autoescalado**

### **Authorizator**
- Gestiona autenticación y autorización con **políticas de acceso basadas en roles**.
- Protege recursos críticos y restringe accesos no autorizados.

### **Gateway**
- **Punto central de entrada** del sistema.
- Dirige el tráfico a los servicios backend adecuados.
- Utiliza **HTTPS con JSON Tokens** para la transmisión segura de datos.
- Administra **balanceo de carga** y **autoescalado**.



## **Grupo de Instancias Backend (AWS ECS)**

Los servicios backend implementan la lógica de negocio distribuida a través de múltiples microservicios:

### **Servicios Principales**

#### **Products**
- Administra el **catálogo de productos**.
- Gestiona **descripciones, precios y disponibilidad**.

#### **Inventory**
- Controla el **stock en tiempo real**.
- Facilita la gestión eficiente de recursos.

#### **Payments Service**
- Procesa **transacciones financieras** e integra plataformas de pago.

#### **Sales Service**
- Maneja **pedidos y ventas**.
- Coordina el **ciclo de vida de una venta** desde su creación hasta la entrega.

#### **Reports view**
- Genera **reportes operacionales y estratégicos** para análisis de datos.

#### **Consolidated Reports**
- Consolida **datos transaccionales** para reportes de alto nivel.

#### **Logístics Service**
- Optimiza **rutas de entrega** y coordina la distribución de productos.

#### **Maps**
- Visualiza **rutas y ubicaciones** de entregas en tiempo real.

#### **Country y Taxes**
- Administra **información fiscal y geográfica**.


## **Servicios de Bases de Datos (AWS RDS)**

La información crítica se almacena en bases de datos especializadas:

- **Warehouse**: Almacena **productos y abastecimientos**.
- **Ventas (SalesServiceDB)**: Registros de **ventas y pedidos**.
- **Pagos (PaymentsServiceDB)**: **Transacciones financieras** y facturación.
- **Productos (ProductsDB)**: Datos detallados de **productos y stock**.
- **Tiempos (TimeSeriesData)**: **Eventos históricos y en tiempo real**.
- **Reportes (ReportsDB)**: Almacena **información para auditoría y análisis**.
- **Impuestos (TaxesDB)**: Gestión de **tributos y tasas fiscales**.
- **Países (CountryDB)**: Datos de **geolocalización y segmentación territorial**.

## **Servicio de Mensajería (AWS SQS)**

El sistema implementa comunicación asíncrona para mejorar la eficiencia operativa:

### **Message Queue**
- Implementa el patrón **Producer-Consumer**.
- Facilita la comunicación entre **microservicios backend**.
- **Desacopla los servicios**, asegurando resiliencia y escalabilidad.


## **Procesamiento de Datos en Tiempo Real**

### **AWS Timestream**
- Base de datos especializada en **series temporales**.
- Permite **monitoreo en tiempo real** y análisis de tendencias.

### **AWS Kinesis**
- Plataforma de **procesamiento de datos en streaming**.
- Integración con **dispositivos IoT y servicios de geolocalización**.

### **Servicio GPS (Independent Device)**
- Servicio externo para **seguimiento en tiempo real**.
- Se integra con **Kinesis y Timestream** para trazabilidad de envíos y logística.


