# Codificación de clases de casos como filas
En una publicación anterior , vimos cómo codificar tuplas como filas CSV. Si bien es útil, el código real rara vez almacena objetos comerciales como tuplas; codificar clases de casos es una necesidad mucho más común que codificar tuplas.

Imaginemos que tenemos una lista de valores de tipo Personpara codificar:

case class Person(id: Int, name: String, age: Int)

val ps = List(Person(0, "Nicolas", 38), Person(1, "Kazuma", 1), Person(2, "John", 18))

Si nos encontramos en el caso fácil, es decir, no nos importa una dependencia sin forma y el orden esperado de las celdas en el CSV de salida coincide exactamente con el orden de los campos en nuestra clase de caso, podemos dejar que el compilador averigüe cómo Para hacer eso.

### Primero deberá agregar una dependencia al módulo genérico en su build.sbt:

libraryDependencies += "com.nrinaudo" %% "kantan.csv-generic" % "0.6.2"

### Luego, con las importaciones adecuadas:

import kantan.csv._
import kantan.csv.ops._
import kantan.csv.generic._

// File in which we'll be writing the CSV data.
val out = java.io.File.createTempFile("kantan.csv", "csv")

val writer = out.asCsvWriter[Person](rfc.withHeader("Column 1", "Column 2", "Column 3"))

### Estamos tratando con una lista de valores, que CsvWritercomo método auxiliar para el que no hemos visto antes:

writer.write(ps).close()

### Y, a través de la magia de la derivación automática de instancias de clases de tipos, todo funcionó como se esperaba:

scala.io.Source.fromFile(out).mkString
// res1: String = """Column 1,Column 2,Column 3
// 0,Nicolas,38
// 1,Kazuma,1
// 2,John,18
// """

Sin embargo, este fue el caso fácil. Una más complicada es si necesitamos, digamos, codificar campos en un orden diferente al que fueron declarados en la clase. Para ello, necesitamos acercarnos un poco más al metal y declarar el nuestro RowEncoder.

Afortunadamente, las clases de casos son un caso tan común que kantan.csv tiene todo tipo de ayudantes para ellas; en nuestro caso específico, estamos buscando el caseEncodermétodo de objeto RowEncoder, que simplemente toma una lista de campos de mapeo de enteros a su índice en el Fila CSV y el unapplymétodo de la clase de caso :

val personEncoder: RowEncoder[Person] = RowEncoder.caseEncoder(0, 2, 1)(Person.unapply)
