# Node.js y Express

## Node.js

### Instalación
La instalación es bastante simple, tan solo     deberemos ir a la web oficial de [ Node.js](https://nodejs.org/en/download/) y a continuación descargar la Long Time Suport (LTS) version que corresponda a nuestro sistema. 

<img src="https://i.imgur.com/H5FdeC7.png" alt="Alt text" width="600px">

Ejecutamos la descarga e instalamos. Una vez que hayamos instalado Node, debería salirnos listado en las variables de entorno:

<img src="https://i.imgur.com/3HB8Jdx.png" alt="Alt text" width="600px">

Una vez hecho esto podremos ejecutar comandas en terminal con la nomenglatura de Node "npm" y "npx".

## Express
### Instalación
Deberemos ir a la páginia oficial de [Express](https://expressjs.com/es/) para poder ver el proceso de [instalación](https://expressjs.com/es/starter/installing.html):

<img src="https://i.imgur.com/e1MFsQE.png" alt="Alt text" width="600px">
<img src="https://i.imgur.com/grCRcRx.png" alt="Alt text" width="600px">

Una vez revisada la documentación, procedemos a hacer el npm init. Nos preguntarán diferentes configuraciones y datos como podemos ver:

<img src="https://i.imgur.com/wSkeIyT.png" alt="Alt text" width="600px">


Una vez hecho esto tendremos generado un documento package.json y deberíamos tener algo así:

<img src="https://i.imgur.com/H10D5gX.png" alt="Alt text" width="600px">

Ahora procedemos a instalar express por terminal, con el comando ***npm install express --save***. Esto creará una carpeta de node módules, que es la que contiene toda la funcionalidad de cualquier framework, plugin o componente que use el gestor de paquetes de node. Si hacemos un ***npm i*** o *npm install* actualizaremos todos los paquetes dentro del node modules. 

Llegados a este punto, creamos un index.js (que es el que hemos especificado al hacer el ***npm init***) y podremos empezar a probar la funcionalidad del framework.

### Generación de esqueleto

Para una instalación básica ya hemos visto cómo poder hacerlo, pero en realidad necesitamos una estructura de carpetas que casi siempre se repetirá y consta de bastantes más de las que tenemos con la aplicación inicial.

Para ello volvemos a la raíz del proyecto y deberemos ejecutar el comando ***express --no-view myapp***. Esto creará un proyecto con una estructura básica. Hay que recordar que el proyecto debe llevar los node_modules instalados (***npm i***) 

<p align="center">
<img src="https://i.imgur.com/nz5mad6.png" alt="Alt text" width="200px">
</p>

Como podemos ver, la estructura es bastante más amplia de lo que era y con esto ya podemos empezar a entender el resto de funcionalidades que debremos emplear para dar el servicio a nuestra aplicación.

### Direccionamiento

Para poder obtener cualquier tipo de dato necesitaremos hacer consultas. Pero, ¿cómo podemos hacerlo desde la parte del cliente, pasando por la parte del servidor? La respuesta es a través del direccionamiento. Este necesita una URI y un método, y según estos dos, se realizarán unas acciones u otras.

La sintaxis básica es

    app.METHOD(PATH, HANDLER)

dónde explicamos cada uno:

1. App es una instancia de express.
2. METHOD es un método de solicitud HTTP. Puede ser, según los standards: **GET**, **POST**, **PUT**, **DELETE**
3. PATH es una vía de acceso en el servidor. Por ejemplo 
4. HANDLER es la función que se ejecuta cuando se correlaciona la ruta. En esta encontraremos el response, que es la respuesta que desearemos obtener.

Pondremos un ejemplo de uno de ellos para ver cómo funciona:

```javascript
app.get('/', function (req, res) {
  res.send('Hello World!');
});
```

### Integración en la BBDD

Para utilizar una integración a la base de datos deberemos instalar un módulo por npm. Para cada tipo de base de datos deberemos instalar un módulo diferente definido [aquí](https://expressjs.com/es/guide/database-integration.html#postgres). 

En nuestro caso querremos hacer la integración en PostgreSQL por lo tanto, la instalación será con el comando ***npm install pg-promise***.

Para usar la conexión deberemos almacenar en una variable un require del módulo ***pg-promise***. Una vez declarada esa variable, deberemos asociar la base de datos e insertarla ene otra variable. 

Una vez hecho esto, haremos uso de la segunda variable que llamaba ala base de datos y podremos ejecutar las funciones de consulta a nuestra base de datos:

```javascript
var pgp = require("pg-promise")(/*options*/);
var db = pgp("postgres://username:password@host:port/database");

db.one("SELECT $1 AS value", 123)
    .then(function (data) {
        console.log("DATA:", data.value);
    })
    .catch(function (error) {
        console.log("ERROR:", error);
    });
```

### Uso básico
Para utilizar las funciones de express, necesitaremos importar el módulo de express y almacenar en una variable las funciones de express. Después ya podremos utilizar sus funciones a partir de la variable declarada:

```javascript
const express = require('express');
const app = express();


app.get('/' (req, res, next)=>{
    console.log('Llega aquí')
})
```

### Declaración y uso de variables

Tenemos dos métodos de express que se llaman ***set*** y ***get***, con ellos podremos insertar strings, enteros, objetos... y utilizarlos cuando requiramos. Es una buena práctica encapsular el puerto por ejemplo, así si en algún momento lo cambiamos, allá donde lo requiramos, cambiará automáicamente:

```javascript
app.set('puerto', 3000);

app.listen(app.get('puerto'), () => {
    console.log('Port running on ', app.get('port'));
})
```

### Middlewares

Los **middlewares** son funciones que se ejecutan antes de pasar al enrutamiento para comprobar múltiples cosas, antes de entrar en los enrutamientos. Con esto podemos prevenir, por ejemplo, que nos renderice determinadas páginas si no obtenemos los datos necesarios, o redirigir a una página si la ruta no es correcta... Uno de los más interesantes es el **Json**, que nos permitirá formatear objetos en json si estos pasan por el enrutador. Para utilizarlos, debemos utilizar la función **app.use()** y especificar en el parámetro el middleware a utilizar:

```javascript
function logger(req, res, next) {
    console.log(`Route received: ${req.protocol}://${req.get('host')}${req.originalUrl}`);
    next();
}

//Middlewares
app.use(express.json());
app.use(logger);

```
Por último explicaremos los diferentes parámetros y funciones. Next sirve para que si un middleware ha entrado en la función, ejecute la función y si encuentra **next()**, esta continuará a la dirección del enrutamiento que tenía asignada. Si no lo hacemos, nunca accederá a la dirección de la ruta.

El parámetro **req** nos sirve para obtener información de la ruta. Como podemos observar en el ejemplo, de **req** accedemos a **protocol**, hacemos un **get('host')** y **originalUrl**. **Protocol**, será el método utilizado (GET, POST...), el **get('host')**, nos dará la raíz del enrutamiento, en nuestro caso, localhost y **originalurl** nos devolverá el path tal que así:

<img src="https://i.imgur.com/O9pBbHZ.png" alt="Alt text" width="200px">

Dejamos un esquema para entender las partes de una ruta:

<img src="https://i.imgur.com/9dV2Mwl.png" alt="Alt text" width="600px">

### Acceso a documentos estáticos

Los documentos **html**, **css** y **javascript**, normalmente no van a cambiar y en caso de hacerlo, lo interesante es poder hacerlo desde el mismo proyecto. Para poder interactuar con el código que recibimos, a veces querremos utilizar algún gestor de templating como [EJS](https://ejs.co/) o [Pug](https://pugjs.org/api/getting-started.html), aunque hay un listado interminable de ellos, que podemos encontrar en la propia documentación de express [aquí](https://expressjs.com/en/resources/template-engines.html).

Una vez entendemos esto, explicaremos cómo apuntar a uan carpeta concreta a la que podremos requerir y usar nuestros propios recursos estáticos.

Para ello deberemos utilizar el **app.use('public')**, donde public es en nombre de la carpeta donde querremos acceder. La crearemos al mismo nivel que el **node_modules**. Dentro crearemos nuestro **html**, **css** y **javascript** y al acceder a la ruta **'/'**, automáticamente nos cargará el **html** que llamaremos **index.js**.

```javascript
app.use(express.static('public'));
```

<img src="https://i.imgur.com/EhQlwAa.png" alt="Alt text" width="600px">

### Funciones

Express tiene múltiples funciones y siempre las llamaremos a partir de la variable que hayamos declarado, en nuestro caso **app**. Para ver el listado de todas las funciones y entenderlas, podremos acceder [aquí](https://expressjs.com/es/4x/api.html#app).

Las más importantes son:

    1. Send: para enviar como respuesta a la petición. Puede ser cualquier tipo de dato, pero normalmente será un **JSON**. Lo deberemos hacer con el parámetro res. Si lo devolvemos a secas, nos pintará en la dirección del localhost, lo devuelto. Si lo pasamos por un postman, nos devolverá ese contenido: 
    
```javascript
app.get('/usuario/1', function (req, res) {
    res.send({usuario: "Pepito", Apellido: "Urruaga"});
})
```
    2. GET, POST, PUT, DELETE. Cómo ya hemos comentado antes, son los métodos básicos para ejecutar las acciones necesarias de un flujo de aplicación.

    3. All: con este método, podremos ejecutar una funcionalidad para todas las rutas que conincidan con el primer parámetro del método en su path. Como en el middleware, debremos especificar si una vez ejecutado el código de la función, continuamos con la ruta escrita. De este modo podemos controlar todas las rutas que provengan del mismo path:

```javascript
app.all('/usuario', function (req, res, next) {
  console.log('Accessing to users');
  next();
})

app.get('/usuario/1', function (req, res) {
    res.send({usuario: "Pepito", Apellido: "Urruaga"});
})

app.put('/usuario/1', function (req, res) {
    res.send("<h1>Usuario actualizado</h1>");
})
```

En este ejemplo, tanto si accedemos al usuario con id 1, como si actualizamos lo que sea de un usuario, obtendremos un log que diga **'Accessing to users'**.

### Acceder a parámetros de una ruta

Para acceder a parámetros de una ruta, deberemos utilizar el parámetro **req** y acceder a paramos y el nombre del path. Por ejemplo, si tenemos la url "localhost:3000/users/1" porque queremos acceder al id número 1 que corresponda a un usuario, debremos hacer un **req.params.id**:

```javascript
app.get('/usuario/:id', function (req, res) {
    res.send(`This is the user id ${req.params.id}`);
})
```



