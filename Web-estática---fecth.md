# Web estática

Un sitio web estático es un tipo de sitio web que se compone principalmente de páginas web preconstruidas en HTML y CSS que se entregan al usuario final sin cambios. Es "estático" porque el contenido de la página no cambia según las acciones del usuario o las interacciones con la base de datos. A diferencia de los sitios web dinámicos, los sitios web estáticos no requieren bases de datos ni lenguajes de programación del lado del servidor, lo que los hace más simples, rápidos y fáciles de mantener

# Fetch

`fetch()` es una función nativa de JavaScript que se utiliza para realizar solicitudes HTTP a recursos de red y obtener datos. Es una alternativa moderna a la antigua función XMLHttpRequest. 

La función `fetch()` es una promesa que devuelve un objeto de respuesta y se puede utilizar para interactuar con API REST, solicitar datos de bases de datos y muchas otras tareas que involucren la obtención de datos de recursos de red.
La sintaxis básica de la función `fetch()` es la siguiente:

    fetch(url)
      .then(response => response.json())
      .then(data => console.log(data))
      .catch(error => console.error(error));


Aquí, `url` es la dirección del recurso de red que se desea obtener, y la función `fetch()` devuelve una promesa que resuelve en un objeto de respuesta. A continuación, se utilizan los métodos `.then()` y `.catch()` para manejar la **promesa** y obtener los datos del recurso.

La función `fetch()` también acepta un segundo parámetro que es un objeto de opciones con diversas configuraciones, como el método HTTP a utilizar, encabezados personalizados, etc.

## Funcionamiento del fetch:

1.  fetch(): Esta es la función principal del fetch y se utiliza para enviar solicitudes HTTP a una URL y recibir la respuesta en formato de objeto Response.

**Ejemplo de uso:**

	    fetch('https://jsonplaceholder.typicode.com/posts')
		 .then(response => response.json())
	      .then(data => console.log(data));

2.  then(): Esta función se utiliza para manejar la respuesta de una solicitud fetch y puede encadenarse para manejar diferentes respuestas en función del estado de la respuesta.


	     fetch('https://jsonplaceholder.typicode.com/posts') --Ponemos nuestra URL
	    			      .then(response => {
	    			        if (!response.ok) { --Le decimos que si la respuesta no es correcta 
	    			          throw new Error('Error en la solicitud'); --Que saque el mensaje de error. 
	    			        }
	    			        return response.json();
	    			      })
	          .then(data => console.log(data))
	          .catch(error => console.error(error));

3.  catch():  **permite manejar errores de tiempo de ejecución**. Literalmente permite “intentar (try)” ejecutar el código y “atrapar (catch)” errores que pueden ocurrir en él.

	    .catch(error => console.error(error));

4.  Headers(): Esta función se utiliza para manejar los encabezados HTTP de una solicitud fetch.

	    const myHeaders = new Headers();  Creamos un nuevo header
	    myHeaders.append('Tipo-Contenido, 'aplicacion/json');  append() para agregar un encabezado con clave Content-Type y valor 'application/json
	    
	    fetch('https://jsonplaceholder.typicode.com/posts', { --Esto es el link de donde esta nuestra API 
	      method: 'POST',
	      headers: myHeaders,
	      body: JSON.stringify({
	        title: 'Mi nuevo post',
	        body: 'Este es el contenido de mi nuevo post',
	        userId: 1
	      })
	    })
	    .then(response => response.json())
	    .then(data => console.log(data))
	    .catch(error => console.error(error));

5.  Request(): Esta función se utiliza para crear un objeto Request que se puede utilizar en una solicitud fetch.

	    const myRequest = new Request('https://jsonplaceholder.typicode.com/posts', {
	      method: 'POST',
	      body: JSON.stringify({
	        title: 'Mi nuevo post',
	        body: 'Este es el contenido de mi nuevo post',
	        userId: 1
	      }),
	      headers: new Headers({
	        'Content-Type': 'application/json'
	      })
	    });
	    
	    fetch(myRequest)
	    .then(response => response.json())
	    .then(data => console.log(data))
	    .catch(error => console.error(error));
	    
## Un ejemplo de cómo puedes utilizar el método `fetch` de JavaScript para recoger datos de una API externa:

Vamos a recoger información sobre precios de la gasolina utilizando la API pública de precios de combustibles de España: 

    fetch('https://sedeaplicaciones.minetur.gob.es/ServiciosRESTCarburantes/PreciosCarburantes/EstacionesTerrestres/')
      .then(response => response.json())
      .then(data => {
        console.log(data);
        // Aquí puedes utilizar los datos recibidos para hacer lo que necesites
      })
      .catch(error => {
        console.error('Ha ocurrido un error:', error);
      });

Simplemente hacemos una petición HTTP GET a la URL `https://sedeaplicaciones.minetur.gob.es/ServiciosRESTCarburantes/PreciosCarburantes/EstacionesTerrestres/` que devuelve los datos de precios de la gasolina en formato JSON.

Una vez que se recibe la respuesta del servidor, utilizamos el método `json()` para convertir los datos recibidos en formato JSON a un objeto JavaScript. Después, podemos utilizar los datos recibidos en la función `then` para hacer lo que necesitemos con ellos.

En este caso, los datos recibidos incluyen información sobre los precios de la gasolina en distintas estaciones de servicio de España, así como detalles sobre la ubicación de cada estación. Por lo tanto, podrías utilizar esta información para mostrar los precios de la gasolina en una determinada ubicación, por ejemplo.

## Verbos

1.  **GET**: Este método se utiliza para **recuperar recursos de un servidor**. La solicitud GET no tiene cuerpo de solicitud y se utiliza para obtener información del servidor.
All your files and folders are presented as a tree in the file explorer. You can switch from one to another by clicking a file in the tree.

	    fetch('https://jsonplaceholder.typicode.com/posts') .then(response =>  	response.json()) .then(data =>  console.log(data));


2.  **POST**: Este método se utiliza **para enviar datos al servidor para que se procesen**. La solicitud POST tiene un cuerpo de solicitud que contiene los datos que se envían al servidor.

	    fetch('https://jsonplaceholder.typicode.com/posts', {
	      method: 'POST',
	      body: JSON.stringify({
	        title: 'Mi nuevo post',
	        body: 'Este es el contenido de mi nuevo post',
	        userId: 1
	      }),
	      headers: {
	        'Content-type': 'application/json; charset=UTF-8',
	      },
	    })
	    .then(response => response.json())
	    .then(data => console.log(data));

3.  **PUT**: Este método se utiliza **para actualizar recursos existentes en el servidor**. La solicitud PUT tiene un cuerpo de solicitud que contiene los datos actualizados.	

   

	     fetch('https://jsonplaceholder.typicode.com/posts/1', {
	        	  method: 'PUT',
	        	  body: JSON.stringify({
	        	    id: 1,
	        	    title: 'Mi post actualizado',
	        	    body: 'Este es el contenido actualizado de mi post',
	        	    userId: 1
	        	  }),
	        	  headers: {
	        	    'Content-type': 'application/json; charset=UTF-8',
	        	  },
	        	})
	        	.then(response => response.json())
	        	.then(data => console.log(data));


4.  DELETE: Este método se utiliza para **eliminar recursos existentes en el servidor**. La solicitud DELETE no tiene un cuerpo de solicitud y se utiliza para eliminar recursos del servidor.

	    fetch('https://jsonplaceholder.typicode.com/posts/1', {
	      method: 'DELETE',
	    })
	    .then(response => console.log(response.status));


5.  **PATCH**: Este método se utiliza **para actualizar parcialmente** recursos existentes en el servidor. La solicitud PATCH tiene un cuerpo de solicitud que contiene los datos actualizados.

	    fetch('https://jsonplaceholder.typicode.com/posts/1', {
	      method: 'PATCH',
	      body: JSON.stringify({
	        title: 'Mi post actualizado',
	      }),
	      headers: {
	        'Content-type': 'application/json; charset=UTF-8',
	      },
	    })
	    .then(response => response.json())
	    .then(data => console.log(data));

## Funciones Async y Await

Las funciones async y await son herramientas muy útiles para manejar la asincronía en JavaScript de una manera más legible y fácil de entender. En esencia, estas herramientas te permiten escribir código asíncrono de manera síncrona, lo que puede hacer que el código sea mucho más fácil de leer y de mantener.

En una función async, cualquier operación que devuelva una promesa se puede "esperar" usando la palabra clave "await". Cuando se usa await, el hilo de ejecución se detiene en esa línea de código hasta que se resuelve la promesa, y luego continúa con la siguiente línea de código.

Ejemplo:

	    // Definimos una función asíncrona llamada "fetchData"
	    async function fetchData() {
	      // Usamos la palabra clave "await" para esperar a que se resuelva la promesa de la función fetch()
	      const response = await fetch('https://jsonplaceholder.typicode.com/users');
	      // Usamos la palabra clave "await" para esperar a que se convierta la respuesta en un objeto JSON
	      const data = await response.json();
	      // Devolvemos los datos como resultado de la función
	      return data;
	    }
	    
	    // Llamamos a la función fetchData() y manejamos el resultado como una promesa usando "then" y "catch"
	    fetchData()
	      .then(data => console.log(data))
	      .catch(error => console.log(error));

## "Promise" o promesa 
En JavaScript, un "promise" o promesa es un objeto que representa la eventual finalización (o falla) de una operación asíncrona y que se utiliza para manejar la asincronía en el código.

Un promise tiene tres estados posibles:

1.  Pendiente (pending): La promesa aún no se ha cumplido ni rechazado.
2.  Cumplida (fulfilled): La promesa se ha cumplido satisfactoriamente y se devuelve el resultado deseado.
3.  Rechazada (rejected): La promesa ha fallado y se devuelve un error.

Ejemplo:

    // Definimos una función que devuelve una promesa
    function getTodos() {
      return new Promise((resolve, reject) => {
        // Realizamos una petición HTTP con fetch()
        fetch('https://jsonplaceholder.typicode.com/todos')
          // Si la petición es exitosa, convertimos la respuesta a formato JSON
          .then(response => response.json())
          // Si la conversión a JSON es exitosa, resolvemos la promesa con los datos
          .then(data => resolve(data))
          // Si algo falla, rechazamos la promesa con el error
          .catch(error => reject(error));
      });
    }
    
    // Llamamos a la función getTodos() y manejamos la promesa resultante
    getTodos()
      .then(data => console.log(data))
      .catch(error => console.log(error));


