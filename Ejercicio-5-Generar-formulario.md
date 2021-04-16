### Generar el formulario segun requisitos  
```
<!DOCTYPE html>
<html>
<body>


<form action="/action_page.php">
  <fieldset>
    <legend>Preferencias</legend>
     <!-- 
      checkboxes con: geografía, Lengua, Matematicas, Historia.
     -->
    <input type="checkbox" id="vehicle1" name="asignatura" value="asignaturageografia">
    <label for="vehicle1"> Geografía</label>
    <input type="checkbox" id="vehicle2" name="asignatura" value="Car">
    <label for="vehicle2"> Lengua</label>
    <input type="checkbox" id="vehicle3" name="asignatura" value="Boat">
    <label for="vehicle3"> Matemáticas</label>
    <input type="checkbox" id="vehicle3" name="asignatura" value="Boat">
    <label for="vehicle3"> Historia</label><br><br>
 <!-- 
     textarea con texto: Escriba aquí,....
     -->
   

     
    <label for="fname">DNI</label>
    <input type="text" id="fname" name="fname" value="John">
    <label for="lname">Nombre</label>
    <input type="text" id="lname" name="lname" value="Doe"><br><br>
   <!-- 
      <input type="text" id="lname" name="lname" value="Doe"><br><br>
    <input type="submit" value="Submit">
     -->

  </fieldset>
</form>

</body>
</html>  

```