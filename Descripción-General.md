2.1 Perspectiva del Producto

El Sistema de Gestión de Pedidos para una Cafetería es un producto nuevo e independiente que busca reemplazar los procesos manuales tradicionales de toma de pedidos y control de ventas. Actualmente, muchas cafeterías registran pedidos de manera escrita o verbal, lo cual genera errores, pérdida de información y tiempos de espera prolongados.
El sistema se integrará como la herramienta principal de gestión interna, conectando las áreas de atención al cliente, cocina y administración mediante una interfaz centralizada. Su arquitectura permitirá, en futuras versiones, integraciones con sistemas externos como pasarelas de pago o módulos de facturación electrónica.

2.2 Funciones del Producto

Las principales funciones que el sistema debe realizar incluyen:

- Gestión de pedidos:

  - Crear, modificar y cancelar pedidos en tiempo real.

  - Asignar pedidos a mesas o clientes para llevar.

  - Visualizar el estado de cada pedido (en preparación, listo, entregado).

- Gestión de usuarios:

  - Control de accesos por roles (administrador, mesero, cocinero).

  - Registro y autenticación segura de usuarios.

- Gestión de inventario básica:

  - Descontar automáticamente ingredientes al registrar un pedido.

  - Notificar niveles bajos de stock.

- Reportes y administración:

  - Generar reportes de ventas diarios, semanales y mensuales.

  - Exportar información en formatos comunes (PDF, Excel).

- Interfaz intuitiva:

  - Paneles diferenciados para cocina, caja y meseros.

  - Notificaciones en tiempo real.

2.3 Clases de Usuarios y Características

Los principales tipos de usuarios del sistema son:

- Administrador:

  - Alta frecuencia de uso.

  - Acceso total al sistema (usuarios, inventario, reportes).

  - Nivel técnico intermedio.

  - Responsable de la configuración inicial y gestión de información global.

- Mesero:

  - Uso frecuente durante el servicio.

  - Interacción principalmente con la interfaz de pedidos.

  - No requiere conocimientos técnicos avanzados.

- Cocinero:

  - Uso moderado.

  - Acceso a la lista de pedidos en preparación.

  - Requiere una interfaz clara y en tiempo real.

- Cajero (opcional):

  - Uso frecuente en turnos.

  - Encargado de cerrar pedidos y registrar pagos.

  - Nivel técnico básico.

2.4 Entorno Operativo

El sistema funcionará en un entorno cliente-servidor con las siguientes características:

- Hardware: Computadores o tablets con conexión estable a la red local de la cafetería.

- Sistema operativo: Compatible con Windows 10 o superior y navegadores modernos (Chrome, Edge, Firefox).

- Base de datos: Servidor MySQL o PostgreSQL local o en la nube.

- Lenguaje y entorno: Aplicación web responsiva desarrollada en tecnologías modernas (por ejemplo, Python/Django o Node.js en el backend y React en el frontend).

- Conectividad: Requiere red interna estable; opcionalmente puede operar con acceso remoto mediante conexión segura (VPN/HTTPS).

2.5 Restricciones de Diseño e Implementación

- Regulatorias: Debe cumplir con la normativa DIAN sobre facturación electrónica en Colombia para ventas registradas.

- Tecnológicas: El sistema se desarrollará como aplicación web responsiva; no se contemplan aplicaciones móviles nativas en la primera versión.

- Interoperabilidad: Se debe prever la futura integración con pasarelas de pago y sistemas de facturación externos.

- Limitaciones de hardware: La cafetería cuenta con equipos de gama media, por lo que el sistema debe ser liviano y eficiente.

- Seguridad: Se implementarán roles de usuario y autenticación segura; los datos sensibles deberán encriptarse.

2.6 Documentación para el Usuario

Se entregarán los siguientes documentos junto con el sistema:

- Manual de usuario en PDF, con guías paso a paso para meseros, cocineros y administradores.

- Manual técnico para administradores, que incluye instrucciones de instalación y mantenimiento.

- Tutorial interactivo en línea, accesible desde el sistema, para capacitación inicial.

- FAQ en la sección de ayuda para resolver problemas comunes.


2.7 Suposiciones y Dependencias

Suposiciones:

- Se asume que la cafetería cuenta con una red local funcional y estable.

- Se asume que el personal recibirá una capacitación básica para usar el sistema.

- Se espera que el volumen de pedidos diarios no supere los 300, lo que permite usar una base de datos local sin requerir infraestructura de gran escala.

Dependencias:

- Dependencia de un servidor de base de datos (MySQL/PostgreSQL) configurado correctamente.

- Dependencia de servicios de terceros para facturación electrónica (DIAN).

- Dependencia futura de pasarelas de pago externas para procesar pagos digitales.

- Dependencia del navegador web para ejecutar la interfaz de usuario.

