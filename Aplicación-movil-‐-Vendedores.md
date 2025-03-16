# 🛒 Diagrama de flujo: Flujo movil 👤  

<img width="3776" alt="Flujo movil - APP CCP" src="https://github.com/user-attachments/assets/398e7f34-f152-4689-b131-67a36bbf9e28" />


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
Esta vista permite a los vendedores tener una confirmación de pedido,  verificando la disponibilidad de stock en tiempo real.  

### **Elementos clave en la pantalla:**  
🔵 **Encabezado** → "REGISTRAR PEDIDO"  Hace referencia al resumen del pedido realizado.  
🛍️ **Listado de productos** → Con detalles como nombre, código, cantidad y precio total de la compra.  
🔄 **Campo de cantidad** → Permite ingresar la cantidad de productos deseada.  
✅ **Botón de inicio** → Para validar el pedido y descontar stock.  


---

## 🏷️ 3️⃣ Funcionalidades Disponibles  
### 📌 **1. Selección de Productos**  
➡ Permite tener visualización del pedido previcamente realizado, muestra detalle del pedido con cantidades y precio total.  
➡ Muestra número de order para futuros seguimientos
 

### 📌 **3. Confirmación del Pedido**  
➡ Posterior al haber presionado  el botón **"Confirmar Pedido"** en la vista "creación de pedido" se verifica stock y se registra la compra.  
➡ Se muestra la pantalla adjunta en la presente vista con un resumen detalado del pedido

  
---

## 👥 4️⃣ Usuario que interactúa en esta pantalla  
**Usuarios:**  
- Vendedores registrados en la plataforma.  

**Interacción:**  
1️⃣ Seleccionan los productos del catálogo.   
2️⃣  Confirman el pedido (o lo cancelan si es necesario).  
4️⃣ Si el stock es suficiente, el pedido se resume con éxito.  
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

# 🛍️ Vista: Recomendaciones de Producto según Ubicación 🌍  

## 📸 1️⃣ Captura de pantalla de la vista  
<img width="652" alt="Captura de pantalla 2025-03-14 a la(s) 9 40 47 p m" src="https://github.com/user-attachments/assets/bfd92ad1-2ae1-4fde-9ea7-4b966294182e" />


---

## 📌 2️⃣ Descripción de la Funcionalidad  
Esta vista permite a los vendedores **recibir recomendaciones de productos** basadas en su ubicación y eventos locales relevantes.  

### **Elementos clave en la pantalla:**  
📍 **Ubicación Actual** → Se muestra en un mapa con geolocalización.  
📌 **Lista de productos recomendados** → Se presentan con nombre, precio y disponibilidad.  
🛒 **Botón "Ver Detalles"** → Para obtener más información del producto.  
🎭 **Sección de Eventos Locales** → Relacionados con la ubicación actual.  
📤 **Botón "Compartir"** → Para enviar información del producto.  

---

## 🔎 3️⃣ Funcionalidades Disponibles  
### 📍 **1. Detección de Ubicación**  
➡ Se obtiene la ubicación en tiempo real mediante permisos del dispositivo.  
➡ Se usa esta información para sugerir productos relevantes.  

### 🛍️ **2. Generación de Recomendaciones**  
➡ Se muestran productos basados en la ubicación actual y eventos locales.  
➡ Se pueden actualizar dinámicamente si la ubicación cambia.  

### 📋 **3. Detalles del Producto**  
➡ Cada producto tiene una descripción breve y su precio.  
➡ Al hacer clic en un producto, se muestra más información.  

### 🎭 **4. Eventos Locales**  
➡ Muestra eventos cercanos relevantes para el vendedor.  
➡ Puede influir en las recomendaciones de productos.  

### 📤 **5. Compartir Información**  
➡ El vendedor puede compartir recomendaciones con clientes.  

---

## 👥 4️⃣ Usuario que interactúa en esta pantalla  
**Usuarios:**  
- Vendedores registrados en la plataforma.  

**Interacción:**  
1️⃣ Ingresan a la vista y ven su ubicación en el mapa.  
2️⃣ Revisan los productos recomendados según su ubicación y eventos locales.  
3️⃣ Pueden ver más detalles de cada producto si lo desean.  
4️⃣ Pueden compartir recomendaciones con clientes o confirmar un pedido.  

---

## 📖 5️⃣ Relación con la Historia de Usuario  
### **📌 Historia de Usuario: Recepción de Recomendaciones de Productos según Ubicación**  
> *Yo, como vendedor, quiero recibir sugerencias automáticas de productos basadas en mi ubicación y eventos locales, para poder ofrecer una propuesta personalizada que incremente la posibilidad de cierre de ventas.*  

### **✅ Criterios de Aceptación:**  
- 📌 **El sistema utiliza la geolocalización para identificar la ubicación actual del vendedor.**  
- 📌 **Se generan recomendaciones de productos que se muestran en la pantalla principal o en una sección específica.**  
- 📌 **Las recomendaciones se actualizan en función de cambios de ubicación o eventos definidos.**  
- 📌 **El vendedor puede acceder a más detalles sobre cada recomendación.**  

---

## 🔄 6️⃣ Flujo o Navegación  
### **📍 Desde dónde llega el usuario:**  
- Desde el **Panel Principal del Vendedor** al presionar **"Recomendaciones"**.  

### **📍 A dónde puede ir desde aquí:**  
✅ **Detalles de Producto** → Para más información de cada recomendación.  
✅ **Pantalla de Compartir** → Para enviar recomendaciones a clientes.  
✅ **Panel Principal** → Si decide regresar sin hacer ninguna acción.  


---
# 🛍️ Vista: Recomendaciones de Producto según Ubicación 🌍  

## 📸 1️⃣ Captura de pantalla de la vista  
<img width="272" alt="Captura de pantalla 2025-03-14 a la(s) 10 05 18 p m" src="https://github.com/user-attachments/assets/58cb8666-74da-442c-983a-5a855cff34bc" />


---

## 📌 2️⃣ Descripción de la Funcionalidad  
Esta vista permite a los vendedores **recibir recomendaciones de productos** basadas en su ubicación y eventos locales relevantes.  

### **Elementos clave en la pantalla:**  
📍 **Ubicación Actual** → Se muestra en un mapa con geolocalización.  
📌 **Lista de productos recomendados** → Se presentan con nombre, precio y disponibilidad.  
🛒 **Botón "Ver Detalles"** → Para obtener más información del producto.  
🎭 **Sección de Eventos Locales** → Relacionados con la ubicación actual.  
📤 **Botón "Compartir"** → Para enviar información del producto.  

---

## 🔎 3️⃣ Funcionalidades Disponibles  

### 📍 **1. Detección de Ubicación**  
➡ Se obtiene la ubicación en tiempo real mediante permisos del dispositivo.  
➡ Se usa esta información para sugerir productos relevantes.  

### 🛍️ **2. Generación de Recomendaciones**  
➡ Se muestran productos basados en la ubicación actual y eventos locales.  
➡ Se pueden actualizar dinámicamente si la ubicación cambia.  

### 📋 **3. Detalles del Producto**  
➡ Cada producto tiene una descripción breve y su precio.  
➡ Al hacer clic en un producto, se muestra más información.  

### 🎭 **4. Eventos Locales**  
➡ Muestra eventos cercanos relevantes para el vendedor.  
➡ Puede influir en las recomendaciones de productos.  

### 📤 **5. Compartir Información**  
➡ El vendedor puede compartir recomendaciones con clientes.  

---

## 👥 4️⃣ Usuario que interactúa en esta pantalla  
**Usuarios:**  
- Vendedores registrados en la plataforma.  

**Interacción:**  
1️⃣ Ingresan a la vista y ven su ubicación en el mapa.  
2️⃣ Revisan los productos recomendados según su ubicación y eventos locales.  
3️⃣ Pueden ver más detalles de cada producto si lo desean.  
4️⃣ Pueden compartir recomendaciones con clientes o confirmar un pedido.  

---

## 📖 5️⃣ Relación con la Historia de Usuario  

### **📌 Historia de Usuario: Recepción de Recomendaciones de Productos según Ubicación**  
> *Yo, como vendedor, quiero recibir sugerencias automáticas de productos basadas en mi ubicación y eventos locales, para poder ofrecer una propuesta personalizada que incremente la posibilidad de cierre de ventas.*  

### **✅ Criterios de Aceptación:**  
- 📌 **El sistema utiliza la geolocalización para identificar la ubicación actual del vendedor.**  
- 📌 **Se generan recomendaciones de productos que se muestran en la pantalla principal o en una sección específica.**  
- 📌 **Las recomendaciones se actualizan en función de cambios de ubicación o eventos definidos.**  
- 📌 **El vendedor puede acceder a más detalles sobre cada recomendación.**  

---

## 🔄 6️⃣ Flujo o Navegación  

### **📍 Desde dónde llega el usuario:**  
- Desde el **Panel Principal del Vendedor** al presionar **"Recomendaciones"**.  

### **📍 A dónde puede ir desde aquí:**  
✅ **Detalles de Producto** → Para más información de cada recomendación.  
✅ **Pantalla de Compartir** → Para enviar recomendaciones a clientes.  
✅ **Panel Principal** → Si decide regresar sin hacer ninguna acción.  


---

 # 🛍️ Vista: Recomendaciones de Producto según Ubicación 🌍  

## 📸 1️⃣ Captura de pantalla de la vista  


---

## 📌 2️⃣ Descripción de la Funcionalidad  
Esta vista permite a los vendedores **recibir recomendaciones de productos** basadas en su ubicación y eventos locales relevantes.  

### **Elementos clave en la pantalla:**  
📍 **Ubicación Actual** → Se muestra en un mapa con geolocalización.  
📌 **Lista de productos recomendados** → Se presentan con nombre, precio y disponibilidad.  
🛒 **Botón "Ver Detalles"** → Para obtener más información del producto.  
🎭 **Sección de Eventos Locales** → Relacionados con la ubicación actual.  
📤 **Botón "Compartir"** → Para enviar información del producto.  

---

## 🔎 3️⃣ Funcionalidades Disponibles  

### 📍 **1. Detección de Ubicación**  
➡ Se obtiene la ubicación en tiempo real mediante permisos del dispositivo.  
➡ Se usa esta información para sugerir productos relevantes.  

### 🛍️ **2. Generación de Recomendaciones**  
➡ Se muestran productos basados en la ubicación actual y eventos locales.  
➡ Se pueden actualizar dinámicamente si la ubicación cambia.  

### 📋 **3. Detalles del Producto**  
➡ Cada producto tiene una descripción breve y su precio.  
➡ Al hacer clic en un producto, se muestra más información.  

### 🎭 **4. Eventos Locales**  
➡ Muestra eventos cercanos relevantes para el vendedor.  
➡ Puede influir en las recomendaciones de productos.  

### 📤 **5. Compartir Información**  
➡ El vendedor puede compartir recomendaciones con clientes.  

---

## 👥 4️⃣ Usuario que interactúa en esta pantalla  
**Usuarios:**  
- Vendedores registrados en la plataforma.  

**Interacción:**  
1️⃣ Ingresan a la vista y ven su ubicación en el mapa.  
2️⃣ Revisan los productos recomendados según su ubicación y eventos locales.  
3️⃣ Pueden ver más detalles de cada producto si lo desean.  
4️⃣ Pueden compartir recomendaciones con clientes o confirmar un pedido.  

---

## 📖 5️⃣ Relación con la Historia de Usuario  

### **📌 Historia de Usuario: Recepción de Recomendaciones de Productos según Ubicación**  
> *Yo, como vendedor, quiero recibir sugerencias automáticas de productos basadas en mi ubicación y eventos locales, para poder ofrecer una propuesta personalizada que incremente la posibilidad de cierre de ventas.*  

### **✅ Criterios de Aceptación:**  
- 📌 **El sistema utiliza la geolocalización para identificar la ubicación actual del vendedor.**  
- 📌 **Se generan recomendaciones de productos que se muestran en la pantalla principal o en una sección específica.**  
- 📌 **Las recomendaciones se actualizan en función de cambios de ubicación o eventos definidos.**  
- 📌 **El vendedor puede acceder a más detalles sobre cada recomendación.**  

---

## 🔄 6️⃣ Flujo o Navegación  

### **📍 Desde dónde llega el usuario:**  
- Desde el **Panel Principal del Vendedor** al presionar **"Recomendaciones"**.  

### **📍 A dónde puede ir desde aquí:**  
✅ **Detalles de Producto** → Para más información de cada recomendación.  
✅ **Pantalla de Compartir** → Para enviar recomendaciones a clientes.  
✅ **Panel Principal** → Si decide regresar sin hacer ninguna acción.  

---


# 👥 Historia de Usuario: Visualización de Clientes Asignados  
## 📸 1️⃣ Captura de pantalla de la vista  
<img width="338" alt="Captura de pantalla 2025-03-14 a la(s) 10 11 50 p m" src="https://github.com/user-attachments/assets/4cba6f50-a4eb-434c-a490-f41f287380a1" />

## 📌 1️⃣ Descripción de la Funcionalidad  
Esta funcionalidad permite a los vendedores **visualizar y gestionar sus clientes asignados** de manera organizada, mostrando información relevante para la planificación de visitas y seguimiento.  

### **📋 Elementos clave en la pantalla:**  
👤 **Nombre del Cliente** → Identificación del cliente asignado.  
📍 **Ubicación** → Dirección del cliente para facilitar la planificación de visitas.  
📞 **Teléfono de Contacto** → Permite comunicación directa con el cliente.  
📝 **Notas Adicionales** → Información relevante sobre el cliente.  
🔍 **Barra de Búsqueda y Filtros** → Para encontrar clientes específicos.  
📤 **Botón "Compartir"** → Para enviar información de contacto de un cliente.  

---

## 🔎 2️⃣ Funcionalidades Disponibles  

### 📍 **1. Visualización de la Lista de Clientes**  
➡ Se muestra un listado con los clientes asignados al vendedor.  
➡ Cada cliente tiene su información relevante disponible.  

### 🔍 **2. Búsqueda y Filtrado de Clientes**  
➡ Permite buscar un cliente específico por nombre o ubicación.  
➡ Se pueden aplicar filtros por zonas, última interacción, etc.  

### 📞 **3. Acceso Rápido a Información de Contacto**  
➡ Se puede ver el número de teléfono y dirección del cliente.  
➡ Posibilidad de realizar una llamada directa desde la aplicación.  

### 📝 **4. Gestión de Notas y Comentarios**  
➡ El vendedor puede agregar notas sobre cada cliente.  
➡ Las notas pueden incluir preferencias, historial de interacciones, etc.  

### 📤 **5. Compartir Información del Cliente**  
➡ Opción para compartir los datos de contacto del cliente con otro vendedor o supervisor.  

---

## 👥 3️⃣ Usuario que interactúa en esta pantalla  
**Usuarios:**  
- Vendedores registrados en la plataforma.  

**Interacción:**  
1️⃣ Acceden a la pantalla desde el menú de navegación.  
2️⃣ Ven la lista de clientes asignados con su información clave.  
3️⃣ Filtran o buscan clientes según necesidad.  
4️⃣ Revisan la información y toman acciones como llamar, agregar notas o compartir datos.  

---

## 📖 4️⃣ Relación con la Historia de Usuario  

### **📌 Historia de Usuario: Visualización de Clientes Asignados**  
> *Yo, como vendedor, quiero ver una lista detallada de mis clientes asignados, con información de contacto y ubicación, para planificar mis visitas de forma organizada y personalizada.*  

### **✅ Criterios de Aceptación:**  
- 📌 **El vendedor puede ver una lista con los clientes asignados.**  
- 📌 **Cada cliente muestra información relevante: nombre, dirección y teléfono.**  
- 📌 **La lista permite búsqueda y filtrado de clientes.**  
- 📌 **El vendedor puede agregar notas y comentarios a cada cliente.**  

---

## 🔄 5️⃣ Flujo o Navegación  

### **📍 Desde dónde llega el usuario:**  
- Desde el **Panel Principal del Vendedor** al presionar **"Mis Clientes"**.  

### **📍 A dónde puede ir desde aquí:**  
✅ **Detalle del Cliente** → Para ver más información específica.  
✅ **Pantalla de Edición** → Para actualizar notas o información del cliente.  
✅ **Pantalla de Compartir** → Para enviar datos del cliente a otro usuario.  
✅ **Panel Principal** → Para regresar a la vista general.  


---

# 🗺️ Historia de Usuario: Consulta de Ruta Diaria de Visitas  

## 📸 1️⃣ Captura de pantalla de la vista  
<img width="736" alt="Captura de pantalla 2025-03-14 a la(s) 10 26 38 p m" src="https://github.com/user-attachments/assets/6b89b550-2498-4a6f-96ab-3e3fb01444e0" />


---

## ⚙️ 2️⃣ Descripción de la Funcionalidad  
Esta funcionalidad permite a los vendedores consultar su **ruta de visitas diarias**, visualizando la secuencia de clientes a visitar y sus direcciones, con el objetivo de optimizar el recorrido y maximizar la eficiencia en campo.  

### **Elementos clave en la pantalla:**  
- 📍 **Mapa interactivo** → Muestra la ruta optimizada de visitas.  
- 📜 **Listado de direcciones y clientes** → Organización de la secuencia de visitas.  
- 📅 **Selector de fecha** → Permite elegir la fecha para visualizar la ruta.  
- 🔄 **Botón "Actualizar ruta"** → Recarga la información con los últimos cambios.  

---

## 🏷️ 3️⃣ Funcionalidades Disponibles  
### 📌 **1. Visualización de Ruta**  
- Permite ver la ruta diaria en un **mapa interactivo**.  
- Se resaltan los puntos de visita en el orden correcto.  

### 📌 **2. Consulta de Clientes Asignados**  
- Muestra una lista con los clientes programados para el día seleccionado.  
- Incluye datos como dirección y horario de visita.  

### 📌 **3. Selección de Fecha**  
- Permite elegir una fecha específica para visualizar la ruta de ese día.  
- Se puede acceder a rutas pasadas o futuras según la planificación.  

### 📌 **4. Reorganización de Visitas**  
- Opción para modificar el orden de las visitas si es necesario.  
- Se genera una nueva ruta optimizada basada en los cambios.  

### 📌 **5. Indicaciones de Navegación**  
- Se integra con un sistema de mapas para proporcionar **direcciones paso a paso**.  
- Permite iniciar la navegación desde la ubicación actual.  

---

## 👥 4️⃣ Usuario que interactúa en esta pantalla  
**Usuarios:**  
- Vendedores registrados en la plataforma.  

**Interacción:**  
1️⃣ Acceden a la pantalla de **Ruta de Visitas**.  
2️⃣ Seleccionan una fecha para visualizar la ruta correspondiente.  
3️⃣ Revisan la **lista de clientes y mapa interactivo**.  
4️⃣ Pueden **modificar el orden de visitas** si es necesario.  
5️⃣ Inician la **navegación paso a paso** hasta cada cliente.  

---

## 📖 5️⃣ Relación con la Historia de Usuario  
### **📌 Historia de Usuario: Consulta de Ruta Diaria de Visitas**  
> *Yo, como vendedor, quiero consultar mi ruta de visitas para un día específico, visualizando la secuencia y direcciones de cada cliente, para optimizar mi recorrido y maximizar el tiempo en campo.*  

### **✅ Criterios de Aceptación:**  
- 📌 **El vendedor debe ver su ruta en un mapa interactivo y en formato lista.**  
- 📌 **Debe poder seleccionar una fecha para consultar la ruta de ese día.**  
- 📌 **El sistema debe permitir modificar el orden de visitas.**  
- 📌 **Deben estar disponibles indicaciones de navegación paso a paso.**  

---

## 🔄 6️⃣ Flujo o Navegación  
### **📍 Desde dónde llega el usuario:**  
- Accede desde el **Panel Principal del Vendedor**.  

### **📍 A dónde puede ir desde aquí:**  
✅ **Lista de Clientes Asignados**  
✅ **Registro de Visita a Clientes**  
✅ **Navegación en Mapa**  
✅ **Optimización de Ruta**  


---

# 🎥 Historia de Usuario: Procesamiento de Video para Recomendaciones  

## 📸 1️⃣ Captura de pantalla de la vista  

<img width="229" alt="Captura de pantalla 2025-03-14 a la(s) 10 35 34 p m" src="https://github.com/user-attachments/assets/af7e13d0-59e7-43e0-932c-2501813d1f08" />


---

## ⚙️ 2️⃣ Descripción de la Funcionalidad  
Esta funcionalidad permite a los vendedores **grabar o subir un video** de la tienda de un cliente para que el sistema lo procese y genere **recomendaciones sobre la ubicación óptima de productos y otros artículos**.  

### **Elementos clave en la pantalla:**  
- 📂 **Botón "Seleccionar Video"** → Permite elegir un video desde el dispositivo.  
- 🎬 **Botón "Comenzar Procesamiento"** → Inicia el análisis del video.  
- 🔄 **Indicador de Progreso** → Muestra el estado del procesamiento del video.  
- 📋 **Sección de Recomendaciones** → Lista de productos sugeridos tras el análisis.  

---

## 🏷️ 3️⃣ Funcionalidades Disponibles  
### 📌 **1. Subir o Grabar Video**  
- Opción para seleccionar un archivo desde el almacenamiento del dispositivo.  
- Alternativa para grabar un nuevo video directamente desde la app.  

### 📌 **2. Procesamiento del Video**  
- Inicia el análisis automático del video una vez subido.  
- Se muestra un indicador de progreso mientras el sistema procesa la información.  

### 📌 **3. Generación de Recomendaciones**  
- El sistema presenta una lista con productos recomendados.  
- Opcionalmente, se pueden visualizar recomendaciones en un formato gráfico.  

### 📌 **4. Notificación de Finalización**  
- Una alerta o mensaje informa cuando las recomendaciones están listas.  
- Se permite al usuario revisar el resultado en la misma pantalla.  

---

## 👥 4️⃣ Usuario que interactúa en esta pantalla  
**Usuarios:**  
- Vendedores de la plataforma.  

**Interacción:**  
1️⃣ Acceden a la pantalla de **Procesamiento de Video**.  
2️⃣ **Seleccionan o graban un video** de la tienda del cliente.  
3️⃣ Presionan **"Comenzar Procesamiento"** y esperan a que el sistema analice el video.  
4️⃣ Una vez finalizado el proceso, reciben una **lista de recomendaciones**.  
5️⃣ Pueden utilizar estas recomendaciones para mejorar su asesoría comercial.  

---

## 📖 5️⃣ Relación con la Historia de Usuario  
### **📌 Historia de Usuario: Procesamiento de Video para Recomendaciones**  
> *Yo, como vendedor, quiero grabar un video de la tienda del cliente y enviarlo a la plataforma, para que el sistema lo procese y me genere recomendaciones sobre la ubicación óptima de productos y otros artículos que ofrecer, mejorando así mi asesoría comercial.*  

### **✅ Criterios de Aceptación:**  
- 📌 **La app permite grabar o subir un video directamente desde el dispositivo.**  
- 📌 **Se muestra una barra de progreso durante el procesamiento del video.**  
- 📌 **Una vez procesado, se muestran recomendaciones en formato de lista o visualización gráfica.**  
- 📌 **El usuario recibe una notificación o mensaje de confirmación cuando las recomendaciones están disponibles.**  

---

## 🔄 6️⃣ Flujo o Navegación  
### **📍 Desde dónde llega el usuario:**  
- Accede desde el **Panel Principal del Vendedor**.  

### **📍 A dónde puede ir desde aquí:**  
✅ **Lista de Recomendaciones**  
✅ **Detalle de Producto Recomendado**  
✅ **Volver a Procesar un Nuevo Video**  




