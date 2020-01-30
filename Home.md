# Descripción del proyecto integrador código de Programación funcional 
 ## Grupo: Proyectointegrador-bash-street-boys wiki!
### Integrantes : David Álvarez C, Daniel Tinizaray y Daniel Medina 
Las librerías que utilizadas en el proyecto se las puede encontrar en https://mvnrepository.com/ las cuales se importan en nuestro archivo sbt. Ahora bien nuestro librería java.io.File la utilizamos para pasar el path, es decir la dirección de donde se encuentra nuestro archivo csv proporcionado para nuestro proyecto, luego tenemos las librerías LocalDateTime y DateTimeFormatter que usamos para dar el tipo de dato fecha días/mes/año y su uso adecuado, como siguiente importamos la librería Regos para hacer uso de las expresiones regulares mediante la instanciación de un objeto Regex ,también tenemos la importación de Kantan para el tratamiento adecuado de nuestro csv, además usamos localDateTimeDecoder para poder usar el decodificador para elegir que formato de fecha vamos usar, finalmente tenemos ListMap para poder crear una lista que contengas la estructura de mapas (clave-> valor).


```scala
import java.io.File
import java.time.LocalDateTime
import java.time.format.DateTimeFormatter
import scala.util.matching.Regex// librería para poder usar expresiones regulares
import kantan.csv._
import kantan.csv.ops._
import kantan.csv.generic._
import kantan.csv.java8.localDateTimeDecoder
import scala.collection.immutable.ListMap
````

Una de las característica de la programación funcional es que los datos son inmutables y se los crean con la palabra reservada val
Que usura frecuentemente en adelante


Creamos una variable que recibe la dirección de nuestro archivo csv
```scala
val path2DataFile = "C:\\Users\\harry\\Documents\\David\\PF\\datasetTweetsSinSaltosDeLinea.csv"
```
Creamos la variable formatDateTime que es instanciada por DateTimeFormatter para especificar el formato de fecha
```scala
val formatDateTime = DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm:ss")
```
Creamos la variable  patternURL que recibe la expresión regular para encontrar url
```scala
val patternURL = new Regex("((http|ftp|https):\\/\\/[\\w\\-_]+(\\.[\\w\\-_]+)+([\\w\\-\\.,@?^=%&amp;:\\/~\\+#]*[\\w\\-\\@?^=%&amp;\\/~\\+#])?)")
```
// Creamos la la variable  patternURL que recibe la ewxpresión regular para encontrar url
```scala
val pattern = new Regex(">.\\w*\\s\\w*\\s\\w*<")
```
En el siguiente bloque de código creamos el objeto Tweet con 18 atributos que representan nuestran 18 columnas del csv, con el fin de manipular con mayor facilidad nuestros datos, como se vera más adelate en nuestro codigo el uso de tweet.text .

```scala
case class Tweet(
                  idStr: String,
                  fromUser: String,
                  text: String,
                  createdAt: String,
                  time: LocalDateTime,
                  geoCoordinates: String,
                  userLang: String,
                  inReply2UserId: String,
                  inReply2ScreenName: String,
                  fromUserId: String,
                  inReply2StatusId: String,
                  source: String,
                  profileImageURL: String,
                  userFollowersCount: Double,
                  userFriendsCount: Double,
                  userLocation: String,
                  statusURL: String,
                  entitiesJson: String
                )
```
Creamos la variable decoder del tipo de dato CellDecoder[LocalDateTime] instanciadando  localDateTimeDecoder para facilitar y
dar el formato a la fecha. Y ahora se puede codificar fácilmente datos que contienen instancias de LocalDateTime
```scala
implicit val decoder : CellDecoder[LocalDateTime] = localDateTimeDecoder(formatDateTime)
```
Creamos la variable dataSource donde usamos un constructor de tipo File para pasar el path de nuestro csv y luego utilizar la función.readCsv en el cual se le da la estructura que sea una lista con el formato de nuestro objeto Tweet y que tenga ese encabezado.
```scala
val dataSource = new File(path2DataFile).readCsv[List, Tweet](rfc.withHeader)
```
Damos el nombre values a nuestro datos capturados únicamente que sean correctos  case Right(tweet) y que seran devueltos
dentro de la función collect que nos permite pasar funciones parciales donde el case omite los datos que no sean Rigth 
```scala
val values = dataSource.collect({ case Right(tweet) => tweet })
```
Creamos fromUsersList variable que contiene lo datos mapeados de values que es un atributo del objeto tweet denominado fromUser
```scala
val fromUsersList = values.map(tweet => tweet.fromUser)
```
En la siguiente linea nos da como resultado el numero de usuarios sin repetirse
```scala
println(fromUsersList.toSet.size)
```

## Distribucion de hastags
En la siguiente línea mapeamos la colecciónvalues donde nuestro atributo tweet.entitiesJson nesecita tratamiento especial ya que es un texto sencillo que sirve para el intercambios de datos hacemos uso de nuestra librería upickle para navergar en la estructura del json, entonces porcedemos a leerlo como tal json.read(tweet.entitiesJson) dada la nomeclatura de la librería especificamos que es un objeto con el nombre de hashtags y que posee arreglos y queremos su longuitud
```scala
val numHashtagsPorTweet = values.map(tweet => ujson.read(tweet.entitiesJson).obj("hashtags").arr.length )
  .groupBy(identity)
  .map({case (k, v) => (k, v.length) } )
```
Aquí podemos ver el uso de la librería java.io.File que nos permite la creación de un archivo temporal que recibe dos parametros el nombre "DistribucionHashtags" y su extensión ".csv", luego especificamos que tipos de datos vamos a escribir en dicho archivo y con que cabecera queremos que se genere out.asCsvWriter[(Int, Int) (rfc.withHeader("NumHashtags", "count")).Y de manera similar se crean los archivos temporales para los diferentes pedidos en el proyecto
```scala
val out = java.io.File.createTempFile("DistribucionHashtags", ".csv")
val writer = out.asCsvWriter[(Int, Int)] (rfc.withHeader("NumHashtags", "count"))
numHashtagsPorTweet.foreach(writer.write(_) )                         // Guarda el ultimo map
writer.close()
```
## Lugar de origen de los tweets
De igual manera antes vista se crean variables con las que identificamos que vamos a mapear una lista con el atributo userLocation para agruparlas en mapas y con la longuitud de su agrupacion se obtiene la cantidad total de dichos datos agrupados , luego usamos la función filter que recibe como argumento una funcion parcial que  aplica una condición  generando valores true o false dependiendo de lo que necesitemos y luego se ordena nuestra ListMap.
```scala
val lugarDeCadaTweet = values.map(tweet => tweet.userLocation)
val lugaresAgrupados = lugarDeCadaTweet.groupBy(identity).map( { case (k, v) => (k, v.length) } )
val lugaresFiltrados = lugaresAgrupados.filter(location => location._2 > 10)
val lugaresAgrupadosyOrdenados = ListMap(lugaresFiltrados.toSeq.sortWith(_._2 > _._2): _* )
```
###  Creacion del archivo
```scala
val out0 = java.io.File.createTempFile("origenDelTweet", ".csv")
val writer0 = out0.asCsvWriter[(String, Int)] (rfc.withHeader("location", "count"))
lugaresAgrupadosyOrdenados.foreach(writer0.write(_) )                         // Guarda el ultimo map
writer0.close()
```
### Número de tweets por hora
```scala
val horaDeCadaTweet = values.map(tweet => tweet.time.getHour)
val tweetPorHoraAgrupados = horaDeCadaTweet.groupBy(identity).map( { case (k, v) => (k, v.length) } )
val tweetPorHoraAgrupadosyOrdenados = ListMap(tweetPorHoraAgrupados.toSeq.sortWith(_._2 > _._2): _* )
```
### Crear archivo
```scala
val out5 = java.io.File.createTempFile("tweetsPorHora", ".csv")
val writer5= out5.asCsvWriter[(Int, Int)] (rfc.withHeader("hour", "count"))
tweetPorHoraAgrupadosyOrdenados.foreach(writer5.write(_) )                         // Guarda el ultimo map
writer5.close()
```

### Número de retweets por hora
```scala
val retweetsFiltrados1 = values.filter(tweet => tweet.text.startsWith("RT") || tweet.text.startsWith("Retweet") )
var retweetsOrdenadosPorHora = retweetsFiltrados1.map(tweet => tweet.time.getHour)
//retweetsOrdenadosAgrupadosEnOrdenNat ==> abc
val abc = retweetsOrdenadosPorHora.groupBy(identity).map( { case (k, v) => (k, v.length) } )
```
### Crear archivo
```scala
val out6 = java.io.File.createTempFile("retweetsPorHora", ".csv")
val writer6 = out6.asCsvWriter[(Int, Int)] (rfc.withHeader("hora", "count"))

abc.foreach(writer6.write(_) )
writer.close()
```
## Número de tweets por dia
val diaDeCadaTweet = values.map(tweet => tweet.time.getDayOfMonth)
val tweetsPorDiaAgrupados = diaDeCadaTweet.groupBy(identity).map( { case (k, v) => (k, v.length) } )
val tweetPorDiaAgrupadosyOrdenados = ListMap(tweetsPorDiaAgrupados.toSeq.sortWith(_._2 > _._2): _* )

### Crear archivo
```scala
val out1 = java.io.File.createTempFile("tweetsPorDia", ".csv")
val writer1 = out1.asCsvWriter[(Int, Int)] (rfc.withHeader("dia", "count"))
tweetPorDiaAgrupadosyOrdenados.foreach(writer1.write(_) )
writer1.close()
```

## Número de retweets por dia 
```scala
val retweetsFiltrados = values.filter(tweet => tweet.text.startsWith("RT") || tweet.text.startsWith("Retweet") )
var retweetsOrdenadosPorDia = retweetsFiltrados.map(tweet => tweet.time.getDayOfMonth)
val retweetsOrdenadosAgrupadosEnOrdenNat = retweetsOrdenadosPorDia.groupBy(identity).map( { case (k, v) => (k, v.length) } )
```

### Crear archivo
```scala
val out2= java.io.File.createTempFile("retweetsPorDia", ".csv")
val writer2 = out2.asCsvWriter[(Int, Int)] (rfc.withHeader("dia", "count"))
retweetsOrdenadosAgrupadosEnOrdenNat.foreach(writer2.write(_) )
writer2.close()
```
## DISTRIBUCIÓN DE LAS PÁGINAS MÁS USADAS

En el siguiente bloque de código se aprecia la distribución de páginas web's más usadas de tal manera que al mapear a values
que la primera linea devuelve una lista con los datos del campo source a la cual se les extrae el nombre de las páginas con la funcion parcial que busca el primer patron en la cadena pattern.findFirstIn(x) , dicho patron es la expresion regular que antes mencionamos para los nombres de las páginas , luego creamos una funcion parcial desenvolver que utilizamos para extraer únicamente nuestros datos correctos:" Some(value:String) => value.tail.init)" a los cuales les quitamos el primer y utlimo caracter ya que nuestra
expresión regular nos devuelve por ejemplo >Twiter for Android<*, a continuacion se hace uso de la función parcial para tener los nombres de las páginas totalmente limpios y empezar a agruparlos  mediante el metodo ".groupBy(identity).map({case (k,v)=>(k,v.length)})"
propio de collections como es nuestra lista namesPagesWebs al cual se le psa el argumento identity que nos permite reunir datos con el mismo nombre y finalmente los mapeamos con la estructura de un mapa solicitando que el el v.length nos proporcione la cantidad de veces que se usó ese aplicación web, finalmente creamos una lista de mapas la cual la convertimos en una secuencia para ordenarla por el segundo elemento del mapa; es decir ordenar la lista de mapas por la que pasea mayor valor namesAgrupados.toSeq.sortWith(_._2>_._2) 
```scala
val fromSourceList = values.map(tweet=> tweet.source)
val extraccionPWfromSource = fromSourceList.map(x=> pattern.findFirstIn(x))
val desnenvolver:PartialFunction[Any, String] = { case Some(value:String) => value.tail.init}
val=namesPagesWebs=extraccionPWfromSource.collect(desnenvolver)
val namesAgrupados =namesPagesWebs.groupBy(identity).map( { case (k,v) => (k,v.length)} )
val namesAOrdenados= ListMap(namesAgrupados.toSeq.sortWith(_._2>_._2): _*)
````
 De manera similar y sin pérdida de generalidad se genera el código para la distribución de los url's
```scala
val fromSourceList2 = values.map(tweet=> tweet.source)
val extraccionURLS = fromSourceList2.map(x=> patternURL.findFirstIn(x))
def desenvolver2:PartialFunction[Any, String] = { case Some(value:String) => value}
val urls =extraccionURLS.collect(desenvolver2)
val namesURLS =urls.groupBy(identity).map( { case (k,v) => (k,v.length)} )
val urlsOrdenados = ListMap(namesURLS.toSeq.sortWith(_._2>_._2): _*)
```
##   DISTRIBUCIÓN DE MEDIA

Importamos la libreria java.util que nos permite hacer uso de la captura de datos median Try y nos da coo resultado Success que son datos correctosy Failure que son datos considerados como erróneos .
Creamos la  función datosExcp  para conocer la cantidad de media de cada tweet navegando en la estructura del Json
mapeamos con nuestra función datos Excp donde desenvolvemos los datos correctos con Succes y pasamos 0 para el caso de Failure para finalmente agruparlos
```scala
import scala.util.{Try,Success,Failure}
def datosExcp(t:Tweet) = Try {ujson.read(t.entitiesJson).obj("media").arr.length}
val distMedia = values.map(tweet => datosExcp(tweet) match {case Success(v) =>v case Failure(e)=>0})
  .groupBy(identity).map ({ case (k,v)=> (k,v.length)})

val out3= java.io.File.createTempFile("distribucionmedia", ".csv")
val writer3 =out3.asCsvWriter[ ( Int,Int)] (rfc.withHeader("nromedia", "nrotweet"))
distMedia.foreach(writer3.write(_))
writer3.close()
```
##¿Existe una correlación entre el número de amigos y la cantidad de seguidores?

Para responder a esta pregunta debes tener en cuenta conceptos como la desviación estándar covarianza, promedio y cuando existe la correlación de Pearson. El valor del índice de correlación varía en el intervalo [-1,1], indicando el signo el sentido de la relación:

    Si r = 1, existe una correlación positiva perfecta.
    Si 0 < r < 1, existe una correlación positiva.
    Si r = 0, no existe relación lineal.
    Si -1 < r < 0, existe una correlación negativa.
    Si r = -1, existe una correlación negativa perfecta.

Entonces creamos una Lista que contiene el número de seguidores y de amigos mediante la función collect
que recibe nuestra función parcial que hace uso de nuestro objeto Tweet y así se accede a sus atributos
```scala
val list= values.collect( { case tweet => (tweet.userFollowersCount,tweet.userFriendsCount) })

```
En el siguiente bloque de sentencias declaramos la función denominada calPearson la cual recibe un parámetro
del tipo de dato Lista que contiene tuplas de Double's y que también es nuestro resultado esperado, calculamos
la media para ambas variables , hacemos uso de nuestra parámetro recibido  tabla donde mapeamos para sumar todos
sus elementos tabla. map(a=> a._1).sum y luego dividir por su longuitud tabla.length, luego expresamos el cálculo
de la covarianza que es el producto termino a termino ejecutado,sumado  y del valor obtenido segmentado por la
longitud de la tabla finalmente disminuido por la diferencia del producto de la media de x e y.
tambiénnesecitamos calcular la desviación estándar para X y para Y para hacemos uso del map para elevar al cuadrado
y sumarlos, para asi dividirlos con el numero de elementos, para luego relizar la resta con su media al cuadrado
Finalmente calculamos la correlación de Pearson que no es mas que la division entre la covarianza y el producto
de las desviaciones estándar  de cada variable

```scala
def calPearson (tabla: List[(Double, Double)] ): Double ={
  val mediaX= (tabla. map(a=> a._1).sum.toDouble/tabla.length)
  val mediaY= (tabla. map(a=> a._2).sum.toDouble/tabla.length)
  val covarianza = ((tabla. map(a=> a._1 *a._2).sum )/ tabla.length) -(mediaX *mediaY)
  val desX= Math.sqrt((tabla. map(x=> Math.pow(x._1,2)).sum/ tabla.length)- Math.pow(mediaX,2))
  val desY =Math.sqrt((tabla. map(y=> Math.pow(y._2,2)).sum/ tabla.length)- Math.pow(mediaY,2))
  covarianza/(desX*desY)
}
```
Invocamos a nuestra función y pasamos la lista con el # de amigos y seguidores
```scala
calPearson(list)
```

### Presentamos el resultado
val resultado= if(calPearson(list) <1 && calPearson(list) >0) {println("Si exite relación entre seguidores y amigos")}
else {println("No exite relación entre seguidores y amigos")}

##          El comportamiento de los usuarios.
Por cada usuario se debe presentar: la cantidad de seguidores y de amigos, también el número de Tweets y re-tweets.

```scala
case class UserTweet( nombreUs: String,texto: String,isRt:Boolean)
```
Creación del objeto UserTweet con atributos nombreUs de tipo String y isRt de tipo booleano
```scala
println(values.length)
```

Función valida si es tweet o no que es enviada como parámetro.
A continuación, creamos un método llamado esTweet "que corresponde como parámetro un dato tipo" String ", alcual le aplicaremos el método " startsWith("RT")" o "text.startsWith("Retweet")"; este método devolverá un dato Booleano, que será "verdadero" si
el texto inicia con "RT" o "Retweet" es decir que es un retweet, o "falso" cuando el texto sea un tweet original.*/
def esTweet(text: String):Boolean={ text.startsWith("RT") || text.startsWith("Retweet")}

Luego creamos un valor llamado textClassify que se genera a partir del valor “valores”, al cual le aplicamos un .maptransformador al caso clase definida en la primera sentencia, siendo el primer parámetro “del Usuario”, el segundo “texto”, y el tercero será "texto" pero aplicará la función esTweet()el cual  devolverá un dato Booleano. Seguido de esto, aplicamos el método.groupBy()tomando como parámetro el usuario y el booleano definido en nuestra clase de caso, de esta forma los usuarios se agruparán según tantas veces se repitan
junto con su elemento booleano, siendo estos tweets "verdaderos" y retweet "falsos", y al final procedemos a obtener el longuitud del valor de cada elemento del mapa, que representa el número de tweets o retweets de cada usuario. Entonces la estructura será un mapa, en el cual la
clave será una tupla que contenga el nombre del usuario y el booleano que indica si es tweet o retweet, y como valor tendrá el número de veces que se repitió.

valor que llama a cada uno de los datos de text
```scala
val textClassify = values.map(tweet => UserTweet(tweet.fromUser, tweet.text,esTweet(tweet.text) ))
  .groupBy(userT => (userT.nombreUs,userT.isRt)).map({case (k,v) => (k, v.length)})
```

Teniendo en cuenta que son datos en un periodo de tiempo vamos sacar los promedios para tener un dato referencial sobre los seguidores y amigos por Usuario

Creamos un método llamado processFFCounters,que recibe una lista de tuplas de 3 elementos, de los cuales el primero será el
usuario (String), el número de seguidores (Int) y el número de amigos (Int); y como segundo parámetro especificado un dato booleano. Dentro de este método
definiremos una función llamada “avg”,función  que devolverá el promedio de los elementos de la lista.
Luego, por comodidad, transformaremos nuestro parámetro de llegada en una lista de tuplas de 2 elementos, los cuales serán determinados los números de seguidores
 y de seguidos, esta lista la llamaremos "countersList". Procedemos ahora a realizar una sentencia “if” la cual dependerá del segundo parámetro que recibe
 el método, el cual en caso de ser “true” le aplicaremos a countersList el método flatMap, en donde pasamos una funciòn parcial donde expresamos la agrupacion que deseamos
, y extraeremos el primer elemento de cada tupla, y por la propiedad de esta metodo nos devolvera  una List[Int], a la cual le aplicaremos la función "avg"; en el caso de ser "falso", se procederá de la misma manera, pero se extrae el segundo elemento de cada tupla.


```scala
def processFFCounters(ffData:List[Tuple3[String,Int,Int]], isFollowers:Boolean) : Int = {
  def avg =(nums: List[Int])=> nums.sum / nums.length
  val countersList = ffData.map(t3=>(t3._2,t3._3))
  ///isFollowers es el parametro que nosostros le damos según lo que nesecitemos
  if(isFollowers)
    avg(countersList.flatMap(t2 => List(t2._1)))
  else
    avg(countersList.flatMap(t2 => List(t2._2)))
}
```
En este ultimo bloque de sentencias tenemos una estructura con 5 datos
Donde el primer elemento es la clave que es el nombre del usuario
segundo elemento: es el resultdo de aplicar la funcion processFFCounters y pasame el (kv._2,true) y el segundo parametro determina que nesecitamos un tweet
y obtenemos el promedio de tweets y de similar manera se obtiene el tercer elemento pero se pasa segundo argumento un false
Nuestro 4to elemento  se genera a partir del valor "textclass", que fue definido en un inicio; del cual extraeremos el valor invocando al metodo de get de la clave de nuestro mapa y del dato "false", el cual  almacena el número de tweets originales de cada usuario, y además se le aplica el método getOrElse para que retorne cero en caso de que no exista un usuario en nuestro valor "textclass", lo que es completamente normal, pues no todos los usuarios son activos
en tweets y retweets ,asi mimo sin perdida de generalidad se genera el quinto elemento. 
```scala
values.map(tweet => (tweet.fromUser,tweet.userFollowersCount.toInt, tweet.userFriendsCount.toInt) ).groupBy(_._1).
  map(kv => (kv._1,
    processFFCounters(kv._2,true),
    processFFCounters( kv._2,false),
    textClassify.get((kv._1,false)).getOrElse(0),
    textClassify.get((kv._1,true)).getOrElse(0)
  ))
```