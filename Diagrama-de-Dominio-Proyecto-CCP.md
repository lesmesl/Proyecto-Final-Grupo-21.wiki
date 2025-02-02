# Diagrama de Dominio Proyecto CCP 

Para los requerimientos de arquitectura del sistema, propuesto para CCP, se identifican las principales entidades y sus relaciones. El sistema cubre compra, almacenamiento, venta, logística y distribución de productos, asegurando un flujo de información preciso y optimizado.

* ![Visión de arquitectura-Modelo de dominio drawio (1)](https://github.com/user-attachments/assets/a905b2b1-c9f8-41f4-8eeb-cab2a72d3980)


Las áreas cubiertas incluyen:
* Gestión de Productos e Inventarios
* Gestión de Proveedores y Suministro
* Gestión de Pedidos y Ventas
* Gestión de Clientes
* Logística y Transporte
* Gestión de Transacciones

## Gestión de Productos e Inventarios
Este módulo gestiona los productos, su almacenamiento en bodegas y la disponibilidad en inventario.

### Producto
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
  * checkExpiration(Date): boolean → Verifica si el producto ha caducado.
* **Relaciones**
  * Un Producto puede estar en múltiples Inventarios (ProductoBodega). (Relación 1:N)
  * Un Producto está asociado a un único Proveedor. (Relación 1:1)
  * Un Producto puede estar en varias Órdenes (ProductoOrden). (Relación 1:N)
  * Un Producto puede formar parte de múltiples Suministros. (Relación 1:N con Suministro)

### Inventario (ProductoBodega)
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
* **Relaciones**
  * Cada Inventario pertenece a una Bodega. (Relación N:1 con Bodega)
  * Cada Inventario tiene un Producto asociado. (Relación 1:1 con Producto)
  * Cada Inventario puede provenir de un Suministro específico. (Relación 1:N con Suministro)

## Bodega
La Bodega almacena los productos antes de ser distribuidos a los clientes.

* **Atributos**
  * id (UUID): Identificador único de la bodega.
  * name (str): Nombre de la bodega.
  * address (str): Dirección física.
  * type (enum): Tipo de bodega (ej., perecederos, no perecederos).
  * capacity (string): Capacidad de almacenamiento.
* **Métodos**
  * getAvailableCapacity(): int → Obtiene la capacidad disponible.
  * addInventory(prod: Producto, qty: int, expDate?: Date): void → Agrega productos al inventario.
  * removeInventory(prod: Producto, qty: int): void → Retira productos del inventario.
* **Relaciones**
* Una Bodega puede contener múltiples Inventarios. (Relación 1:N con Inventario)
* Una Bodega puede estar asociada con múltiples Rutas de distribución. (Relación 1:N con Ruta)

## Gestión de Proveedores y Suministro
Este módulo gestiona los proveedores y el abastecimiento de productos.

### Suministro (ProductoProveedor)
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
* **Relaciones**
  * Cada Suministro se asocia a un único Proveedor. (Relación 1:1 con Proveedor)
  * Cada Suministro puede estar asociado a múltiples Inventarios. (Relación 1:N con Inventario)
  * Un Suministro puede estar asociado a varios Productos. (Relación 1:N con Producto)

### Proveedor
Registra a los fabricantes o distribuidores de los productos.

* **Atributos**
  * id (UUID)
  * name (string)
  * country (string)
  * telephone (string)
  * email (string)
* **Métodos**
  * create_purchase_order(suministroId): void
* **Relaciones**
  * Un Proveedor puede suministrar múltiples Productos. (Relación 1:N con Producto)
  * Un Proveedor puede gestionar múltiples Suministros. (Relación 1:N con Suministro)

## Gestión de Pedidos y Ventas
Este módulo gestiona las órdenes de compra y las ventas.

### Orden
Registra los pedidos realizados por los clientes.

* **Atributos**
  * id (UUID)
  * clientId (UUID)
  * sellerId (UUID)
  * dateOrder (datetime)
  * state (enumOrdenState) (Pendiente, EnProceso, Entregado)
  * total (float)
  * routeId (UUID)
  * deliverDate (timestamp)
  * scheduledDate (timestamp)
* **Métodos**
  * addProduct(prod: Producto, qty: int): void
  * removeProduct(prod: Producto): void
  * calculateTotal(): float
  * changeState(newState: enum): void
* **Relaciones**
  * Cada Orden es realizada por un Cliente. (Relación N:1 con Cliente)
  * Cada Orden es gestionada por un Vendedor. (Relación N:1 con Vendedor)
  * Cada Orden puede contener múltiples Productos. (Relación 1:N con ProductoOrden)
  * Cada Orden está asociada a una Ruta de entrega. (Relación 1:1 con Ruta)
  * Cada Orden puede estar asociada a una única Transacción. (Relación 1:1 con Transacción)

### ProductoOrden
Vincula un Producto con una Orden específica.

* **Atributos**
  * productId (UUID)
  * orderId (UUID)
  * quantity (int)
* **Métodos**
  * setQuantity(qty: int): void
* **Relaciones**
  * Cada ProductoOrden pertenece a una única Orden. (Relación N:1 con Orden)
  * Cada ProductoOrden está vinculado a un único Producto. (Relación N:1 con Producto)

### Vendedor
Entidad que representa a los comerciales o agentes de venta de CCP, responsables de la captación de clientes y la gestión de órdenes.

* **Atributos**
  * id (UUID) → Identificador único del vendedor.
  * name (string) → Nombre del vendedor.
  * zone (string) → Zona geográfica donde opera.
  * telephone (string) → Número de contacto del vendedor.
  * email (string) → Correo electrónico del vendedor.
  * clients (list<Cliente>) → Lista de clientes asignados.
* **Métodos**
  * assignClient(c: Cliente): void → Asigna un cliente al vendedor.
  * createOrder(o: Orden): void → Crea una orden de compra en nombre de un cliente.
  * generateReport(): void → Genera un informe de ventas con las órdenes gestionadas.
* **Relaciones:**
  * Un Vendedor puede gestionar múltiples Órdenes. (Relación 1:N con Orden)
  * Un Vendedor puede estar asignado a múltiples Clientes. (Relación 1:N con Cliente)

## Logística y Transporte
Gestiona la distribución y entrega de productos.

### Ruta
Planifica y optimiza las entregas.

* **Atributos**
  * id (UUID)
  * transportId (UUID)
  * stops (list<str>)
  * estado (Enum)
  * etd (datetime)

* **Métodos**
  * optimizeRoute(): void
  * trackTruck(): void

**Relaciones**
  * Una Ruta está asociada a un único Medio de Transporte. (Relación 1:1 con Medio Transporte)
  * Una Ruta está asociada a una Orden. (Relación 1:1 con Orden)
  * Una Ruta puede tener múltiples paradas. (Relación 1:N con ubicaciones en el trayecto)

### Medio Transporte
Representa los camiones que realizan los envíos.

* **Atributos**
  * id (UUID)
  * plate (string)
  * stops (list<string>)
  * capacidad (int)
* **Métodos**
  * assignDriver(d: Conductor): void
  * updateLocation(loc: string): void
* **Relaciones**
  * Cada Medio Transporte tiene un Conductor asignado. (Relación 1:1 con Conductor)
  * Cada Medio Transporte puede gestionar múltiples Rutas. (Relación 1:N con Ruta)

### Conductor
Encargado de la entrega de los productos.

* **Atributos**
  * id (UUID)
  * name (string)
  * telephone (string)
  * routeId (UUID)
* **Métodos**
  * startDelivery(r: Ruta): void
  * callDriver(): void
**Relaciones**
  * Un Conductor puede manejar un único Medio Transporte a la vez. (Relación 1:1 con Medio Transporte)
  * Un Conductor está asignado a una única Ruta por entrega. (Relación 1:1 con Ruta)

## Gestión de Clientes
El Cliente representa los negocios o establecimientos que compran productos a CCP. Pueden ser supermercados, autoservicios, tiendas de barrio u otras entidades comerciales.

* **Atributos**
  * id (UUID) → Identificador único del cliente.
  * name (string) → Nombre del cliente (puede ser el nombre del negocio).
  * type (enumTypeClient) → Tipo de cliente (Tienda, Mayorista, Autoservicio, Supermercado).
  * address (string) → Dirección donde se encuentra el cliente.
  * telephone (string) → Número de contacto.
  * email (string) → Correo electrónico registrado para notificaciones.
  * orders (list<Orden>) → Lista de órdenes de compra realizadas por el cliente.
* **Métodos**
  * placeOrder(o: Orden): void → Permite al cliente realizar un pedido.
  * updateContact(tel, em): void → Permite modificar el número de contacto y el correo electrónico.
* **Relaciones:**
  * Un Cliente puede realizar múltiples Órdenes. (Relación 1:N con Orden)
  * Un Cliente puede estar asignado a un único Vendedor. (Relación N:1 con Vendedor)
  * Un Cliente puede tener múltiples Transacciones asociadas. (Relación 1:N con Transacción)

## Gestión de Transacciones
Este módulo administra los pagos y transacciones financieras realizadas en el sistema.

### Transacción
La Transacción representa el pago de una orden de compra, procesando el monto y la forma de pago.

* **Atributos**
  * id (UUID) → Identificador único de la transacción.
  * monto (float) → Valor total de la transacción.
  * paymentMethod (enumPaymentMethod) → Método de pago (crédito, débito, efectivo).
  * estado (Enum) → Estado de la transacción (Pendiente, Procesado, Fallido).
  * cifrado (bool) → Indica si los datos financieros están cifrados.
  * fecha (datetime) → Fecha y hora en la que se realizó la transacción.
  * orderId (UUID) → Relación con la orden de compra asociada.
* **Métodos**
  * processPayment(): void → Ejecuta el pago de la transacción.
  * encryptData(): void → Cifra los datos financieros para seguridad.
  * generateSalesReport(): void → Genera un informe financiero.
* **Relaciones:**
  * Una Transacción está asociada a una Orden de compra.(Relación 1:1 con Orden)
  * Un Cliente puede tener múltiples Transacciones. (Relación 1:N con Cliente)




