# Decodificación de filas como clases de casos

## Descripción general
En un tutorial anterior , vimos cómo decodificar filas CSV en tuplas. Esto es útil, pero a veces queremos un tipo más específico: a en Point lugar de (Int, Int), digamos. Las clases de casos se prestan bien a estos escenarios y kantan.csv tiene varios mecanismos para respaldarlos.

Tomemos, por ejemplo, el ejemplo CSV de wikipedia , que obtendremos de los recursos de este proyecto:

val rawData: java.net.URL = getClass.getResource("/wikipedia.csv")

### Así es como se ven estos datos:

scala.io.Source.fromURL(rawData).mkString

// res0: String = """Year,Make,Model,Description,Price

// 1997,Ford,E350,"ac, abs, moon",3000.00

// 1999,Chevy,"Venture ""Extended Edition""","",4900.00

// 1999,Chevy,"Venture ""Extended Edition, Very Large""",,5000.00

// 1996,Jeep,Grand Cherokee,"MUST SELL!

// air, moon roof, loaded",4799.00"""

### Una representación obvia de cada fila en estos datos sería:

case class Car(year: Int, make: String, model: String, desc: Option[String], price: Float)

Nos encontramos con un escenario particularmente fácil de manejar: las filas en los datos CSV y los campos en la clase de caso de destino tienen una correspondencia 1 a 1 y se declaran en el mismo orden. Esto significa que, si no le importa una dependencia informe , hay muy poco trabajo por hacer.

Primero deberá agregar una dependencia al módulo genérico en su build.sbt:

libraryDependencies += "com.nrinaudo" %% "kantan.csv-generic" % "0.6.3-SNAPSHOT"

### Luego, con las importaciones adecuadas:

import kantan.csv._

import kantan.csv.ops._

import kantan.csv.generic._

val reader = rawData.asCsvReader[Car](rfc.withHeader)

### Asegurémonos de que esto funcionó imprimiendo todas las filas decodificadas:

reader.foreach(println _)

// Right(Car(1997,Ford,E350,Some(ac, abs, moon),3000.0))

// Right(Car(1999,Chevy,Venture "Extended Edition",None,4900.0))

// Right(Car(1999,Chevy,Venture "Extended Edition, Very Large",None,5000.0))

// Right(Car(1996,Jeep,Grand Cherokee,Some(MUST SELL!

// air, moon roof, loaded),4799.0)) 

Sin embargo, como dijimos antes, este fue un escenario particularmente ventajoso. ¿Cómo trataríamos con una Car clase de caso donde, digamos, los campos year y make se han intercambiado y el desc campo no existe?

case class Car2(make: String, year: Int, model: String, price: Float)

Esto no se puede derivar automáticamente y debemos proporcionar una instancia de RowDecoder[Car2]. Esto se facilita con los métodos auxiliares diseñados solo para este problema, los diversos decoder métodos:

import kantan.csv._

implicit val car2Decoder: RowDecoder[Car2] = RowDecoder.decoder(1, 0, 2, 4)(Car2.apply)

El primer parámetro decoder es una lista de índices que asignan columnas CSV a campos de clases de casos. La segunda es una función que toma 4 argumentos y devuelve un valor del tipo para el que queremos crear un decodificador, con una clase de caso, ese es precisamente el applymétodo declarado en el objeto complementario.

### Verifiquemos que esto funcionó como se esperaba:

rawData.asCsvReader[Car2](rfc.withHeader).foreach(println _)

// Right(Car2(Ford,1997,E350,3000.0))

// Right(Car2(Chevy,1999,Venture "Extended Edition",4900.0))

// Right(Car2(Chevy,1999,Venture "Extended Edition, Very Large",5000.0))

// Right(Car2(Jeep,1996,Grand Cherokee,4799.0))