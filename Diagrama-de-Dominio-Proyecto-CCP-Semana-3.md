# Diagrama de Dominio Proyecto CCP Semana 3 

De acuerdo al detalle realizado para los cumplimientos de los requerimientos del proyecto CCP se actualiza el diseño de dominio, este diagrama nos permite integrar y definir las principales entidades y relaciones del sistema **CCP**, que gestionando la compra, almacenamiento, venta, logística y distribución de productos.  
Se modelan y actualizan los elementos clave del negocio, incluyendo productos, inventarios, órdenes, impuestos, proveedores, clientes y vendedores, además de la gestión de envíos y pagos.


## Visión General del Modelo de Dominio

* ![Visión de arquitectura-Modelo de dominio](https://github.com/user-attachments/assets/d3df4ae3-33ae-44f0-bb67-533c71c04240)
* [**Enlace al diagrama**](https://github.com/user-attachments/assets/d3df4ae3-33ae-44f0-bb67-533c71c04240)  
* [**PDF - Vistas de Arquitectura Actualizada Semana 3**](https://github.com/user-attachments/files/18726648/MISW4501-Proyecto.Final.Grupo.21-.Vista.Diagramas.Actualizados.Semana.3.pdf)

## Entidades del Dominio

## **Clase: Country**
Define los países en los que opera el sistema.

### **Atributos**
- `id (UUID)`: Identificador único del país.
- `name (string)`: Nombre del país.
- `currency (string)`: Moneda utilizada.
- `phoneCode (string)`: Código telefónico internacional.

### **Relaciones**
- **1:N con Warehouse** → Un país puede tener múltiples bodegas.



## **Clase: Warehouse**
Representa un centro de almacenamiento de productos.

### **Atributos**
- `id (UUID)`: Identificador único de la bodega.
- `name (string)`: Nombre de la bodega.
- `address (string)`: Ubicación física.
- `type (string)`: Clasificación de la bodega (ej. perecederos, no perecederos).
- `capacity (string)`: Capacidad máxima de almacenamiento.
- `countryId (UUID)`: Relación con el país donde se encuentra.

### **Métodos**
- `getAvailableCapacity(): int` → Calcula la capacidad disponible.
- `addInventory(Product, int, Date): void` → Añade productos al inventario.
- `removeInventory(Product, int): void` → Reduce stock en la bodega.
- `checkOverCapacity(): Boolean` → Verifica si se ha superado la capacidad.
- `findProduct(String): Product` → Busca un producto por nombre.
- `checkStock(String): Integer` → Consulta la cantidad disponible.

### **Relaciones**
- **1:N con Inventory** → Una bodega puede tener múltiples registros de inventario.
- **1:N con Route** → Una bodega puede estar en varias rutas de distribución.


## **Clase: Inventory (ProductWarehouse)**
Registra el stock de productos en cada bodega.

### **Atributos**
- `productId (UUID)`: Identificador del producto.
- `bodegaId (UUID)`: Identificador de la bodega.
- `quantity (int)`: Cantidad disponible.
- `expirationDate (Date)`: Fecha de caducidad.
- `suministroId (UUID)`: Relación con la orden de suministro.

### **Métodos**
- `updateQuantity(int): void` → Modifica la cantidad disponible.
- `updateExpiration(Date): void` → Cambia la fecha de vencimiento.
- `generateReport(): void` → Crea un informe de stock.
- `isAvailableStock(int): Boolean` → Verifica si hay suficiente stock.
- `reserveStock(int): void` → Reserva unidades del inventario.

### **Relaciones**
- **N:1 con Warehouse** → Cada inventario pertenece a una bodega.
- **N:1 con Product** → Cada inventario está asociado a un producto.

## 🛒 **Clase: Product**
Define los productos administrados en el sistema.

### **Atributos**
- `id (UUID)`: Identificador único.
- `name (string)`: Nombre del producto.
- `description (string)`: Descripción detallada.
- `price (float)`: Precio unitario.
- `category (string)`: Categoría del producto.
- `weight (float)`: Peso en kg.
- `usefulLife (int)`: Vida útil en días.
- `EAN (string)`: Código de barras.
- `providerId (UUID)`: Relación con el proveedor.
- `currency (string)`: Moneda del producto.
- `stock (int)`: Cantidad disponible.
- `deliveryTime (int)`: Tiempo estimado de entrega.
- `expirationDate (Date)`: Fecha de caducidad.
- `shipping (string)`: Información de envío.
- `images (List<String>)`: Lista de imágenes.
- `storageConditions (string)`: Condiciones de almacenamiento.

### **Métodos**
- `setPrice(float): void` → Define el precio del producto.
- `checkExpiration(Date): boolean` → Verifica si ha caducado.
- `calculateTaxedPrice(): Float` → Calcula el precio con impuestos.
- `updateProductDetails(): void` → Modifica datos del producto.
- `validateImage(): Boolean` → Valida imágenes del producto.

### **Relaciones**
- **1:1 con Provider** → Un producto tiene un proveedor asociado.
- **1:N con Inventory** → Puede estar en múltiples inventarios.
- **1:N con Order** → Un producto puede formar parte de múltiples órdenes.



## **Clase: Order**
Registra los pedidos realizados por los clientes.

### **Atributos**
- `id (UUID)`: Identificador único.
- `clientId (UUID)`: Cliente que realizó el pedido.
- `sellerId (UUID)`: Vendedor asignado.
- `dateOrder (datetime)`: Fecha del pedido.
- `state (enumOrderState)`: Estado (Pending, InProgress, Delivered).
- `total (float)`: Total de la orden.
- `routeId (UUID)`: Relación con la ruta de entrega.
- `deliverDate (timestamp)`: Fecha programada de entrega.

### **Métodos**
- `addProduct(Product, int): void`
- `removeProduct(Product): void`
- `calculateTotal(): Float`
- `reserveInventory(): void`
- `assignRoute(Route): void`

### **Relaciones**
- **N:1 con Client** → Cada orden pertenece a un cliente.
- **N:1 con Seller** → Cada orden tiene un vendedor asignado.
- **1:N con ProductOrder** → Relación con productos de la orden.

## **Clase: Transaction**
Registra los pagos de los pedidos.

### **Atributos**
- `id (UUID)`: Identificador de la transacción.
- `amount (float)`: Monto total.
- `paymentMethod (EnumPaymentMethod)`: Forma de pago (Credit, Debit, Cash).
- `status (Enum)`: Estado de la transacción.
- `date (datetime)`: Fecha y hora del pago.
- `orderId (UUID)`: Pedido asociado.

### **Métodos**
- `processPayment(): void`
- `detectSuspiciousOperation(): Boolean`
- `generateReport(): void`

### **Relaciones**
- **1:1 con Order** → Cada pedido genera una transacción.

