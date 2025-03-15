# 🛒 Vista: Panel Principal del Vendedor 👤  

## 📸 1️⃣ Captura de pantalla de la vista  

<img width="199" alt="image" src="https://github.com/user-attachments/assets/8829fabe-bbd2-40d5-abc9-26cd11a9cc7c" />

---

## ⚙️ 2️⃣ Descripción de la Funcionalidad  
Esta vista corresponde al **panel principal** que los vendedores ven al iniciar sesión en la aplicación. Desde aquí pueden acceder a todas las funcionalidades disponibles para gestionar sus tareas diarias.  

### **Elementos clave en la pantalla:**  
🔵 **Encabezado** → "CCP STORE VENDEDOR" (identifica el perfil del usuario).  
💰 **Imagen ilustrativa** → Representa la actividad comercial de los vendedores.  
🔘 **Botones de funcionalidades** → Seis opciones de navegación para gestionar clientes y pedidos.  

---

## 🏷️ 3️⃣ Funcionalidades Disponibles  
### 📌 **1. Crear Pedido**  
➡ Permite a los vendedores generar un nuevo pedido para sus clientes.  
➡ Incluye selección de productos, cantidades y confirmación de compra.  

### 📌 **2. Clientes Asignados**  
➡ Muestra una lista de los clientes que han sido asignados al vendedor.  
➡ Proporciona acceso a los datos de contacto y detalles comerciales.  

### 📌 **3. Registro Visita Cliente**  
➡ Permite registrar visitas a clientes con fecha, hora y observaciones.  
➡ Opción para tomar notas sobre la reunión o requerimientos especiales.  

### 📌 **4. Ruta Diaria**  
➡ Muestra un itinerario con los clientes a visitar en el día.  
➡ Puede incluir integración con mapas para visualizar direcciones.  

### 📌 **5. Procesamiento Video**  
➡ Posible funcionalidad para grabar o analizar contenido en video.  
➡ Puede ser útil para registros visuales de inventario o presentaciones de productos.  

### 📌 **6. Recomendaciones**  
➡ Sección de sugerencias de ventas, estrategias y alertas comerciales.  
➡ Puede incluir información basada en el comportamiento del cliente.  

---

## 👥 4️⃣ Usuario que interactúa en esta pantalla  
**Usuarios:**  
- Vendedores registrados en la plataforma.  

**Interacción:**  
1️⃣ Inician sesión y son dirigidos automáticamente a esta pantalla.  
2️⃣ Pueden seleccionar cualquier opción según sus necesidades.  
3️⃣ Navegan entre funcionalidades para gestionar clientes y pedidos.  
4️⃣ Regresan al panel cuando terminan una acción.  

---

## 📖 5️⃣ Relación con la Historia de Usuario  
### **📌 Historia de Usuario: Panel Principal del Vendedor**  
> *Yo, como vendedor, quiero acceder a un panel principal con todas mis funcionalidades de gestión para poder manejar mis clientes y pedidos de manera eficiente.*  

### **✅ Criterios de Aceptación:**  
- 📌 **El vendedor debe ver un menú con las opciones disponibles.**  
- 📌 **Cada botón debe redirigir correctamente a la funcionalidad correspondiente.**  
- 📌 **Debe ser intuitivo y permitir una navegación fluida.**  

---

## 🔄 6️⃣ Flujo o Navegación  
### **📍 Desde dónde llega el usuario:**  
- Inicia sesión y es redirigido automáticamente al **Panel Principal del Vendedor**.  

### **📍 A dónde puede ir desde aquí:**  
✅ **Pantalla de Creación de Pedido**  
✅ **Listado de Clientes Asignados**  
✅ **Registro de Visitas**  
✅ **Mapa de Ruta Diaria**  
✅ **Módulo de Procesamiento de Video**  
✅ **Sección de Recomendaciones**  


---

# 🛒 Creación de Pedido con Verificación de Stock

## 📸 1️⃣ Captura de pantalla de la vista
<img width="263" alt="Captura de pantalla 2025-03-14 a la(s) 8 17 20 p m" src="https://github.com/user-attachments/assets/bba45265-d8d9-498f-81e3-ff474a6ceddb" />


---

## ⚙️ 2️⃣ Descripción de la Funcionalidad  
Esta vista permite a los vendedores **crear pedidos en línea verificando el stock disponible en tiempo real**. Su objetivo es garantizar la disponibilidad de productos antes de cerrar la venta y evitar problemas de inventario.  

### **Elementos clave en la pantalla:**  
🔍 **Buscador de productos** → Permite encontrar productos por nombre o código.  
📦 **Visualización de productos** → Cada tarjeta muestra el nombre y stock disponible.  
🔢 **Cantidad deseada** → Campo donde el usuario ingresa la cantidad a solicitar.  
✔ **Confirmar Orden** → Botón que valida la disponibilidad y confirma el pedido.  
📋 **Detalle del Pedido** → Muestra los productos agregados y sus precios.  

---

## 🏷️ 3️⃣ Funcionalidades Disponibles  
### 📌 **1. Selección de Productos**  
➡ Búsqueda y selección de productos mediante un listado o buscador.  
➡ Se muestra el stock disponible en tiempo real antes de agregarlo al pedido.  

### 📌 **2. Ingreso de Cantidad Deseada**  
➡ El usuario ingresa la cantidad deseada para cada producto.  
➡ Se verifica automáticamente que no exceda el stock disponible.  

### 📌 **3. Confirmación del Pedido**  
➡ Al presionar **"Confirmar Orden"**, se validan las cantidades y el stock.  
➡ Si un producto no tiene suficiente stock, no se permite la confirmación.  

### 📌 **4. Registro en el Historial de Ventas**  
➡ Tras la confirmación, el pedido se almacena en el historial de ventas.  
➡ Se genera un mensaje de confirmación para el usuario.  

---

## 👥 4️⃣ Usuario que interactúa en esta pantalla  
**Usuarios:**  
- Vendedores registrados en la plataforma.  

**Interacción:**  
1️⃣ Buscan y seleccionan los productos disponibles.  
2️⃣ Especifican la cantidad deseada de cada producto.  
3️⃣ Confirman el pedido tras la verificación de stock.  
4️⃣ Reciben un mensaje de confirmación y el pedido se almacena en el sistema.  

---

## 📖 5️⃣ Relación con la Historia de Usuario  
### **📌 Historia de Usuario: Creación de Pedido con Verificación de Stock**  
> *Yo, como vendedor, quiero crear un pedido en línea consultando el inventario en tiempo real, para confirmar la disponibilidad de productos antes de cerrar la venta y evitar problemas de stock.*  

### **✅ Criterios de Aceptación:**  
- 📌 **Al seleccionar productos, se consulta automáticamente el stock disponible.**  
- 📌 **El pedido no se puede confirmar si algún producto no tiene stock suficiente.**  
- 📌 **Se muestra un mensaje de confirmación tras la validación de stock.**  
- 📌 **La información del pedido se almacena y es visible en el historial de ventas.**  

---

## 📋 6️⃣ Campos del Formulario  
✔ **Selección de productos** → Listado o buscador.  
✔ **Cantidad deseada** → Entrada numérica.  
✔ **Visualización del stock** → Se actualiza en tiempo real.  
✔ **Botón "Confirmar Orden"** → Valida stock y confirma pedido.  

---

## 🔄 7️⃣ Flujo o Navegación  
### **📍 Desde dónde llega el usuario:**  
- Accede desde el **Panel Principal del Vendedor** seleccionando "Crear Pedido".  

### **📍 A dónde puede ir desde aquí:**  
✅ **Confirmación de Pedido**  
✅ **Historial de Pedidos**  
✅ **Modificación del Pedido** (en caso de error)  


---

# 🛒 Vista: Registro de Pedidos con Confirmación de Stock 📦  

## 📸 1️⃣ Captura de pantalla de la vista  
<img width="261" alt="Captura de pantalla 2025-03-14 a la(s) 9 27 56 p m" src="https://github.com/user-attachments/assets/64b0029d-79e7-4479-88b7-8d3deaf1039f" />


---

## ⚙️ 2️⃣ Descripción de la Funcionalidad  
Esta vista permite a los vendedores **registrar pedidos** verificando la disponibilidad de stock en tiempo real.  

### **Elementos clave en la pantalla:**  
🔵 **Encabezado** → "REGISTRAR PEDIDO" (indica la acción en curso).  
🛍️ **Listado de productos** → Con detalles como nombre, código y disponibilidad.  
🔄 **Campo de cantidad** → Permite ingresar la cantidad de productos deseada.  
✅ **Botón de confirmación** → Para validar el pedido y descontar stock.  
❌ **Botón de cancelar** → Para regresar sin registrar el pedido.  

---

## 🏷️ 3️⃣ Funcionalidades Disponibles  
### 📌 **1. Selección de Productos**  
➡ Permite buscar y seleccionar productos de un catálogo.  
➡ Muestra disponibilidad de stock en tiempo real.  

### 📌 **2. Ingreso de Cantidades**  
➡ Campo editable para ingresar la cantidad deseada.  
➡ Valida si la cantidad es menor o igual al stock disponible.  

### 📌 **3. Confirmación del Pedido**  
➡ Al presionar el botón **"Confirmar Pedido"**, se verifica stock y se registra la compra.  
➡ Se muestra un mensaje de éxito o error según la disponibilidad.  

### 📌 **4. Cancelación del Pedido**  
➡ El botón **"Cancelar"** permite descartar la operación y volver a la pantalla anterior.  

---

## 👥 4️⃣ Usuario que interactúa en esta pantalla  
**Usuarios:**  
- Vendedores registrados en la plataforma.  

**Interacción:**  
1️⃣ Seleccionan los productos del catálogo.  
2️⃣ Ingresan la cantidad deseada.  
3️⃣ Confirman el pedido (o lo cancelan si es necesario).  
4️⃣ Si el stock es suficiente, el pedido se registra con éxito.  
5️⃣ Regresan al panel principal o continúan con otros registros.  

---

## 📖 5️⃣ Relación con la Historia de Usuario  
### **📌 Historia de Usuario: Registro de Pedido con Confirmación de Stock**  
> *Yo, como vendedor, quiero registrar pedidos asegurándome de que haya stock disponible para evitar problemas en la entrega.*  

### **✅ Criterios de Aceptación:**  
- 📌 **El vendedor debe poder seleccionar productos y definir cantidades.**  
- 📌 **Debe validarse el stock antes de confirmar el pedido.**  
- 📌 **Si no hay stock suficiente, se debe mostrar una alerta.**  
- 📌 **El pedido debe registrarse solo si hay disponibilidad.**  

---

## 🔄 6️⃣ Flujo o Navegación  
### **📍 Desde dónde llega el usuario:**  
- Desde el **Panel Principal del Vendedor** al presionar **"Crear Pedido"**.  

### **📍 A dónde puede ir desde aquí:**  
✅ **Confirmación y Resumen del Pedido** (si el stock es suficiente).  
✅ **Pantalla de Error o Aviso** (si hay problemas con el stock).  
✅ **Regreso al Panel Principal** (si se cancela la operación).  


---




