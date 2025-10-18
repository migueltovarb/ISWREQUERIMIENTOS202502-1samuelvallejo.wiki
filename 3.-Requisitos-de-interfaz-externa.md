# 3.1 Interfaces de usuario

El sistema contará con una interfaz gráfica de usuario (GUI) accesible desde navegadores web en equipos de escritorio, tablets y dispositivos móviles.
Las principales características son:

* Pantalla de inicio de sesión: formulario con campos de usuario y contraseña, botones estándar de “Iniciar sesión” y “Recuperar contraseña”, mensajes de error en caso de credenciales incorrectas.

* Panel de administrador: acceso a gestión de usuarios, menú de productos, reportes, configuración de impuestos y promociones.

* Panel de mesero: visualización de catálogo, creación y modificación de pedidos, asignación de mesas, estado de pedidos.

* Panel de cocina: visualización en tiempo real de pedidos nuevos, en preparación y listos para entrega, con botones para cambiar el estado.

* Panel de cajero: gestión de pagos, facturación, aplicación de descuentos, reimpresión de facturas.

Estándares y elementos comunes:

* Botones de acción visibles en la parte inferior derecha de cada formulario.

* Notificaciones emergentes (tipo “toast”) para confirmar operaciones.

* Mensajes de error en color rojo y mensajes de éxito en color verde.

* Navegación mediante barra lateral con íconos y etiquetas.

* Accesos directos mediante teclado para funciones frecuentes (por ejemplo, Ctrl+N para nuevo pedido).

# 3.2 Interfaces de hardware

El sistema estará diseñado para operar en equipos estándar de oficina y dispositivos móviles.
Los principales elementos de hardware compatibles son:

* Terminales POS (puntos de venta) con impresoras térmicas para generación de facturas.

* Tablets o computadores para meseros y administradores, con acceso a navegador web.

* Pantallas de cocina (monitores o tablets) conectadas en red local para mostrar pedidos en tiempo real.

* Servidores locales o en la nube, donde se aloja la base de datos y la aplicación.

Protocolos de interacción:

* Comunicación entre dispositivos a través de red LAN o Wi-Fi interna de la cafetería.

* Compatibilidad con puertos USB para impresoras térmicas.

* Sincronización automática entre terminales mediante peticiones HTTP/HTTPS al servidor.

# 3.3 Interfaces de software

El sistema se conectará con los siguientes componentes de software:

* Base de datos relacional (por ejemplo, MySQL o PostgreSQL):

  * Almacena la información de usuarios, productos, pedidos, facturación e inventarios.

  * Comunicación mediante consultas SQL a través de un ORM (Object Relational Mapping).

* Sistema operativo:

  * Compatible con Windows y Linux para servidores.

  * Compatible con navegadores web modernos (Chrome, Firefox, Edge) en clientes.

* API interna:

  * Proporciona endpoints RESTful para crear, modificar y consultar información (por ejemplo: /api/pedidos, /api/productos).

  * Intercambio de datos en formato JSON.

* Librerías y frameworks:

  * Framework web (por ejemplo, Django, Flask o Laravel).

  * Librerías para exportación de reportes en PDF/Excel.

  * Controladores para impresión térmica.

# 3.4 Interfaces de comunicaciones

El sistema utilizará interfaces de comunicación para permitir la conectividad entre clientes, servidores y dispositivos periféricos.

* Protocolo de comunicación principal:

  * HTTP/HTTPS para intercambio de datos entre la interfaz web y el servidor.

  * Uso de WebSockets para actualización en tiempo real de pedidos en cocina y meseros.

* Servicios de red:

  * Navegadores web como interfaz principal de acceso.

  * Posible integración futura con servicios de correo electrónico para notificaciones de reportes automáticos.

* Seguridad y sincronización:

  * Cifrado SSL/TLS para proteger las comunicaciones.

  * Autenticación mediante tokens de sesión.

  * Mecanismos de sincronización automática en tiempo real entre módulos (por ejemplo, al cambiar estado de un pedido en cocina, se actualiza automáticamente en el panel de mesero y cajero).