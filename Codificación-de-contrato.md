Primero nos adentraremos en nuestro ubuntu en el cual escribiremos sudo apt-get isntall
nodejs para poder instalar el node js lo cual es primordial para la ejecucion de del contrato
inteligente

![image](https://user-images.githubusercontent.com/79929354/172966452-8ef3e930-07b5-4106-a3b7-216ebdd60e4f.png)

Como no quiere instalar aun el node js actualizaremos el ubuntu y sus componentes,
además nos ayudara a que no hayan errores dentro del codigo

![image](https://user-images.githubusercontent.com/79929354/172966500-9091a512-9367-418a-b432-36000df4d6b9.png)

Cuando se hayan descargado los paquetes ahora podremos instalar el nodejs con sudo
apt-get install nodejs

![image](https://user-images.githubusercontent.com/79929354/172966552-df4443ef-8930-4dfd-9465-39ea64b36396.png)

Una vez instalada el nodejs instalaremos npm que nos ayudara a instalar otros software
que tendremos en el futuro

![image](https://user-images.githubusercontent.com/79929354/172966584-85ca900a-e190-4f88-8a6b-76ac17e976c6.png)

![image](https://user-images.githubusercontent.com/79929354/172966651-89a144e3-ba46-4eed-a055-7da647c73a12.png)

Instalamos yarn con sudo npm install -g yarn y por ultimo near cli con sudo npm install -g
near cli

![image](https://user-images.githubusercontent.com/79929354/172966682-e735c308-4e96-4cb8-b577-3f0a402f6b6c.png)

![image](https://user-images.githubusercontent.com/79929354/172966724-3ec594ee-5d8b-4f7d-9c5f-8f983efbe0dc.png)

Nota: al instalar el nodejs se instala una versión de 10.0 pero para la practica se necesita
una versión mínima de 12 por lo que forzaremos la actualización.

![image](https://user-images.githubusercontent.com/79929354/172966772-ed046094-19e8-44a6-8053-419c119b5cc2.png)

![image](https://user-images.githubusercontent.com/79929354/172966795-c1836f99-8dac-4ab4-b846-5c50e75eb814.png)

Clonamos el repositorio en la terminal el cual alberga un contrato inteligente

![image](https://user-images.githubusercontent.com/79929354/172966845-a906085a-b1e8-4232-a8bc-3c2a185ce89b.png)

Además, ingresamos a root e igresamo a la carpeta con cd 

![image](https://user-images.githubusercontent.com/79929354/172966878-d09e0e7d-41a7-4199-b2c2-b2d4ea781955.png)

Le instalamos componentes con yarn install y verificamos que funcionen las funciones del
contrato con yarn test yarn test, si parecen con ping en ms entonces el contrato funciona
exitosamente

![image](https://user-images.githubusercontent.com/79929354/172966910-6bb66d6f-bc95-41a4-90e5-6e304738ae39.png)

Escribimos yarn build para construir el contrato

![image](https://user-images.githubusercontent.com/79929354/172966939-53e5f5c5-2151-42ae-9d9c-87c2b6a27f2e.png)

Ahora conectaremos nuestra billeterea near testnet con near login

![image](https://user-images.githubusercontent.com/79929354/172966967-a6397877-a887-4670-ba4b-b6a88cd5b091.png)

Nos abrirá el explorador para dar los permisos de poder entrar al contrato

![image](https://user-images.githubusercontent.com/79929354/172967007-779affb2-c938-43b0-9d00-02838187ac64.png)

Conectamos la billetera con el contrato con near deploy

![image](https://user-images.githubusercontent.com/79929354/172967068-9d0ba9dd-76bb-4ac2-a08b-d4d28169cf0f.png)

Si ejecutamos una función que tiene como la de sayMyName nos da como resultado
nuestro nombre de la wallet conectada

![image](https://user-images.githubusercontent.com/79929354/172967125-504bad2c-f8c7-464c-bcb7-509a207df839.png)

EDITAR CONTRATO INTELIGENTE
Solo queda editar un contrato inteligente para eso abrimos visual studio code

![image](https://user-images.githubusercontent.com/79929354/172967164-13eb404b-4063-4090-84c0-b806605bb5e6.png)

Dentro de visual studio clonamos el repositorio a editar

![image](https://user-images.githubusercontent.com/79929354/172967215-c147878a-e6dc-4b94-a609-a80bcbddfdc8.png)

Cuando termine de clonar abriremos la carpeta y buscamos el main donde se aloje la
función a querer modificar

![image](https://user-images.githubusercontent.com/79929354/172967277-a96f8117-f48c-45a4-a4fb-7e42f6d5f058.png)

![image](https://user-images.githubusercontent.com/79929354/172967317-7feeba5f-ed88-4ae5-a8e6-928f93957d05.png)

Lo que quermos modificar será la función sayHello

![image](https://user-images.githubusercontent.com/79929354/172967363-3213d1b1-79f3-4784-b069-751f9c30b51d.png)

Cuando llamamos esa función nos retornara Hello!

![image](https://user-images.githubusercontent.com/79929354/172967400-a7ba141b-40c1-494b-b8f2-bdd851633a1e.png)

¡Modificamos la funcion para que nos retorne ahora Hola mundooo!

![image](https://user-images.githubusercontent.com/79929354/172967435-12fc2264-4efa-4521-a83b-84be475f1091.png)

El contrato modificado lo subimos en un nuevo repositorio 

![image](https://user-images.githubusercontent.com/79929354/172967470-c7e83b22-b5f6-4f3b-827f-3a13b0d55952.png)

Y cuando se vuelve a ejecutar cambio el mensaje de salida a como le habíamos puesto
antes
ahora retorna Hola mundooo!

![image](https://user-images.githubusercontent.com/79929354/172967517-ef30a2ef-4388-40f9-b79b-36a6f6daefbe.png)

RESULTADOS
1. Ejecución function showYouKnow()

![image](https://user-images.githubusercontent.com/79929354/172967570-313947c9-e955-4f05-93ee-612b4f5cf9da.png)

2. Ejecución function sayHello()

![image](https://user-images.githubusercontent.com/79929354/172967627-197febdd-2ebc-4de9-8ac3-c950e5cb5e51.png)

3. Ejecución function sayMyName()

![image](https://user-images.githubusercontent.com/79929354/172967663-c51daa57-831f-4885-abb2-20eca7479f6d.png)

4. Ejecución function saveMyName()

![image](https://user-images.githubusercontent.com/79929354/172967699-6dd3d071-c11d-4cd4-b65c-39111b03ee74.png)

5. Ejecución function saveMyMessage(message: string)

![image](https://user-images.githubusercontent.com/79929354/172967741-868178ab-444b-42cf-9bba-00ded4827989.png)

6. Ejecución function getAllMessages(): Array<string>

![image](https://user-images.githubusercontent.com/79929354/172967783-8f03d22f-08ff-4c58-9e95-8bf4810246ae.png)

![image](https://user-images.githubusercontent.com/79929354/172967813-694a4ba2-ab82-4cd4-ac9f-90c750ac3e20.png)


