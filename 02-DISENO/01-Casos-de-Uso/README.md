# Casos de uso – Conexión Fast
 
Diagrama de casos de uso y documentación en formato extendido, derivados de las historias de usuario del proyecto. Cada caso indica la historia de la que sale.
 
---
 
## 1. Actores
 
| Actor | Descripción |
|---|---|
| **Usuario** | Actor abstracto. Representa a cualquier persona que usa la plataforma. Agrupa lo que comparten los dos roles: registrarse e iniciar sesión. |
| **Cliente / Mecánico** | Persona o taller que busca repuestos para una reparación. Busca, compara precios, reserva piezas, chatea con el proveedor y recibe notificaciones de disponibilidad. |
| **Proveedor / Taller** | Local o proveedor de repuestos. Publica piezas, importa su inventario por Excel o CSV y responde en el chat. |
 

---
 
## 2. Diagrama de casos de uso
 
*Figura 1. Diagrama de casos de uso de Conexión Fast. Cliente / Mecánico y Proveedor / Taller son especializaciones del actor Usuario.*
 
---
 
## 3. Resumen de casos de uso
 
| ID | Caso de uso | Actor principal | Historia | Prioridad |
|---|---|---|---|---|
| CU-01 | Registrarse | Usuario | HU-1 (RF-1) | Alta |
| CU-02 | Iniciar sesión | Usuario | HU-2 (RF-2) | Alta |
| CU-03 | Publicar pieza | Proveedor / Taller | HU-3 (RF-3) | Media |
| CU-04 | Importar inventario por Excel o CSV | Proveedor / Taller | HU-4 (RF-4) | Alta |
| CU-05 | Buscar y visualizar repuestos | Cliente / Mecánico | HU-6 (RF-6) | Media |
| CU-06 | Comparar precios | Cliente / Mecánico | HU-5 (RF-5) | Baja |
| CU-07 | Reservar o solicitar pieza | Cliente / Mecánico | HU-7 (RF-7) | Media |
| CU-08 | Chatear con el proveedor | Cliente / Mecánico | HU-8 (RF-8) | Media |
| CU-09 | Recibir notificación de disponibilidad | Cliente / Mecánico | HU-9 (RF-9) | Baja |
 
**Nota sobre el orden:** CU-05 (buscar) aparece antes que CU-06 (comparar precios) aunque HU-6 va después de HU-5. Es intencional: para comparar precios primero hay que haber buscado la pieza, por eso CU-06 requiere CU-05.
 
---
 
## 4. Documentación extendida
 
Se usa el formato de caso de uso extendido: actores, precondiciones, disparador, flujo principal, flujos alternos y postcondiciones.
 
### CU-01 · Registrarse
 
| Campo | Contenido |
|---|---|
| **Identificador** | CU-01 |
| **Nombre** | Registrarse |
| **Historia de usuario** | HU-1 (RF-1) |
| **Actor principal** | Usuario (persona nueva) |
| **Actores secundarios** | Ninguno |
| **Descripción** | Permite a una persona nueva crear una cuenta indicando su tipo de usuario, para acceder a las funciones de su rol. |
| **Precondiciones** | La persona no tiene una cuenta registrada. La persona tiene acceso a la plataforma. |
| **Disparador** | La persona selecciona la opción «Registrarse». |
| **Flujo principal** | 1. El actor abre la plataforma y selecciona «Registrarse». 2. El sistema muestra el formulario de registro (nombre, correo, contraseña y tipo de usuario). 3. El actor diligencia los datos y elige su tipo de usuario: mecánico/cliente o proveedor/taller. 4. El sistema valida los datos. 5. El sistema encripta la contraseña y crea la cuenta con el rol elegido. 6. El sistema confirma el registro. |
| **Flujos alternos** | A1. Correo ya registrado: el sistema informa que el correo ya existe y vuelve al paso 3. A2. Datos incompletos o inválidos: el sistema indica los campos con error y vuelve al paso 3. |
| **Postcondiciones** | La cuenta queda creada con el rol asignado y el actor puede iniciar sesión. |
| **Relaciones y observaciones** | RNF asociado: HU-NF-1 (contraseña y correo encriptados). |
 
### CU-02 · Iniciar sesión
 
| Campo | Contenido |
|---|---|
| **Identificador** | CU-02 |
| **Nombre** | Iniciar sesión |
| **Historia de usuario** | HU-2 (RF-2) |
| **Actor principal** | Usuario |
| **Actores secundarios** | Ninguno |
| **Descripción** | Permite a un usuario registrado ingresar con su correo y contraseña y ver solo las funciones de su rol. |
| **Precondiciones** | El usuario tiene una cuenta registrada (CU-01). |
| **Disparador** | El usuario selecciona la opción «Iniciar sesión». |
| **Flujo principal** | 1. El actor selecciona «Iniciar sesión». 2. El sistema muestra el formulario de acceso (correo y contraseña). 3. El actor ingresa sus credenciales. 4. El sistema valida los datos. 5. El sistema permite el acceso y muestra únicamente las funciones del rol asignado. |
| **Flujos alternos** | A1. Credenciales inválidas: el sistema muestra un mensaje de error, no da acceso y vuelve al paso 3. A2. Campos vacíos: el sistema pide completar los datos y vuelve al paso 3. |
| **Postcondiciones** | El usuario queda con la sesión iniciada y ve las funciones de su rol. |
| **Relaciones y observaciones** | Es precondición de los casos CU-03 a CU-09. |
 
### CU-03 · Publicar pieza
 
| Campo | Contenido |
|---|---|
| **Identificador** | CU-03 |
| **Nombre** | Publicar pieza |
| **Historia de usuario** | HU-3 (RF-3) |
| **Actor principal** | Proveedor / Taller |
| **Actores secundarios** | Ninguno |
| **Descripción** | Permite a un proveedor registrar y publicar una pieza para mostrar su inventario disponible. |
| **Precondiciones** | El proveedor tiene la sesión iniciada (CU-02). |
| **Disparador** | El proveedor selecciona «Publicar pieza». |
| **Flujo principal** | 1. El actor selecciona «Publicar pieza». 2. El sistema muestra el formulario (nombre, precio y ubicación del local). 3. El actor ingresa los datos de la pieza. 4. El sistema valida los datos. 5. El sistema guarda y publica la pieza. 6. El sistema confirma la publicación. |
| **Flujos alternos** | A1. Datos incompletos o precio inválido: el sistema indica el error y vuelve al paso 3. |
| **Postcondiciones** | La pieza queda visible en el catálogo para los clientes y mecánicos. |
| **Relaciones y observaciones** | RNF asociado: HU-NF-3 (publicación en máximo 10 segundos). |
 
### CU-04 · Importar inventario por Excel o CSV
 
| Campo | Contenido |
|---|---|
| **Identificador** | CU-04 |
| **Nombre** | Importar inventario por Excel o CSV |
| **Historia de usuario** | HU-4 (RF-4) |
| **Actor principal** | Proveedor / Taller |
| **Actores secundarios** | Ninguno |
| **Descripción** | Permite a un proveedor actualizar su inventario cargando un archivo Excel o CSV con su lista de piezas, sin registrarlas una por una. |
| **Precondiciones** | El proveedor tiene la sesión iniciada (CU-02). El proveedor tiene un archivo Excel o CSV con la lista de piezas. |
| **Disparador** | El proveedor selecciona «Importar inventario». |
| **Flujo principal** | 1. El actor selecciona «Importar inventario». 2. El sistema solicita el archivo. 3. El actor selecciona y carga el archivo. 4. El sistema valida el formato y las columnas. 5. El sistema procesa el archivo y actualiza el inventario. 6. El sistema muestra un resumen de las piezas agregadas y actualizadas. |
| **Flujos alternos** | A1. Formato no válido (no es Excel ni CSV): el sistema rechaza el archivo e informa el motivo. A2. Filas con errores: el sistema importa las filas válidas y reporta las que fallaron. |
| **Postcondiciones** | El inventario del proveedor queda actualizado y visible en el catálogo. |
| **Relaciones y observaciones** | Al cambiar el stock, puede disparar CU-09 para los usuarios con alerta activa. |
 
### CU-05 · Buscar y visualizar repuestos
 
| Campo | Contenido |
|---|---|
| **Identificador** | CU-05 |
| **Nombre** | Buscar y visualizar repuestos |
| **Historia de usuario** | HU-6 (RF-6) |
| **Actor principal** | Cliente / Mecánico |
| **Actores secundarios** | Ninguno |
| **Descripción** | Permite buscar repuestos por nombre, precio, referencia o categoría y ver los resultados disponibles. |
| **Precondiciones** | El usuario tiene la sesión iniciada (CU-02). Existen piezas publicadas en el catálogo. |
| **Disparador** | El usuario ingresa al buscador. |
| **Flujo principal** | 1. El actor ingresa un criterio de búsqueda (nombre, precio, referencia o categoría). 2. El sistema consulta el catálogo. 3. El sistema muestra la lista de resultados con nombre, precio, proveedor y ubicación. 4. El actor selecciona un repuesto para ver su detalle. |
| **Flujos alternos** | A1. Sin resultados: el sistema informa que no se encontraron piezas y sugiere cambiar el criterio. |
| **Postcondiciones** | El actor visualiza el repuesto que buscaba. |
| **Relaciones y observaciones** | RNF asociado: HU-NF-4 (catálogo en máximo 8 segundos). Extendido por CU-06. |
 
### CU-06 · Comparar precios
 
| Campo | Contenido |
|---|---|
| **Identificador** | CU-06 |
| **Nombre** | Comparar precios |
| **Historia de usuario** | HU-5 (RF-5) |
| **Actor principal** | Cliente / Mecánico |
| **Actores secundarios** | Ninguno |
| **Descripción** | Permite ver un listado comparativo de los precios que ofrecen distintos proveedores por la misma pieza. |
| **Precondiciones** | El usuario tiene la sesión iniciada (CU-02). El usuario ya buscó una pieza (CU-05) y hay resultados. |
| **Disparador** | El usuario selecciona «Comparar precios» desde los resultados. |
| **Flujo principal** | 1. El actor selecciona «Comparar precios». 2. El sistema agrupa las ofertas de la misma pieza. 3. El sistema muestra el listado con el precio y la ubicación de cada proveedor. 4. El actor ordena o filtra por cercanía o por costo. 5. El sistema reordena el listado. |
| **Flujos alternos** | A1. Un solo proveedor tiene la pieza: el sistema muestra esa oferta e informa que no hay más para comparar. |
| **Postcondiciones** | El actor identifica la mejor opción por precio y cercanía. |
| **Relaciones y observaciones** | Extiende CU-05 («extend»). Por eso HU-5 / RF-5 requieren HU-6 / RF-6. |
 
### CU-07 · Reservar o solicitar pieza
 
| Campo | Contenido |
|---|---|
| **Identificador** | CU-07 |
| **Nombre** | Reservar o solicitar pieza |
| **Historia de usuario** | HU-7 (RF-7) |
| **Actor principal** | Cliente / Mecánico |
| **Actores secundarios** | Proveedor / Taller (recibe la solicitud) |
| **Descripción** | Permite reservar o solicitar un repuesto directamente desde la plataforma, para asegurar su disponibilidad antes de desplazarse. |
| **Precondiciones** | El usuario tiene la sesión iniciada (CU-02). El usuario seleccionó un repuesto disponible (CU-05). |
| **Disparador** | El usuario selecciona «Reservar» o «Solicitar» en un repuesto. |
| **Flujo principal** | 1. El actor selecciona «Reservar» o «Solicitar» en el repuesto. 2. El sistema muestra el resumen (pieza, precio y proveedor). 3. El actor confirma la solicitud. 4. El sistema registra el pedido con estado «Solicitado». 5. El sistema genera el comprobante o notificación de la reserva. 6. El sistema avisa al proveedor de la nueva solicitud. |
| **Flujos alternos** | A1. La pieza se agotó antes de confirmar: el sistema informa y ofrece activar la alerta de disponibilidad (CU-09). A2. El actor cancela: no se registra ninguna solicitud. |
| **Postcondiciones** | El pedido queda registrado, el estado se actualiza y el actor recibe su comprobante. |
| **Relaciones y observaciones** | Parte de CU-05; puede ofrecer CU-09. |
 
### CU-08 · Chatear con el proveedor
 
| Campo | Contenido |
|---|---|
| **Identificador** | CU-08 |
| **Nombre** | Chatear con el proveedor |
| **Historia de usuario** | HU-8 (RF-8) |
| **Actor principal** | Cliente / Mecánico |
| **Actores secundarios** | Proveedor / Taller |
| **Descripción** | Permite la comunicación en tiempo real entre el cliente o mecánico y el proveedor, para resolver dudas de compatibilidad y coordinar la recolección. |
| **Precondiciones** | Ambos usuarios tienen cuenta (CU-01). El cliente o mecánico tiene la sesión iniciada (CU-02). |
| **Disparador** | El cliente o mecánico selecciona «Chat» desde la ficha de un repuesto o de un proveedor. |
| **Flujo principal** | 1. El actor selecciona «Chat» desde la ficha del repuesto o del proveedor. 2. El sistema abre la conversación. 3. El actor escribe y envía un mensaje. 4. El sistema entrega el mensaje en tiempo real. 5. El proveedor recibe la notificación y lee el mensaje. 6. El proveedor responde y el actor recibe la respuesta. |
| **Flujos alternos** | A1. Proveedor sin conexión: el mensaje queda guardado y se entrega cuando el proveedor ingresa. A2. Mensaje vacío: el sistema no lo envía. |
| **Postcondiciones** | La conversación queda guardada y ambas partes pueden continuar. |
| **Relaciones y observaciones** | Se inicia desde CU-05. |
 
### CU-09 · Recibir notificación de disponibilidad
 
| Campo | Contenido |
|---|---|
| **Identificador** | CU-09 |
| **Nombre** | Recibir notificación de disponibilidad |
| **Historia de usuario** | HU-9 (RF-9) |
| **Actor principal** | Cliente / Mecánico |
| **Actores secundarios** | Proveedor / Taller (actualiza el stock) |
| **Descripción** | Avisa automáticamente al usuario cuando un repuesto agotado o solicitado vuelve a estar disponible, para no retrasar la reparación. |
| **Precondiciones** | El usuario tiene la sesión iniciada (CU-02). El usuario marcó un repuesto agotado o solicitado para recibir alertas. |
| **Disparador** | El proveedor actualiza el stock del repuesto (CU-03 o CU-04). |
| **Flujo principal** | 1. El actor marca el repuesto agotado con la opción «Avisarme». 2. El sistema registra la alerta. 3. El proveedor actualiza el stock del repuesto. 4. El sistema detecta que el repuesto tiene existencias. 5. El sistema envía la notificación al usuario. 6. El actor ve la notificación y puede ir al repuesto para reservarlo (CU-07). |
| **Flujos alternos** | A1. El actor cancela la alerta antes de que haya stock: el sistema no envía notificación. |
| **Postcondiciones** | El usuario queda informado de que el repuesto está disponible. |
| **Relaciones y observaciones** | La dispara la actualización de stock de CU-03 o CU-04 y se ofrece desde CU-07. Por eso HU-9 / RF-9 requieren HU-7 / RF-7. |
 

 

 
