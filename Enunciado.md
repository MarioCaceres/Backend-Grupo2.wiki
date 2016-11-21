El proyecto tiene como objetivo utilizar los distintos tipos de base de dato:

    - Bases de datos de texto
    - Bases de datos geo-espaciales
    - Bases de datos de grafos
    - Tópicos avanzados de Bases de datos relacionales.

Se pide implementar un observatorio de la Web que utilice datos de Twitter. El observatorio debe tener las siguientes características:

Obtener Tweets mediante el uso del API de Streaming sobre un tema de interés como política, salud, deportes, etc. Se debe construir una bolsa de palabras que describa el tema de su interés.

Indexar los Tweets en una base de datos de texto. Con los Tweets indexados se podrán realizar consultas sobre sub-tópicos referentes al tema que se está observando. 

Indexar a los usuarios en una base de datos de grafos. En la indexación se pueden considerar las menciones, retweets y respuestas. Con esto se podrían obtener cosas tales como los usuarios más relevantes, influyentes, más mencionados, etc.
Posicionar geográficamente los tweets para realizar consultas geoespaciales.

Construcción de una base de datos relacional para la aplicación. Esta debe tener algún nivel de paralelización y además contar con un Trigger y Procedimiento Almacenado.
Implementar un índice SSS DB.

Para encapsular toda la lógica referente a los distintos tipos de bases de datos usadas se deben construir Servicios del tipo REST sobre la plataforma JavaEE. Por otro lado se debe construir una aplicación Web que consuma los servicios para desplegar información relevante para el usuario. 
