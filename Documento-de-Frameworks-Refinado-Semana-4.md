# Documento de Frameworks Refinado Semana 4 de Proyecto CCP  

## Contexto del Proyecto  

El proyecto tiene como objetivo la transformación tecnológica y digital de la compañía **CCP**, una empresa comercializadora de productos de consumo masivo con presencia en **cinco países** y más de **30 bodegas estratégicamente distribuidas**.  

Actualmente, CCP enfrenta retos críticos en la gestión de **compras, inventario, ventas y logística**, lo que ha generado **pérdidas económicas y dificultades en la entrega eficiente de productos** a sus clientes. Para abordar estos desafíos, se requiere una solución tecnológica integral que optimice la toma de decisiones y garantice una **operación escalable, segura y eficiente**.  

- **Optimización de compras e inventarios**: CCP no cuenta con un mecanismo eficiente para prever la demanda de productos. Esto genera **sobreabastecimiento de productos de baja rotación y desabastecimiento de productos de alta demanda**, impactando la rentabilidad y la operatividad.  
- **Gestión eficiente de pedidos y logística**: La falta de información en tiempo real sobre existencias y la planificación ineficiente de rutas de entrega **incrementa costos, genera tiempos de entrega más largos y afecta la satisfacción del cliente**.  
- **Automatización de la fuerza de ventas**: Actualmente, los vendedores **no cuentan con información en tiempo real sobre el inventario**, lo que provoca errores en la toma de pedidos y pérdida de oportunidades de venta.  

Para resolver estos problemas, **hemos diseñado un stack tecnológico que permita atender cada uno de estos retos**, en toda la operación.  

## Stack Tecnológico Seleccionado para CCP  

Nuestro selección del stack tecnológico fue estratégicamente escogida para cumplir con los requisitos de negocio y operativos de CCP, garantizando la integración entre los distintos módulos y optimizando el flujo de información entre compras, ventas y logística.  

### **Backend - FastAPI**  

El backend será desarrollado con **FastAPI**, debido a que:  
- **Facilita la construcción de APIs de alto rendimiento** utilizando comunicación asincrónica, lo que es crucial para manejar múltiples solicitudes simultáneas en **pedidos, inventario y logística**.  
- **Permite validación automática de datos**, lo que reduce errores en la manipulación de información al procesar órdenes de compra y actualizaciones de inventario.  
- Se integra fácilmente con bases de datos, lo que garantiza **transacciones seguras y consistentes** en la base de datos, un factor crítico para la gestión de inventario y ventas.  
- **Se desplegará en AWS ECS**, asegurando alta disponibilidad, escalabilidad y administración eficiente de contenedores.    


### **Frontend Web - Angular**  

El frontend web de CCP será desarrollado en **Angular**, ya que:  
- **Ofrece una arquitectura basada en componentes**, lo que permite estructurar la aplicación en módulos reutilizables como **ventas, inventario y logística**, asegurando escalabilidad y mantenimiento eficiente.  
- **Facilita la integración con servicios REST** en **FastAPI**, optimizando la consulta y visualización de información clave para la toma de decisiones.  
- **Soporta internacionalización (i18n) de forma nativa**, lo que permite adaptar la plataforma a los distintos países donde opera CCP.  
- **Optimiza la carga de componentes** con técnicas como lazy loading, mejorando la experiencia del usuario y garantizando tiempos de respuesta rápidos.  
- **Es compatible con Playwright para pruebas automatizadas**, permitiendo validar la interfaz de usuario de manera eficiente.  

### **Aplicación Móvil - Ionic**  

La aplicación móvil se desarrollará con **Ionic**, garantizando una solución flexible y alineada con los requerimientos de CCP:  
- **Utiliza estructura similar a Angular**, lo que permite a los desarrolladores aprovechar sus conocimientos previos y acelerar el desarrollo.  
- **Permite la ejecución en múltiples plataformas (iOS, Android y PWA)**, facilitando la adopción de la solución por parte de la fuerza de ventas.  
- **Se integra con Playwright**, lo que permite la **automatización de pruebas en el navegador sin necesidad de emuladores**, optimizando tiempos y costos de validación.  
- **Facilita la internacionalización**, permitiendo que vendedores y clientes en diferentes países puedan utilizar la aplicación sin fricción.  

### **Pruebas Automatizadas - Playwright**  

Se ha seleccionado **Playwright** como framework de pruebas, ya que cumple con los requerimientos de calidad del proyecto:  
- **Permite realizar pruebas E2E unificadas** en **Angular e Ionic**, asegurando que la experiencia de usuario sea consistente en todas las plataformas.  
- **Es compatible con FastAPI**, lo que facilita la validación automática de los endpoints del backend, garantizando integridad en las transacciones.  
- **Permite la ejecución de pruebas en paralelo**, reduciendo el tiempo requerido para validar nuevas funcionalidades y asegurando entregas rápidas en CI/CD. 

### **Pruebas de Carga - Locust** 

* Locust será utilizado para **pruebas de carga y estrés en el backend (FastAPI en AWS ECS)
* Nos permitirá analizar y mejorar la capacidad del sistema para gestionar un alto volumen de usuarios concurrentes sin comprometer su rendimiento. Además, permitirá simular cargas de trabajo realistas en los endpoints de FastAPI, evaluando su capacidad de respuesta bajo condiciones de alta demanda. De este modo, podremos medir el desempeño y la gestión de pedidos, la sincronización de inventarios y la actualización de rutas de entrega, asegurando un funcionamiento óptimo en cada uno de estos módulos críticos.

### Librerías y Herramientas Utilizadas en el Proyecto CCP  

Para cumplir con los objetivos del proyecto y los atributos de calidad establecidos, se utilizarán las siguientes librerías y herramientas tecnológicas:

#### **Librerías para Interacción con AWS**
- **boto3**: Interacción con los servicios de AWS, incluyendo **Timestream**, **ECS**, **CloudWatch** y **Kinesis**.
- **aws-kinesis-agg**: Optimización y agregación de registros en **AWS Kinesis** para mejorar el rendimiento en la transmisión de datos de eventos en tiempo real.

#### **Librerías para Generación y Simulación de Datos**
- **geopy**: Para generar coordenadas geográficas de ubicaciones de camiones y clientes.
- **faker**: Para la simulación de datos aleatorios relacionados con coordenadas GPS y eventos de logística.




### **Infraestructura Cloud en AWS**  

El despliegue del sistema se realizará en **AWS**, asegurando una solución **escalable, flexible y segura**.  

- **AWS ECS:** Será el servicio de orquestación de contenedores encargado de ejecutar los microservicios de CCP, garantizando alta disponibilidad, escalabilidad y gestión eficiente de los recursos. 
- **AWS SQS:** Facilita la comunicación entre microservicios mediante eventos, optimizando tiempos de respuesta en **ventas, inventario y logística**.  
- **AWS RDS:** Cada microservicio tendrá su propia base de datos, garantizando **independencia, escalabilidad y consistencia transaccional**.  

- **AWS Timestream:** Se utilizará para gestionar datos de series de tiempos, cada pulso o evento , envío de GPS se va a guardar en esa base de datos con una marca de tiempo, con base en el tiempo donde estaba el camión, traduciéndolo en un mapa con las coordenadas gps, permitiendo análisis predictivo para mejorar la planeación de compras y logística.  
- **AWS Kinesis:** Será utilizado en los casos donde se requiera captura de eventos GPS para mejorar la planificación de rutas, predicción de demanda con análisis en tiempo real y mejora en la comunicación entre módulos de ventas e inventario. Permite el procesamiento de datos en tiempo real para mejorar la logística, la gestión de inventarios y la optimización de pedidos.


Este stack garantiza **una plataforma moderna, eficiente y preparada para el crecimiento de CCP**.  


### **Medidas de Seguridad a implementar**  

- **Autenticación y autorización segura:** Implementación de **OAuth2 y JWT**, asegurando que solo usuarios autorizados puedan acceder a la plataforma.  
- **Auditoría y monitoreo continuo:** Se implementará para registrar actividad en la plataforma y detectar posibles vulnerabilidades.  

Nuestra selección del **stack tecnológico y los frameworks** para CCP ha sido diseñada estratégicamente para garantizar una alineada con las necesidades del negocio. El uso de **FastAPI, Angular, Ionic y AWS**, junto con **Playwright para pruebas**, permite la entrega de un **prototipo funcional en 16 semanas**, cumpliendo con los tiempos y expectativas del negocio. Con esta solución, **CCP podrá mejorar la eficiencia operativa y consolidarse como líder en la digitalización del sector de distribución de productos de consumo masivo**.  

