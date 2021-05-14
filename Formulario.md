### Generar el formulario segun requisitos  
```html
<!DOCTYPE html>
<html>
<body>

<!-- comienza diseño del formulario -->
<form action="/action_page.php">
  <!-- primer fieldset para agrupar las preferencias -->
  <fieldset>
    <legend>Preferencias</legend>
   
       <!--  checkboxes con: geografía, Lengua, Matematicas, Historia.-->
     
    <input type="checkbox" id="vehicle1" name="asignatura" value="asignaturageografia">
    <label for="vehicle1"> Geografía</label>
    <input type="checkbox" id="vehicle2" name="asignatura" value="Car">
    <label for="vehicle2"> Lengua</label>
    <input type="checkbox" id="vehicle3" name="asignatura" value="Boat">
    <label for="vehicle3"> Matemáticas</label>
    <input type="checkbox" id="vehicle3" name="asignatura" value="Boat">
    <label for="vehicle3"> Historia</label><br><br>

   <!--    textarea con texto: Escriba aquí,.... -->
    <textarea name="message" rows="8" cols="56">Escriba aquí, por favor</textarea><br>
      
     <!-- Cuadros de texto con DNI...email.. <br> -->
      <br>
    <label for="fname">DNI</label>
    <input type="text" id="fname" name="fname" value="">
    <label for="lname">Nombre</label>
    <input type="text" id="lname" name="lname" value="">
    <label for="lname">Apellidos</label>
    <input type="text" id="lname" name="lname" value=""><br><br>
    <label for="lname">email</label>
    <input type="text" id="lname" name="lname" value=""><br><br>

     <!-- controles de fecha, color, hora , -->

     <label for="fecha">Fecha:</label>
     <input type="date" id="fecha" name="birthday"><br><br>

     <label for="favcolor">Eliga un color: </label>
     <input type="color" id="favcolor" name="favcolor" value="#ff0000"><br><br>

     <label for="appt">Elegir Hora:</label>
     <input type="time" id="appt" name="appt"><br><br>

    <!--  lista desplegable -->

      <select id="cars" name="cars">
         <option value="volvo">100 Mbs</option>
         <option value="saab">1000 Mbs</option>
       </select>
       <br><br>

<!-- radiobuttons -->
              
<input type="radio" id="male" name="gender" value="male">
  <label for="male">Pyton</label>
  <input type="radio" id="male" name="gender" value="male">
  <label for="male">HTML</label>
  <input type="radio" id="female" name="gender" value="female">
  <label for="female">visual Basic</label>
  <input type="radio" id="other" name="gender" value="other">
  <label for="other">Java</label><br><br>

  <!-- Control elegir ficheros -->

  <label for="myfile">Elija un fichero: </label>
  <input type="file" id="myfile" name="myfile"><br><br>

  </fieldset>

  <!--  segundo fieldset con "rellene las opciones siguientes"-->

  <fieldset>

    <!-- radiobuttons en vertical -->

    <legend>Rellene las opciones siguientes</legend>
    <input type="radio" id="male" name="gender" value="male">
    <label for="male">Tarjeta aceleradora</label><br>
    <input type="radio" id="male" name="gender" value="male">
    <label for="male">Monitor LED</label><br>
    <input type="radio" id="female" name="gender" value="female">
    <label for="female">SSD</label> <br><br>

    <!-- introducir datos -->

    <label for="fname">DNI</label>
    <input type="text" id="fname" name="fname" value="">
    <label for="lname">Nombre</label>
    <input type="text" id="lname" name="lname" value="">
    <label for="lname">Apellidos</label>
    <input type="text" id="lname" name="lname" value=""><br><br>
    <label for="lname">Teléfono</label>
    <input type="text" id="lname" name="lname" value=""><br><br>

<!-- control elegir color -->

<label for="favcolor">Eliga un color: </label>
<input type="color" id="favcolor" name="favcolor" value="#99f00ff"><br><br>

 
<input type="checkbox" id="vehicle1" name="asignatura" value="asignaturageografia">
<label for="vehicle1"> Matemáticas</label>
<input type="checkbox" id="vehicle2" name="asignatura" value="Car">
<label for="vehicle2"> Historia</label>
<input type="checkbox" id="vehicle3" name="asignatura" value="Boat">
<label for="vehicle3"> Geografía</label>
<input type="checkbox" id="vehicle3" name="asignatura" value="Boat">
<label for="vehicle3"> Lengua</label><br><br>

<!-- Control elegir ficheros -->

<label for="myfile">Elija un fichero: </label>
<input type="file" id="myfile" name="myfile"><br><br>


   <!--    textarea con texto: Escriba aquí,.... -->
   <textarea name="message" rows="7" cols="57">Escriba aquí, por favor</textarea><br>
      

   <label for="appt">Elegir Hora:</label>
   <input type="time" id="appt" name="appt"><br><br>


    <!--  lista desplegable -->

    <select id="lenguaje" name="lenguaje">
      <option value="Java">Java</option>
      <option value="Python">Python</option>
      <option value="HTML">HTML</option>
      <option value="Visual_basic" selected>Visual basic</option>
    </select>
    <br><br>


  </fieldset>


</form>

</body>
</html>  
```