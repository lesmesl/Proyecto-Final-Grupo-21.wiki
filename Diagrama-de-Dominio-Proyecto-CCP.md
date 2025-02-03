# Diagrama de Dominio Proyecto CCP 

Para los requerimientos de arquitectura del sistema, propuesto para CCP, se identifican las principales entidades y sus relaciones. El sistema cubre compra, almacenamiento, venta, logística y distribución de productos, asegurando un flujo de información preciso y optimizado.

* Diagrama de Dominio 
* ![Visión de arquitectura-Modelo de dominio](https://github.com/user-attachments/assets/bb97264e-bfd4-4718-a1c3-3386c303aed4)
* [**Enlace**](https://github.com/user-attachments/assets/2b3e3263-4fa2-437a-a87d-a19cbfe90a32)
* [**PDF Vistas de Arquitectura**](https://github.com/user-attachments/files/18635571/MISW4501-ProyectoFinal-Grupo.21-Vistas.de.Arquitectura.-.Modelos.pdf) 


## Clase: Producto
El Producto es la entidad central que representa los artículos que CCP comercializa y almacena.

* **Atributos**
  * id (UUID): Identificador único del producto.
  * name (str): Nombre del producto.
  * description (str): Descripción detallada del producto.
  * price (float): Precio unitario del producto.
  * category (str): Categoría del producto (ej., alimentos, aseo, licores).
  * weight (float): Peso del producto en kilogramos.
  * usefulLife (int): Vida útil del producto en días.
  * EAN (str): Código de barras estándar.
  * providerId (UUID): Relación con el proveedor del producto.
  * currency (str): Moneda en la que se comercializa el producto.
  * tax (float): Impuesto aplicado al producto.
* **Métodos**
  * getPrice(): float → Obtiene el precio del producto.
  * setPrice(float): void → Modifica el precio del producto.
  * checkExpiration(Date): boolean → Verifica si el producto ha caducado con base en la usefulLife o la fecha de vencimiento almacenada en el inventario.
  * calculateTaxedPrice(): Float → Retorna el price + tax (aplica la lógica de impuestos).
  * generatePurchaseRecommendation(historicalData: List<...>): Int → Opcional. Calcula una recomendación de cuántas unidades adquirir (según ARQ-001 y ARQ-002, puede ayudar a la optimización de compras).
* **Relaciones**
  * 1:1 con Proveedor (un Producto está asociado a un único Proveedor).
  * 1:N con ProductoBodega (múltiples registros de inventario para distintas bodegas).
  * 1:N con ProductoOrden (un Producto puede estar en múltiples Órdenes).
  * 1:N con Suministro (un Producto puede formar parte de múltiples suministros).


## Clase: Inventario(ProductoBodega)
El Inventario representa los productos almacenados en cada bodega, asegurando el control de stock y vencimientos.

* **Atributos**
  * productId (UUID): Relación con el producto almacenado.
  * bodegaId (UUID): Relación con la bodega que almacena el producto.
  * quantity (int): Cantidad de unidades disponibles en la bodega.
  * expirationDate (Date): Fecha de caducidad del producto.
  * suministroId (UUID): Relación con la orden de suministro que originó el inventario.
* **Métodos**
  * updateQuantity(newQty: int): void → Actualiza la cantidad de unidades.
  * updateExpiration(newDate: Date): void → Modifica la fecha de vencimiento.
  * stock(quantity, expirationDate): void → Agrega nuevas unidades con su fecha de expiración.
  * generateReport(): void → Genera un informe detallado sobre el inventario.
  * isAvailable(qtyRequested: Int): Boolean → Verifica si hay stock suficiente para atender un pedido.
  * reserveStock(qty: Int): void → Reserva stock, útil para evitar conflictos al momento de armar pedidos (cumple parte del objetivo de “actualización en tiempo real” de ARQ-002).
* **Relaciones**
  * N:1 con Bodega (cada registro de inventario pertenece a una bodega).
  * 1:1 con Producto (refiere al mismo producto con distinto stock por bodega).
  * N:1 con Suministro (un suministro puede alimentar varios inventarios en distintas bodegas).

## Clase: Bodega
La Bodega almacena los productos antes de ser distribuidos a los clientes.

* **Atributos**
  * id (UUID): Identificador único de la bodega.
  * name (str): Nombre de la bodega.
  * address (str): Dirección física.
  * type (enum): Tipo de bodega (ej., perecederos, no perecederos).
  * capacity (string): Capacidad de almacenamiento.
* **Métodos**
  * getAvailableCapacity(): Int → Retorna cuántas unidades o volumen queda disponible (puede restar la suma
  * de quantity de Inventario ).
  * addInventory(prod: Producto, qty: Int, expDate: Date): void
  * removeInventory(prod: Producto, qty: Int): void
  * checkOverCapacity(): Boolean → Verifica si se superó la capacidad de la bodega.
* **Relaciones**
  * 1:N con Inventario .
  * 1:N con Ruta (las Rutas pueden originarse o pasar por múltiples bodegas para recoger producto).

## Clase: Suministro (ProductoProveedor)
Representa la adquisición de productos a los proveedores.

* **Atributos**
  * productId (UUID): Relación con el producto adquirido.
  * proveedorId (UUID): Relación con el proveedor del producto.
  * precio (float): Precio de compra del producto.
  * suministroId (UUID): Identificador único del suministro.
  * lote (string): Código del lote del producto.
  * cantidad (int): Cantidad de productos adquiridos.
  * deliverDate (timestamp): Fecha de entrega del suministro.
* **Métodos**
  * calculateTotal(): float → Calcula el total del suministro.
  * calculateTaxes(): float → Calcula los impuestos aplicables.
  * generateSuministroReport(): void → Genera un reporte de la orden de suministro (cantidades, fechas, impuestos, etc.).
  * applyOptimizationRules(): void → Opcional. Aplica alguna lógica de optimización de compra según proyecciones (puede vincularse con ARQ-001: “cantidades óptimas de compra”).
* **Relaciones**
  * 1:1 con Proveedor (un suministro se gestiona con un Proveedor específico).
  * 1:N con Inventario (un mismo Suministro puede alimentar múltiples bodegas).
  * 1:N con Producto (puede contener varios productos si se modela más “multi-producto”, o 1:1 si es un Suministro para un producto puntual).

## Clase: Proveedor
Registra a los fabricantes o distribuidores de los productos.

* **Atributos**
  * id (UUID)
  * name (string)
  * country (string)
  * telephone (string)
  * email (string)
* **Métodos**
  * createPurchaseOrder(suministroId: UUID): void → Genera la orden de compra hacia el proveedor.
  * validateLegalConditions(country: String): Boolean → Verifica condiciones legales/tributarias específicas por país (de acuerdo con la épica de compras internacionales).
  * negotiateContract(…): void → Opcional. Representa la negociación de condiciones de compra (volúmenes, descuentos, etc.).
* **Relaciones**
  * 1:N con Producto (un proveedor puede proveer varios productos).
  * 1:N con Suministro (varios suministros a lo largo del tiempo).

## Clase: Orden
Registra los pedidos realizados por los clientes.

* **Atributos**
  * id (UUID)
  * clientId (UUID)
  * sellerId (UUID)
  * dateOrder (datetime)
  * state (enumOrdenState) (PENDIENTE, EN_PROCESO, CANCELADO)
  * total (float)
  * routeId (UUID)
  * deliverDate (timestamp)
  * scheduledDate (timestamp)
* **Métodos**
  * addProduct(prod: Producto, qty: Int): void
  * removeProduct(prod: Producto): void
  * calculateTotal(): Float → Recalcula el total con base en los productos (ProductoOrden).
  * changeState(newState: EnumOrdenState): void
  * reserveInventory(): void → Importante. Llama a los Inventarios correspondientes para reservar stock en tiempo real (coherente con ARQ-002).
  * assignRoute(r: Ruta): void → Asigna la ruta de entrega cuando la orden está aprobada y se conocen las bodegas de origen.
* **Relaciones**
  * N:1 con Cliente (cada orden pertenece a un cliente).
  * N:1 con Vendedor (un vendedor maneja varias órdenes).
  * 1:N con ProductoOrden (detalle de productos de la orden).
  * 1:1 con Ruta (cada orden tendrá su ruta de entrega).
  * 1:1 con Transaccion (cada orden generará una transacción de pago).

## Clase: ProductoOrden
Vincula un Producto con una Orden específica.

* **Atributos**
  * productId (UUID)
  * orderId (UUID)
  * quantity (int)
* **Métodos**
  * setQuantity(qty: Int): void
  * getSubtotal(): Float → Devuelve el subtotal para esta línea (producto * cantidad).
  * checkStockAvailability(): Boolean → Valida si hay stock suficiente (puede invocar lógicas de Inventario).
* **Relaciones**
  * N:1 con Orden. Cada ProductoOrden pertenece a una única Orden. 
  * N:1 con Producto. Cada ProductoOrden está vinculado a un único Producto. 

## Clase: Vendedor
Entidad que representa a los comerciales o agentes de venta de CCP, responsables de la captación de clientes y la gestión de órdenes.

* **Atributos**
  * id (UUID) → Identificador único del vendedor.
  * name (string) → Nombre del vendedor.
  * zone (string) → Zona geográfica donde opera.
  * telephone (string) → Número de contacto del vendedor.
  * email (string) → Correo electrónico del vendedor.
  * clients (list<Cliente>) → Lista de clientes asignados.
* **Métodos**
  * assignClient(c: Cliente): void
  * createOrder(o: Orden): void
  * generateReport(): void → Genera un informe de ventas.
  * checkRealTimeInventory(prod: Producto): Int → Opcional. Consulta disponibilidad en Inventario (cumple la idea de saber stock antes de cerrar el pedido, ARQ-002).
* **Relaciones:**
  * 1:N con Orden (varias órdenes manejadas por un vendedor).
  * 1:N con Cliente (varios clientes asignados).

## Clase: Ruta
Planifica y optimiza las entregas.

* **Atributos**
  * id (UUID)
  * transportId (UUID)
  * stops (list<str>)(o una clase/entidad para representar paradas con lat/long).
  * estado (Enum)(PLANIFICADA, EN_CURSO, FINALIZADA, etc.)
  * etd (datetime)(hora estimada de salida)
* **Métodos**
  * optimizeRoute(): void → Aplica un algoritmo de optimización de rutas (ARQ-003: <5 segundos).
  * trackTruck(): void → Devuelve posición actual del camión (vía GPS).
  * calculateETA(): DateTime → Calcula la hora estimada de llegada.
  * updateStop(stop: String): void → Registra la llegada/salida en cada parada
* **Relaciones**
  * 1:1 con MedioTransporte (un camión/vehículo asignado).
  * 1:1 con Orden (una ruta específica para la orden, aunque en la práctica podría ser 1:N si un solo camión lleva varias órdenes).
  * 1:N con “Parada” (si se modela cada “stop” como una entidad detallada con lat/long).

## Clase: Medio Transporte
Representa los camiones que realizan los envíos.

* **Atributos**
  * id (UUID)
  * plate (string)
  * stops (list<string>)(puede duplicar lo de la Ruta , pero a veces se maneja en la clase Ruta)
  * capacidad (int)
* **Métodos**
  * assignDriver(d: Conductor): void
  * updateLocation(location: String): void → Permite reportar la ubicación en tiempo real (ARQ-005).
  * checkCapacityAvailability(qty: Int): Boolean → Verifica si el camión soporta esa cantidad de producto
* **Relaciones**
  * 1:1 con Conductor. Cada Medio Transporte tiene un Conductor asignado
  * 1:N con Ruta (un medio de transporte puede cubrir varias rutas en diferentes momentos).

## Clase: Conductor
Encargado de la entrega de los productos.

* **Atributos**
  * id (UUID)
  * name (string)
  * telephone (string)
  * routeId (UUID)
* **Métodos**
  * startDelivery(r: Ruta): void
  * callDriver(): void → Para notificar al conductor de algún evento.
  * reportIncident(description: String): void → Opcional. Notifica siniestros o problemas.
* **Relaciones**
  * 1:1 con MedioTransporte (el conductor asignado).
  * 1:1 con Ruta (una ruta en ejecución).


## Clase: Cliente
El Cliente representa los negocios o establecimientos que compran productos a CCP. Pueden ser supermercados, autoservicios, tiendas de barrio u otras entidades comerciales.

* **Atributos**
  * id (UUID) → Identificador único del cliente.
  * name (string) → Nombre del cliente (puede ser el nombre del negocio).
  * type (enumTypeClient) → Tipo de cliente (TIENDA, MAYORISTA, AUTOSERVICIO, SUPERMERCADO, etc.)
  * address (string) → Dirección donde se encuentra el cliente.
  * telephone (string) → Número de contacto.
  * email (string) → Correo electrónico registrado para notificaciones.
  * orders (list<Orden>) → Lista de órdenes de compra realizadas por el cliente.
* **Métodos**
  * placeOrder(o: Orden): void → Permite al cliente realizar un pedido.
  * updateContact(tel, em): void → Permite modificar el número de contacto y el correo electrónico.
  * checkOrderStatus(orderId: UUID): EnumOrdenState → Consulta estado de la orden.
* **Relaciones:**
  * 1:N con Orden .
  * N:1 con Vendedor (un cliente puede estar asignado a un vendedor).
  * 1:N con Transaccion (un cliente puede generar varias transacciones).

## Clase: Transacción
La Transacción representa el pago de una orden de compra, procesando el monto y la forma de pago.

* **Atributos**
  * id (UUID) → Identificador único de la transacción.
  * monto (float) → Valor total de la transacción.
  * paymentMethod (enumPaymentMethod) → Método de pago (CREDITO, DEBITO, EFECTIVO, etc.).
  * estado (Enum) → Estado de la transacción (PENDIENTE, PROCESADO, FALLIDO).
  * cifrado (bool) → Indica si se aplica cifrado de extremo a extremo.
  * fecha (datetime) → Fecha y hora en la que se realizó la transacción.
  * orderId (UUID) → Relación con la orden de compra asociada.
* **Métodos**
  * processPayment(): void → Ejecuta la lógica de cobro.
  * encryptData(): void → Asegura cifrado de datos (ARQ-006).
  * detectSuspiciousOperation(): Boolean → Opcional. Aplica reglas de detección de fraude para <2 segundos (ARQ-006).
  * generateReport(): void → Genera un informe financiero (ARQ-007).
* **Relaciones:**
  * 1:1 con Orden (cada orden tiene una transacción asociada).
  * N:1 con Cliente (un cliente puede tener muchas transacciones).





