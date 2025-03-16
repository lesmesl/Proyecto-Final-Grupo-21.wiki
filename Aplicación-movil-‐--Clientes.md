# 🛒 Diagrama de flujo: Flujo movil 👤 

link : https://www.figma.com/board/BSqw7oj0ZjFJhixecxE24E/Flujo-movil---APP-CCP?node-id=0-1&t=WKmvFQLB3AUCjrdB-1 
<img width="3776" alt="Flujo movil - APP CCP" src="https://github.com/user-attachments/assets/f5e812ed-586d-49d6-8b35-e470dd509f24" />


# 📝 Vista: Inicio de Sesión 🔑  

## 📸 1️⃣ Captura de pantalla de la vista  
<img width="366" alt="Captura de pantalla 2025-03-14 a la(s) 9 37 59 a m" src="https://github.com/user-attachments/assets/ef4b3368-98fa-4a57-b1d6-4287c8253399" />

 

---

## ⚙️ 2️⃣ Descripción de la Funcionalidad  
La pantalla de inicio de sesión permite a los vendedores acceder a la plataforma ingresando sus credenciales. También proporciona un botón para que los clientes puedan registrarse en la aplicación si aún no tienen una cuenta.  

### **Elementos clave en la pantalla:**  
✅ **Campos de entrada:** Correo electrónico y contraseña.  
✅ **Botón "Iniciar sesión":** Permite el acceso tras la validación de credenciales.   
✅ **Botón "Registrarse":** Redirige al formulario de registro para clientes.  

---

## 👥 3️⃣ Usuario que interactúa en esta pantalla  
### **Usuarios:**  
- **Vendedores:** Usan esta pantalla para autenticarse y acceder a su panel de gestión.  
- **Clientes nuevos:** Si aún no tienen cuenta, pueden hacer clic en "Registrarse" para crear una.  

### **Interacción:**  
1️⃣ El usuario ingresa su correo y contraseña.  
2️⃣ Si los datos son correctos, accede al sistema.  
3️⃣ Si la contraseña es incorrecta, aparece un mensaje de error.  
4️⃣ Si no tiene cuenta y es un cliente, puede registrarse desde el botón correspondiente.  

---

## 📖 4️⃣ Relación con la Historia de Usuario    

### **📌 Historia de Usuario: Registro de Clientes**  
> *Yo, como cliente nuevo, quiero tener la opción de registrarme desde la pantalla de inicio de sesión, para acceder a la plataforma y hacer pedidos.*  

Esta pantalla cumple con ambas historias, permitiendo que los vendedores accedan al sistema y que los clientes puedan iniciar su proceso de registro.  

---

## 🔄 5️⃣ Flujo o Navegación  
### **📍 Desde dónde llega el usuario:**  
- **Desde la pantalla de bienvenida o splash screen.**  

### **📍 A dónde puede ir desde aquí:**  
✅ Si inicia sesión correctamente → **Pantalla principal de vendedor**  
✅ Si hace clic en "Registrarse" → **Pantalla de registro de clientes**  


---

# 📝 Vista: Registro de Cliente 🏷️  

## 📸 1️⃣ Captura de pantalla de la vista  

<img width="368" alt="Captura de pantalla 2025-03-14 a la(s) 6 33 37 p m" src="https://github.com/user-attachments/assets/3039c759-b37d-45fc-9cb0-33042cbec01b" />



 

---

## ⚙️ 2️⃣ Descripción de la Funcionalidad  
La pantalla de **Registro de Cliente** permite a los nuevos usuarios de tipo cliente,  registrarse en la aplicación proporcionando sus datos personales y de contacto.  

### **Elementos clave en la pantalla:**  
✅ **Campo "Nombre completo"** → Permite ingresar el nombre del cliente.  
✅ **Campo "Correo electrónico"** → Se valida que tenga un formato correcto.  
✅ **Campo "Número de teléfono"** → Debe cumplir con el formato adecuado.  
✅ **Campo "Dirección"** → Puede ser opcional o requerida, según el proceso.  
✅ **Campo "Contraseña y Confirmación"** → Se verifica que ambas coincidan.  
✅ **Botón "Registrarse"** → Envía el formulario para crear la cuenta.  

---

## 👥 3️⃣ Usuario que interactúa en esta pantalla  
### **Usuarios:**  
- **Clientes nuevos:** Que desean registrarse en la aplicación para realizar pedidos.  

### **Interacción:**  
1️⃣ El usuario completa el formulario con sus datos.  
2️⃣ Se validan los campos antes de enviar la información.  
3️⃣ Si hay errores en los datos, el sistema muestra un mensaje de alerta.  
4️⃣ Si los datos son correctos, el usuario es dirigido a la pantalla principal de clientes 
 

---

## 📖 4️⃣ Relación con la Historia de Usuario  
### **📌 Historia de Usuario: Registro de Cliente en la App Móvil**  
> *Yo, como cliente, quiero registrarme en la aplicación móvil proporcionando mis datos básicos y de contacto, para acceder a la plataforma y gestionar mis pedidos de manera segura.*  

### **✅ Criterios de Aceptación:**  
- 📌 **El formulario se carga correctamente en dispositivos móviles.**  
- 📌 **Se validan los formatos de correo electrónico y otros datos esenciales.**  
- 📌 **El cliente puede iniciar sesión después de la verificación.**  

---

## 🔄 5️⃣ Flujo o Navegación  
### **📍 Desde dónde llega el usuario:**  
- Desde la pantalla de **Inicio de Sesión**, al hacer clic en el botón "Registrarse".  

### **📍 A dónde puede ir desde aquí:**  
✅ Si completa el registro correctamente → **Pantalla de confirmación de correo.**  
✅ Si ya tiene cuenta → **Puede regresar a la pantalla de Inicio de Sesión.**  
 
---


# 📝 Vista: Menú Principal de Clientes 🏷️  

## 📸 1️⃣ Captura de pantalla de la vista  

<img width="435" alt="Captura de pantalla 2025-03-14 a la(s) 6 40 33 p m" src="https://github.com/user-attachments/assets/1bea8d6b-8f83-41ab-a5b5-5057619843e7" />

 

---

## ⚙️ 2️⃣ Descripción de la Funcionalidad  
La pantalla de **Menú Principal de Clientes** permite a los usuarios acceder a las principales funcionalidades de la aplicación relacionadas con la gestión de pedidos.  

### **Elementos clave en la pantalla:**  
✅ **Botón "Crear Pedido"** → Permite a los clientes generar un nuevo pedido.  
✅ **Botón "Mis Pedidos"** → Muestra el historial de pedidos realizados por el cliente.  
✅ **Botón "Estado de Pedidos"** → Permite consultar el estado actual de un pedido en curso.  
✅ **Botón "Entregas Programadas"** → Muestra las fechas y detalles de entregas futuras.  

---

## 👥 3️⃣ Usuario que interactúa en esta pantalla  
### **Usuarios:**  
- **Clientes registrados:** Que desean gestionar sus pedidos y consultar información sobre ellos.  

### **Interacción:**  
1️⃣ El usuario accede al menú después de iniciar sesión.  
2️⃣ Selecciona la opción que desea utilizar tocando el botón correspondiente.  
3️⃣ Es dirigido a la pantalla de la funcionalidad seleccionada.  

---

## 📖 4️⃣ Relación con la Historia de Usuario  
La presente vista no tiene una historia de usuario totalmente definida, pero se incluyo puesto que es una vista que le facilitaria la experiencia de usuario a los clientes de CCP. Una definición de la historia podría definirse como la siguiente :  
> *Yo, como cliente, quiero tener un menú principal con accesos directos a la gestión de pedidos, para navegar fácilmente entre las opciones disponibles.*  

### **✅ Criterios de Aceptación:**  
- 📌 **El menú se muestra correctamente en dispositivos móviles.**  
- 📌 **Cada botón dirige a la pantalla correspondiente sin errores.**  
- 📌 **El usuario puede regresar al menú desde otras pantallas.**  

---

## 🔄 5️⃣ Flujo o Navegación  
### **📍 Desde dónde llega el usuario:**  
- Desde la pantalla de **Inicio de Sesión**, tras autenticarse correctamente.  

### **📍 A dónde puede ir desde aquí:**  
✅ **Crear Pedido** → Formulario de generación de pedido.  
✅ **Mis Pedidos** → Historial de pedidos realizados.  
✅ **Estado de Pedidos** → Seguimiento de pedidos en curso.  
✅ **Entregas Programadas** → Visualización de entregas futuras.  


---

# 📝 Vista: Creación de Pedidos desde la App 📦  

## 📸 1️⃣ Captura de pantalla de la vista  
<img width="275" alt="Captura de pantalla 2025-03-14 a la(s) 7 22 50 p m" src="https://github.com/user-attachments/assets/9cde9fbe-66e1-4cd3-b9d5-db7bc21c2d01" />



---

## ⚙️ 2️⃣ Descripción de la Funcionalidad  
La pantalla de **Creación de Pedidos** permite a los clientes seleccionar productos, definir cantidades y confirmar su compra de manera sencilla.  

### **Elementos clave en la pantalla:**  
🔍 **Buscador de productos** → Permite filtrar productos por nombre o categoría.  
📋 **Listado de productos** → Muestra imagen, nombre y stock disponible.  
➕ **Selección de cantidad** → Campo para definir la cantidad deseada de un producto.  
🛒 ** Detalles  del  pedido ** → Resumen de productos seleccionados con sus precios y cantidades.  
✅ **Botón "Confirmar Orden"** → Finaliza la compra y envía la orden.  

---

## 👥 3️⃣ Usuario que interactúa en esta pantalla  
### **Usuarios:**  
- **Clientes registrados:** Que desean realizar compras dentro de la app.  

### **Interacción:**  
1️⃣ El usuario accede a la vista desde el **Menú Principal de Clientes**.  
2️⃣ Busca o selecciona los productos de la lista.  
3️⃣ Define la cantidad de cada producto deseado.  
4️⃣ Revisa el carrito con los productos seleccionados.  
5️⃣ Confirma el pedido y procede a la siguiente etapa de pago o entrega.  

---

## 📖 4️⃣ Relación con la Historia de Usuario  
### **📌 Historia de Usuario: Creación de Pedidos desde la App**  
> *Yo, como cliente, quiero seleccionar productos, definir cantidades y confirmar mi pedido desde la aplicación móvil, para realizar mis compras de forma rápida y sencilla.*  

### **✅ Criterios de Aceptación:**  
- 📌 **La app permite navegar y buscar productos de forma intuitiva.**  
- 📌 **Al seleccionar un producto, se muestra su información detallada y stock disponible.**  
- 📌 **El cliente puede agregar múltiples productos al carrito.**  
- 📌 **Al confirmar el pedido, se muestra un resumen y la opción de editar antes de finalizar.**  

---

## 🔄 5️⃣ Flujo o Navegación  
### **📍 Desde dónde llega el usuario:**  
- Desde el **Menú Principal de Clientes** → Opción "Crear Pedido".  

### **📍 A dónde puede ir desde aquí:**  
✅ **Edición del Pedido** → Modificar cantidades o eliminar productos.  
✅ **Confirmación de Orden** → Validación final antes del pago o despacho.  
✅ **Regreso al Menú Principal** → Volver sin confirmar el pedido.  
 

---
# 📝 Vista: Consulta de Estado de Pedidos 📦  

## 📸 1️⃣ Captura de pantalla de la vista  

<img width="699" alt="image" src="https://github.com/user-attachments/assets/1af349ed-483d-416e-82c8-236b8a0df9c7" />


---

## ⚙️ 2️⃣ Descripción de la Funcionalidad  
La pantalla de **Consulta de Estado de Pedidos** permite a los clientes visualizar el historial y estado actual de sus pedidos en la aplicación, asegurando que estén informados en todo momento sobre el progreso de su compra.  

### **Elementos clave en la pantalla:**  
📌 **Lista de pedidos** → Muestra todos los pedidos realizados con su estado actual.  
📅 **Fecha del pedido** → Indica cuándo se realizó la compra.  
🚚 **Estado del pedido** → Estados posibles: Confirmado, En preparación, En camino, Entregado.  
🛒 **Botón "Ver Detalles"** → Permite ver información más detallada del pedido.  
🔔 **Notificaciones automáticas** → Se generan cuando hay cambios en el estado del pedido.  

---

## 👥 3️⃣ Usuario que interactúa en esta pantalla  
### **Usuarios:**  
- **Clientes registrados:** Que desean consultar el estado de sus pedidos.  

### **Interacción:**  
1️⃣ El usuario accede a la vista desde el **Menú Principal de Clientes**.  
2️⃣ Visualiza el listado de pedidos con sus estados.  
3️⃣ Puede seleccionar un pedido específico para ver más detalles.  
4️⃣ Recibe notificaciones cuando su pedido cambia de estado.  

---

## 📖 4️⃣ Relación con la Historia de Usuario  
### **📌 Historia de Usuario: Consulta de Estado de Pedidos**  
> *Yo, como cliente, quiero consultar el estado de mis pedidos en la aplicación, visualizando actualizaciones sobre el proceso de entrega, para estar informado en todo momento sobre el progreso de mi compra.*  

### **✅ Criterios de Aceptación:**  
- 📌 **El estado del pedido se actualiza en tiempo real o con la frecuencia establecida.**  
- 📌 **Se muestra un historial de estados (por ejemplo, Confirmado, En preparación, En camino, Entregado).**  
- 📌 **La información es clara y accesible desde un panel de "Mis Pedidos".**  
- 📌 **Se pueden generar notificaciones automáticas al cambiar el estado del pedido.**  

---

## 🔄 5️⃣ Flujo o Navegación  
### **📍 Desde dónde llega el usuario:**  
- Desde el **Menú Principal de Clientes** → Opción "Mis Pedidos".  

### **📍 A dónde puede ir desde aquí:**  
✅ **Detalles del Pedido** → Ver productos, precios y más información.  
✅ **Pantalla de Inicio** → Regresar al menú principal.  
✅ **Soporte al Cliente** → Contactar en caso de problemas con el pedido.  


---

# 📝 Vista: Consulta de Entregas Programadas 📦  

## 📸 1️⃣ Captura de pantalla de la vista 
 
<img width="641" alt="Captura de pantalla 2025-03-14 a la(s) 7 53 07 p m" src="https://github.com/user-attachments/assets/cc6d831d-1f67-46d7-b2ab-3acd4a2c1119" />


---

## ⚙️ 2️⃣ Descripción de la Funcionalidad  
La pantalla de **Consulta de Entregas Programadas** permite a los clientes visualizar el calendario de sus entregas futuras, asegurándose de estar disponibles en el momento de la recepción.  

### **Elementos clave en la pantalla:**  
📌 **Lista de entregas programadas** → Muestra todas las entregas futuras del cliente.  
📅 **Fecha y hora de la entrega** → Indica cuándo se realizará la entrega.  
📍 **Dirección de entrega** → Muestra la ubicación donde llegará el pedido.  
🔍 **Filtro de búsqueda** → Permite buscar entregas específicas por fecha o dirección.  
📆 **Calendario interactivo** → Para seleccionar fechas y ver entregas asociadas.  
🗺️ **Mapa interactivo** → Muestra la ruta de la entrega en tiempo real.  

---

## 👥 3️⃣ Usuario que interactúa en esta pantalla  
### **Usuarios:**  
- **Clientes registrados:** Que desean consultar la programación de sus entregas.  

### **Interacción:**  
1️⃣ El usuario accede a la vista desde el **Menú Principal de Clientes**.  
2️⃣ Visualiza la lista de entregas programadas.  
3️⃣ Puede filtrar las entregas por **fecha** o **dirección**.  
4️⃣ Al seleccionar una entrega, puede ver detalles adicionales.  
5️⃣ Puede visualizar la ruta de entrega en el **mapa interactivo**.  

---

## 📖 4️⃣ Relación con la Historia de Usuario  
### **📌 Historia de Usuario: Consulta de Entregas Programadas**  
> *Yo, como cliente, quiero consultar en la aplicación móvil la programación de entregas futuras, visualizando fechas y horarios, para coordinar y asegurarse de estar presente en el momento de la entrega.*  

### **✅ Criterios de Aceptación:**  
- 📌 **La aplicación muestra una lista o calendario con las entregas programadas.**  
- 📌 **Cada entrega incluye detalles como fecha, hora y dirección.**  
- 📌 **Se permite filtrar o buscar entregas por fecha y otros criterios relevantes.**  
- 📌 **La información se actualiza en tiempo real en caso de cambios en la programación.**  

---

## 🔄 5️⃣ Flujo o Navegación  
### **📍 Desde dónde llega el usuario:**  
- Desde el **Menú Principal de Clientes** → Opción "Mis Pedidos".  

### **📍 A dónde puede ir desde aquí:**  
✅ **Detalles de la Entrega** → Para más información sobre la entrega específica.  
✅ **Mapa Interactivo** → Para visualizar la ruta de entrega.  
✅ **Pantalla de Inicio** → Para regresar al menú principal.  
✅ **Soporte al Cliente** → Para resolver dudas o cambios en la entrega.  


---
# 📍 Vista: Rastreo en Tiempo Real de Entregas 🚚

## 📸 1️⃣ Captura de pantalla de la vista  

<img width="312" alt="Captura de pantalla 2025-03-14 a la(s) 7 59 18 p m" src="https://github.com/user-attachments/assets/18aff851-26a6-4360-99e2-bb1a5428262a" />



---

## ⚙️ 2️⃣ Descripción de la Funcionalidad  
Esta vista permite a los clientes rastrear la ubicación en **tiempo real** de su pedido, asegurándose de conocer la llegada estimada y recibir notificaciones en caso de retrasos o cambios.  

### **Elementos clave en la pantalla:**  
🗺️ **Mapa interactivo** → Muestra la ruta y ubicación actual del repartidor.  
👤 **Información del repartidor** → Nombre, foto y detalles del servicio.  
⏳ **Tiempo estimado de llegada** → Indica en cuántos minutos llegará el pedido.  
📍 **Ubicación actual** → Dirección en la que se encuentra el repartidor.  
📩 **Botón de notificaciones** → Permite al usuario recibir alertas sobre cambios en la entrega.  
📞 **Botón de contacto** _(opcional)_ → Para llamar o enviar mensaje al repartidor.  

---

## 👥 3️⃣ Usuario que interactúa en esta pantalla  
### **Usuarios:**  
- **Clientes registrados:** Que han realizado un pedido y desean conocer su ubicación en tiempo real.  

### **Interacción:**  
1️⃣ El usuario accede a la vista desde el **Menú Principal de Pedidos**.  
2️⃣ Visualiza el mapa con la ruta de su entrega.  
3️⃣ Puede ver información detallada del repartidor.  
4️⃣ Consulta la **ubicación actual** y el **tiempo estimado de llegada**.  
5️⃣ Activa **notificaciones** para recibir alertas sobre cambios en la entrega.  
6️⃣ _(Opcional)_ Puede contactar al repartidor en caso de dudas o inconvenientes.  

---

## 📖 4️⃣ Relación con la Historia de Usuario  
### **📌 Historia de Usuario: Rastreo en Tiempo Real de Entregas**  
> *Yo, como cliente, quiero rastrear la ubicación y el progreso de la entrega de mis productos en tiempo real a través de la aplicación web, para saber cuándo llegará mi pedido y planificar mi disponibilidad.*  

### **✅ Criterios de Aceptación:**  
- 📌 **La aplicación muestra un mapa interactivo con la ubicación del repartidor en tiempo real.**  
- 📌 **La información se actualiza cada segundo para reflejar el progreso de la entrega.**  
- 📌 **Se muestra el tiempo estimado de llegada.**  
- 📌 **El usuario puede recibir notificaciones sobre retrasos o cambios en la programación.**  

---

## 🔄 5️⃣ Flujo o Navegación  
### **📍 Desde dónde llega el usuario:**  
- Desde el **Menú Principal de Pedidos** → Opción "Seguimiento de Entrega".  

### **📍 A dónde puede ir desde aquí:**  
✅ **Pantalla de Contacto** → Para llamar o escribir al repartidor.  
✅ **Menú Principal** → Para regresar a otras opciones.  
✅ **Pantalla de Pedidos** → Para ver detalles adicionales de su compra.  

 

---





 


 

 
