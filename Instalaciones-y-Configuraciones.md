## **Instalación y Configuración Inicial**

Para crear nuestra base de datos debemos tener instalado **Node y MongoDB**.

Nuestro primer paso es clonar el proyecto desde el repositorio de GitHub.
 
Dentro del directorio del proyecto, verificamos que exista el archivo **package.json**. Este archivo contiene una lista de dependencias necesarias para el proyecto. Para instalar todas estas dependencias ejecutamos el siguiente comando:

![image](https://github.com/CodeSystem2022/LosCodificadores-Ecommerce/assets/111668152/5cd02c21-d9c1-4626-a5e1-1d99d6903335)

Este comando leerá el archivo package.json y descargará e instalará automáticamente todas las dependencias listadas en el proyecto. Es importante destacar que esto solo instalará las dependencias que ya están especificadas en el archivo package.json, por lo que no se descargarán dependencias adicionales.

## **Creación del Modelo de Datos**

Definimos un modelo de datos para nuestros productos dentro de **Product.js** dentro del directorio llamado **models** . 

Configuramos Mongoose para que utilice la promesa global de Node.js en lugar de una implementación de promesas específica. Esto asegura que Mongoose trabaje de manera consistente con el entorno de Node.js y con las promesas en operaciones asincrónicas, como las operaciones de base de datos, dentro de la aplicación.

![image](https://github.com/CodeSystem2022/LosCodificadores-Ecommerce/assets/111668152/53e77e08-68d2-4cb8-ad1c-bc1e15d61188)

Definimos el esquema para el modelo de datos **Product** cuyas propiedades son: 

**title**: Una cadena de texto que representa el título del producto. Es un campo obligatorio (required: true).

**price**: Un número en formato de cadena que representa el precio del producto. Tiene un valor predeterminado de 0, es obligatorio (required: true) y se le aplica la opción trim: true para eliminar espacios en blanco innecesarios alrededor del valor.

**category**: Una cadena de texto que representa la categoría del producto. Es un campo obligatorio (required: true).

**offer**: Un campo booleano que puede indicar si el producto está en oferta o no.

**images**: Un arreglo de cadenas de texto que almacena las URL de las imágenes asociadas al producto.

**stock**: Un número que representa la cantidad de unidades disponibles en stock. Es un campo obligatorio (required: true).

**description**: Una cadena de texto que almacena una descripción del producto. Se le aplica la opción trim: true para eliminar espacios en blanco innecesarios.

**createdAt**: Una cadena de texto que se utiliza para almacenar la fecha de creación del producto. No se define como obligatorio.

![image](https://github.com/CodeSystem2022/LosCodificadores-Ecommerce/assets/111668152/e3f8652d-b328-44f7-bde3-1227860252be)

Finalmente, definimos un índice de texto completo en el campo **title** del modelo **Product** que permitirá realizar búsquedas de texto eficientes. 

![image](https://github.com/CodeSystem2022/LosCodificadores-Ecommerce/assets/111668152/b11a8e8d-c652-4869-9db4-0b40e5c403a5)

Además se exporta el modelo **Product**, lo que permite usarlo en otras partes de la aplicación para interactuar con la base de datos  y realizar operaciones como crear, leer, actualizar y eliminar productos en la colección **Product**.

![image](https://github.com/CodeSystem2022/LosCodificadores-Ecommerce/assets/111668152/51828cab-6433-4f1d-b73d-ade0c0ee6351)

## **Configuración de la Conexión de la Base de Datos**

Para configurar la conexión a la base de datos creamos un archivo llamado **db.js** que será el punto de entrada de la aplicación. En este código se establece la conexión a la base de datos.

Comenzamos importando la biblioteca **mongoose**.

![image](https://github.com/CodeSystem2022/LosCodificadores-Ecommerce/assets/111668152/847a1193-09ea-49cc-a24b-7d62fdc30219)

Se establece la conexión a la base de datos utilizando el método **connect** de mongoose. 

Se proporciona la URL de conexión a la base de datos como argumento, la cual  debe contener el nombre de usuario y la contraseña para acceder a dicha base de datos, así como la dirección del servidor MongoDB. 

La opción { useNewUrlParser: true } se utiliza para evitar advertencias relacionadas con la configuración del analizador de URL. 

![image](https://github.com/CodeSystem2022/LosCodificadores-Ecommerce/assets/111668152/6d392bcb-6448-42e1-addb-f5964691541c)

Agregamos un controlador de eventos para el evento **‘error’** de la conexión de mongoose y si hay un error durante la conexión se mostrará un mensaje en la consola: 

![image](https://github.com/CodeSystem2022/LosCodificadores-Ecommerce/assets/111668152/d4adbd82-4d96-47dd-a79b-60b15dd79634)

Se requiere el archivo que define el esquema y modelo de datos para los productos en la base de datos. Esto se hace para poder interactuar con la colección de productos.

![image](https://github.com/CodeSystem2022/LosCodificadores-Ecommerce/assets/111668152/86fb5b84-7c19-430f-9bd1-2458c61ad5c9)






