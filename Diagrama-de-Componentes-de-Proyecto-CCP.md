# Diagrama de Componentes de Proyecto CCP

De acuerdo a la visión planteada, visión 
El diagrama de componentes del **Sistema Integrado de Gestión CCP** describe la estructura modular del sistema, organizando los componentes en **niveles funcionales** que garantizan **seguridad, escalabilidad y eficiencia operativa**. 

* **Diagrama de Componente**s
* ![Visión de arquitectura-Diagrama de Componentes](https://github.com/user-attachments/assets/6c0559de-2a8f-4b2b-8540-c01af9f6d5bf)
* [**Enlace**](https://github.com/user-attachments/assets/6c0559de-2a8f-4b2b-8540-c01af9f6d5bf) 
* [**PDF Vistas de Arquitectura**](https://github.com/user-attachments/files/18635571/MISW4501-ProyectoFinal-Grupo.21-Vistas.de.Arquitectura.-.Modelos.pdf) 

La arquitectura sigue un **modelo multicapa**, separando las responsabilidades en los siguientes niveles:
- **Nivel de Presentación**: Interfaces de usuario.
- **Nivel de Intermediación**: Seguridad y gestión de accesos.
- **Nivel de Negocio**: Procesos centrales del sistema.
- **Nivel de Persistencia**: Almacenamiento de datos.

Cada nivel está compuesto por **componentes desacoplados** que se comunican de manera estructurada para garantizar **modularidad y mantenibilidad**.

## **Niveles y Componentes**

### **Nivel de Presentación**
Este nivel proporciona la interfaz para la interacción con el sistema.

- **`ClienteMovil`** *(Mobile Client)*
  - Aplicación móvil utilizada por vendedores y clientes.
  - Permite la gestión de pedidos, consulta de inventarios y reportes.
  - Se comunica con la API para obtener información en tiempo real.

- **`ClienteWeb`** *(Web Client)*
  - Portal web utilizado por directores, proveedores y clientes.
  - Permite la gestión de compras, ventas y logística.

Ambos clientes están conectados a la **API**, que actúa como el punto de acceso centralizado para todos los servicios backend.

### **Nivel de Intermediación**
Este nivel gestiona la seguridad y la administración del tráfico de solicitudes.

- **`Firewall / WAF`**
  - Componente de seguridad que protege contra accesos no autorizados y ataques web.

- **`Gateway`**
  - Administra la comunicación entre la capa de presentación y el nivel de negocio.
  - Maneja balanceo de carga y control de acceso.

- **`Authorizator`**
  - Componente de autenticación y control de permisos.
  - Garantiza el acceso seguro a los diferentes servicios.

Este nivel filtra las solicitudes antes de que lleguen a la lógica del negocio, garantizando integridad y protección.

### **Nivel de Negocio**
Este nivel representa la lógica central del sistema y maneja los procesos principales.

- **`Productos`**
  - Gestiona el catálogo de productos, incluyendo descripciones y disponibilidad.

- **`Inventario`**
  - Controla el stock en tiempo real y su disponibilidad en bodegas.

- **`ServicioVentas`**
  - Procesa pedidos, aplica descuentos y maneja cotizaciones.

- **`ServicioPagos`**
  - Administra transacciones financieras e integra con sistemas de pago.

- **`VistaReportes`**
  - Genera reportes sobre ventas, inventarios y logística.

- **`ReportesConsolidado`**
  - Consolida la información transaccional para análisis estratégico.

- **`ServicioLogísticos`**
  - Gestiona el despacho de productos y la planificación de rutas.

- **`rastreo de órdenes`** *(Subsystem)*
  - Realiza seguimiento de pedidos y ubicación de envíos en tiempo real.

- **`Mapas`**
  - Muestra la ubicación de los transportes y planificación de entregas.

- **`streaming data location`**
  - Procesa datos de localización en **tiempo real** desde los vehículos de reparto.
  - Se integra con el módulo de rastreo de órdenes para trazabilidad.

- **`GPS Service`**
  - Sistema externo que proporciona datos de geolocalización en tiempo real.

Este nivel es el núcleo del sistema, asegurando que los procesos de ventas, logística y reportes operen de manera eficiente.


### **Nivel de Persistencia**
Este nivel almacena los datos del sistema y garantiza su disponibilidad.

- **`ProductosDB`**
  - Base de datos que almacena la información de los productos.

- **`InventarioDB`**
  - Controla los niveles de stock de cada bodega.

- **`ServicioVentasDB`**
  - Registra las transacciones de venta y órdenes de compra.

- **`ServicioPagosDB`**
  - Almacena información sobre pagos y facturación.

- **`ReportesDB`**
  - Guarda reportes históricos para análisis de datos.

- **`TimeSeriesData`**
  - Base de datos especializada en almacenamiento de datos en serie de tiempo.
  - Se utiliza para registrar eventos en tiempo real, como actualizaciones de ubicación.

Esta capa garantiza la **persistencia y seguridad** de la información utilizada en los niveles superiores.


* **Beneficios clave:**
  * Uso de firewall, gateway y autenticación centralizada.  
  * Implementación de *streaming data* para rastreo de pedidos.  
  * Se pueden agregar nuevos servicios sin afectar el rendimiento.  
  * Integración con servicios externos como GPS y pagos.  
  * Análisis de datos para toma de decisiones estratégicas.  
