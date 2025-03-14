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



 

 
