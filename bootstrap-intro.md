<!-- Bootstrap Structure --> 
<!-- AUTHOR: Tobias Buchinger -->
<!-- DATE: 2016.10.28 -->


# Container
 - Kontrolliert das Layout
 - Kontrolliert den Raum links und rechts des Bildschirm
 - Containers are not nestable!
 - Fluid Container: <div class="container-fluid"> </div>
  - full width container, spanning the entire width of the viewport
 - Fixed Container: <div class="container"> </div>
  - responsive fixed width container
 - vgl. index_*_containers.html

# Rows
 - Eine art Zeilenumbruch
 - Nie ohne Columns
 - Heben paddings d. containers durch negatives padding auf
 - <div class="row"> </div>

# Columns
 - BS kennt einen 12-columns Grid
 - Gutter: 15px auf jeder Seite, 30px zwischen 2 Columns (ähnlich wie margin bei div-element)
 - 
 - <div class="col-SIZE-SPAN"> </div>
 - <div class="col-md-6"> </div>
 - size: wann Content übereinander gestapelt werden soll??? (to stack)
 - span: Anzahl der Columns die vom Contetn belegt werden sollen.

# Grid / Span
 - besitzt maximal 12 Columns
 - Anzahl der Columns ist immer fix
 - Grösse der Columns ist relativ zur Bilschirmgrösse

# Break Points / Size
 - xs <768px
 - sm ≥768px
 - md ≥992px
 - lg ≥1200px
 - an diesen break points wird der inhlat gestackt (xs: wenn der Bildschirm kleiner als 768px breit ist, wird der Inhalt gestackt)

 # Structure
  ```html
  	<div class="container"> <!-- not testable -->
  		<div class ="row">
  			<div class="col.*-*">

  				CONTENT

  			</div>
  		</div>
  	</div>



# Grid and Colums sind der Schlüssel von Bootstrap!

# 