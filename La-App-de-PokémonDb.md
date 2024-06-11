### Esta App esta dedicada a hacer consulta de la  [base de datos de pokemonDb](https://github.com//wiki/PokemonDb-base-de-datos)

Las consultas pueden ser de buscar , eliminar , insertar  y modificar .

la aplicación tiene com el diseño de MVC

la aplicación va estar distribuida por lo siguiente :

**AppConfig:**

Esta clase se encarga de cargar una configuración de un archivo de propiedades y proporcionar acceso a un valor específico de configuración



**Dto:**

Se utilizan para transferir datos entre diferentes partes de una aplicación


> |Clases| de la | DTO|
> |------------|-----------|-----------|
> |PokemonDTO|ObjectPDto|TrainerDTo|

**mappers :**

se encargan de convertir un tipo de objeto en otro, generalmente entre entidades

> |Clases| de la | Mappers|
> |------------|-----------|-----------|
> |IMapperPokemon|IMapperObjectP|IMapperTrainer|

**enumerate:**

> |Category|Role|Type|
> |------------|-----------|-----------|


**ProyectoDbException  :**

La clase ProyectoDbException es una excepción personalizada

**Model :**

Es donde esta toda la lógica del negocio, la representación de todo el sistema incluido la interacción con una base de datos, si es que el programa asi lo requiere.


- Entity 

> |Clases| de la | Api|
> |------------|-----------|-----------|
> |Pokemon|ObjectP|Trainer|


- Conecction :

La clase Conecction estar diseñada para manejar la conexión a una base de datos SQLite. 
Se encarga de configurar y proporcionar una conexión a la base de datos utilizando JDBC.

**PokemonAplication:**

Es el punto de entrada de la aplicación 

**ServletInitializer:**

Se utiliza para configurar la aplicación cuando se despliega en un contenedor de servlets
