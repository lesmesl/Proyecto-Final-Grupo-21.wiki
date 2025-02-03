# Diagrama de Despliegue Proyecto CCP 

De acuerdo a la visión de arquitectura propuesta, se desarrolla  un modelo de despliegue para el **Sistema Integrado de Gestión CCP** que proporciona una representación detallada de cómo los componentes están distribuidos e interconectados dentro de la infraestructura. Este enfoque asegura **seguridad, escalabilidad y eficiencia operativa**, aspectos críticos para una empresa de distribución de productos de consumo masivo con presencia internacional.

* **Diagrama de Despliegue **
* ![Visión de arquitectura-Modelo de despliegue](https://github.com/user-attachments/assets/3378fac5-2ccf-4205-8a09-c3ddd35eec9f)
* [**Enlace**](https://github.com/user-attachments/assets/3378fac5-2ccf-4205-8a09-c3ddd35eec9f)
* [**PDF Vistas de Arquitectura**](https://github.com/user-attachments/files/18635571/MISW4501-ProyectoFinal-Grupo.21-Vistas.de.Arquitectura.-.Modelos.pdf) 

### **Servicios de Instancias Frontend**
Las interfaces de usuario se gestionan mediante **servicios frontend** que permiten a los actores interactuar con el sistema.

- **`Cliente móvil`**
  - Proporciona una interfaz accesible para vendedores y clientes en movimiento.
  - Habilita la creación y gestión de pedidos, así como la consulta de inventarios.
  - Comunicación vía **TCP/IP** con el **Gateway** para garantizar conexión segura.

- **`Cliente web`**
  - Diseñado para acceso desde navegadores por parte de directores, proveedores y clientes.
  - Facilita operaciones como la gestión de compras, ventas y reportes.
  - Conexión segura mediante **TCP/IP** al **Gateway**.

Ambos clientes dependen del **Gateway** para el acceso controlado y seguro a los servicios backend, asegurando un flujo de información confiable.

### **Servicio de Seguridad, Redirección y Autoescalado**
Este componente es fundamental para mantener la **integridad y protección** del sistema.

- **`Firewall / WAF`**
  - Proporciona defensa contra amenazas externas como ataques DDoS y accesos no autorizados.
  - Asegura que solo el tráfico legítimo alcance el sistema.

- **`Authorizator`**
  - Gestiona autenticación y autorización, estableciendo políticas de acceso basadas en roles.
  - Protege los recursos críticos y restringe el acceso no autorizado.

- **`Gateway`**
  - Actúa como el **punto central de entrada**, dirigiendo el tráfico a los servicios backend adecuados.
  - Utiliza **HTTPS con tokens JSON** para la transmisión segura de datos.
  - Facilita el **balanceo de carga** y el **autoescalado**, manteniendo la disponibilidad y optimizando el rendimiento bajo alta demanda.

Este bloque garantiza que todas las comunicaciones sean **seguras, eficientes y escalables**, protegiendo tanto los datos como los servicios internos.

### **Grupo de Instancias Backend**
El backend es el **corazón de la lógica de negocio**, gestionando transacciones y operaciones críticas.

- **`Productos`**
  - Administra el catálogo de productos, incluyendo descripciones, precios y disponibilidad.

- **`Inventario`**
  - Controla el stock en tiempo real, facilitando una gestión eficiente de recursos.

- **`ServicioPagos`**
  - Procesa transacciones financieras y gestiona la integración con plataformas de pago.

- **`ServicioVentas`**
  - Coordina el proceso de ventas, desde la creación de pedidos hasta su finalización.

- **`VistaReportes`**
  - Genera reportes operacionales y estratégicos para monitoreo y análisis.

- **`ReportesConsolidado`**
  - Consolida datos transaccionales para análisis de alto nivel.

- **`ServicioLogística`**
  - Optimiza las rutas de entrega y coordina la distribución de productos.

- **`Mapas`**
  - Visualiza rutas y ubicaciones de entregas en tiempo real.

- **`streaming data location`**
  - Procesa información de localización en **tiempo real**, integrándose con servicios de GPS.

- **`GPS Service`**
  - Servicio externo que proporciona datos precisos de geolocalización para seguimiento en tiempo real.

Cada servicio backend está diseñado para comunicarse de manera eficiente utilizando **HTTPS y JSON TOKEN**, asegurando que los datos se transmitan de forma **segura y encriptada**.


### **Servicios de Base de Datos**
Las bases de datos gestionan y almacenan toda la información crítica del sistema.

- **`InventarioDB`**
  - Registra y controla el inventario disponible.

- **`ServicioVentasDB`**
  - Almacena registros de ventas y pedidos.

- **`ServicioPagosDB`**
  - Maneja información de pagos, incluyendo facturación y reconciliación.

- **`ProductosDB`**
  - Contiene los datos detallados del catálogo de productos.

- **`TimeSeriesData`**
  - Especializada en datos históricos y en tiempo real, ideal para monitoreo y análisis de tendencias.

- **`ReportesDB`**
  - Almacena reportes generados para auditoría y toma de decisiones estratégicas.

Estas bases de datos permiten **acceso rápido** y **consulta eficiente**, fundamentales para la **continuidad del negocio**.

### **Servicio de Mensajería**
El sistema utiliza un servicio de mensajería asíncrona para **coordinar operaciones y distribuir eventos**.

- **`ColaMensajes`**
  - Gestiona la comunicación asíncrona entre componentes.
  - Utiliza el patrón **Producer/Consumer**, permitiendo alta disponibilidad y procesamiento en paralelo.
  - Asegura el **desacoplamiento** entre servicios, mejorando la resiliencia del sistema.

Este componente es esencial para manejar **picos de carga** y asegurar que las operaciones no se vean afectadas por **cuellos de botella**.


El despliegue del **Sistema Integrado de Gestión CCP** está optimizado para **resiliencia, seguridad y eficiencia operacional**. La arquitectura distribuida y modular permite **adaptarse rápidamente** a las necesidades cambiantes del negocio.

**Beneficios Principales:**
- **Seguridad Robusta:** Protección avanzada con Firewall, WAF y Authorizator.
- **Alto Rendimiento y Escalabilidad:** Autoescalado dinámico y balanceo de carga.
- **Procesamiento en Tiempo Real:** Integración con GPS y almacenamiento de datos en serie de tiempo.
- **Eficiencia Operacional:** Mensajería asíncrona para coordinar operaciones sin interrupciones.
- **Interoperabilidad:** Comunicación segura y efectiva con servicios externos críticos.
