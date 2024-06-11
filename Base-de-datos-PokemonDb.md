# **PokemonDb base de datos**

El objetivo de  la base de datos es poder extraer información con resultados similares a los que te puede aportar una pokédex sobre un pokémon en específico, información sobre los distintos objetos del juego, los entrenadores . Esta base de datos abarca únicamente la sexta generación de pokémon , aunque se podría extender a las siguientes generaciones con ligeras modificaciones.




## Pokémon

<table>
<thead>
  <tr>
    <th>Imagen</th>
    <th>Atributos</th>
    <th>Descripcion</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="3"><img src="https://github.com/DiazLuisAlejandro/DBProyecto/blob/main/Imagenes/DB/Pokemon.png"/></td>
    <td>Numero_pokedex</td>
    <td>Es un numero que es unico por pokemon</td>
  </tr>
  <tr>
    <td>Nombre</td>
    <td>Es el nombre con el que se le llama a un pokemon</td>
  </tr>
  <tr>
    <td>Tipo</td>
    <td>Es el Tipo lo que indica el elemento que tiene </td>
  </tr>
</tbody>
</table>


## Trainers

<table>
<thead>
  <tr>
    <th>Imagen</th>
    <th>Atributos</th>
    <th>Descripcion</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="3"><img src="https://github.com/DiazLuisAlejandro/DBProyecto/blob/main/Imagenes/DB/ItemsP.png"/></td>
    <td>Id</td>
    <td>Es un identificador del entrenador</td>
  </tr>
  <tr>
    <td>Nombre</td>
    <td>Es el nombre del entrenador </td>
  </tr>
  <tr>
    <td>Role</td>
    <td>La función que desempeña el personaje </td>
  </tr>
  
</tbody>
</table>


## ItemsP

<table>
<thead>
  <tr>
    <th>Imagen</th>
    <th>Atributos</th>
    <th>Descripcion</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="4"><img src="https://github.com/DiazLuisAlejandro/DBProyecto/blob/main/Imagenes/DB/Trainers.png"/></td>
    <td>Id_objeto</td>
    <td>Es un identificador que se le ha puesto a los objeto para identificarlos</td>
  </tr>
  <tr>
    <td>Nombre</td>
    <td>Es el nombre del objeto</td>
  </tr>
  <tr>
    <td>Descripcion</td>
    <td>Es la descripcion del objecto</td>
  </tr>
  <tr>
    <td>Categoria</td>
    <td>La categoria del objecto</td>
  </tr>
</tbody>
</table>