# Diagrama de Contexto Proyecto CCP

Durante el desarrollo de arquitectura propuesta, se define el diagrama de contexto representando las **interacciones funcionales** del sistema con los actores clave y los sistemas externos involucrados, proporcionando una visión de alto nivel de la arquitectura del ecosistema tecnológico.

* Diagrama de Contexto
* ![Visión de arquitectura-Diagrama de contexto](https://github.com/user-attachments/assets/0e2d0964-acd1-4591-9b63-c0f0927a5839)
* [**Enlace:**](https://github.com/user-attachments/assets/bd7cabf3-8bdb-4c48-ad9d-27e6f96733d9)
* [**PDF Vistas de Arquitectura**](https://github.com/user-attachments/files/18635571/MISW4501-ProyectoFinal-Grupo.21-Vistas.de.Arquitectura.-.Modelos.pdf) 

## Actores Principales y su Interacción con el Sistema**
Los actores representados en el diagrama desempeñan un papel fundamental en el ecosistema de CCP, interactuando con el sistema para la ejecución de procesos estratégicos y operativos.

### **Clientes**
* **Rol:** Generadores de demanda y principales destinatarios de los servicios de compra y distribución.  
* **Interacciones con el sistema:** 
  - Registro y consulta de órdenes en tiempo real.  
  - Acceso a información detallada sobre el estado de los pedidos.  
  - Soporte para múltiples métodos de pago, incluyendo pagos electrónicos y contra entrega.  
  - Basadas en patrones de consumo, ubicación y eventos comerciales relevantes.  

### **Vendedores**
* **Rol:** Responsables de la gestión comercial, facilitando la relación entre CCP y sus clientes.  
* **Interacciones con el sistema:**   
  - Validación de inventario y confirmación inmediata de disponibilidad de productos.  
  - Priorización de clientes y planificación de desplazamientos eficientes mediante geolocalización.  
  - Evaluación de ventas, comportamiento del cliente y tendencias del mercado.  
  - Análisis de la disposición de productos, comportamiento de la competencia y eventos de alto impacto.  
  - Sugerencias de productos adicionales basadas en datos históricos y contexto comercial.  

### **Conductores**
* **Rol:** Ejecutores de la logística de distribución, responsables de la entrega eficiente y segura de productos.  
* **Interacciones con el sistema:**  
  - Considerando variables de tráfico y restricciones operativas.  
  - Validación digital del cumplimiento del servicio.  
  - Registro y procesamiento de transacciones en efectivo o electrónicas.  
  - Comunicación de problemas logísticos y ajustes en la planificación de entregas.  
  - Integración con el sistema de GPS para seguimiento continuo de las unidades de transporte.  

### **Directores (Compras, Ventas, Logística, TI)**
* **Rol:**  Responsables de la supervisión estratégica y la optimización operativa de la empresa.  
* **Interacciones con el sistema:**  
  - Acceso a reportes avanzados sobre ventas, inventario y logística.  
  - Definición de estrategias de compra y optimización del abastecimiento.  
  - Coordinación de envíos y control de almacenamiento.  
  - Validación de operaciones y mitigación de riesgos financieros y logísticos.  
  - Evaluación de tendencias y toma de decisiones estratégicas basadas en analítica de negocio.  

### **Proveedores**
* **Rol:** Suministradores de productos que garantizan el abastecimiento del inventario.  
* **Interacciones con el sistema:**   
  - Integración de información detallada sobre precios, tiempos de entrega y condiciones comerciales.  
  - Intercambio de datos con el módulo de optimización de compras.  
  - Validación de tiempos de entrega y estados de pedidos.  
  - Cumplimiento de regulaciones internacionales en cada país donde opera CCP.  

## **Sistemas Externos Integrados y su Funcionalidad**
El **Sistema Integrado de Gestión CCP** se interconecta con plataformas externas para garantizar una operación eficiente y alineada con las mejores prácticas tecnológicas.

### **Sistema de Pagos**
* **Funcionalidad:** Procesamiento seguro y eficiente de transacciones financieras.  
* **Interacción con el sistema:**   
  - Procesamiento de pagos electrónicos y transferencias bancarias.
  - Gestión de facturación.
  - Autenticación y prevención de fraudes financieros.
  - Manejo de pagos programados y contra entrega.

### **Sistema de GPS**
* **Funcionalidad:** Optimización de la logística de distribución mediante geolocalización en tiempo real.  
* **Interacción con el sistema:**  
  - Seguimiento de unidades de transporte y optimización de rutas. 
  - Planificación dinámica de entregas con actualización en tiempo real.

### **Plataforma de Mensajería**
* **Funcionalidad:** Comunicación en tiempo real entre los actores del sistema.  
* **Interacción con el sistema:**  
  - Notificaciones automatizadas de estados de pedidos y alertas de inventario.  
  - Comunicación directa entre vendedores, clientes y proveedores.
  - Canales de atención y soporte en tiempo real.
