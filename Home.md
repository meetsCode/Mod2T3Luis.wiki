# Aprendiendo de este módulo.
## Introducción
Acabo de descubrir el Wiki y voy a probarlo con este ejercicio que en teoría no es tan duro como el anterior. Así a la ver que aprendo algo puedo de R y de Data Analyst aprendo a usar un Wiki.
## Cuestiones.
Debo tener claro qué estoy haciendo en este ejercicio y aprovechar su punto clave para experimentar.
Está claro que este es un ejercicio en el que ya debo mostrar mis conocimientos pero también debo descubrir mis carencias y cubirlas.
[R squared?](http://people.duke.edu/~rnau/rsquared.htm) 
o 
[hipótesis nula?](http://psc.dss.ucdavis.edu/faculty_sites//sommerb/sommerdemo/stat_inf/null.htm) o MAPE y ROC?
### Matriz de confusión:
[búsqueda](https://www.google.es/search?q=matriz+de+confusion&oq=matriz+de+confusi&aqs=chrome.0.0j69i57j0l4.3192j0j7&sourceid=chrome&ie=UTF-8)

[sensibilidad](https://es.wikipedia.org/wiki/Sensibilidad_(epidemiolog%C3%ADa)) ; 
[matriz en inglés](http://www2.cs.uregina.ca/~dbd/cs831/notes/confusion_matrix/confusion_matrix.html) ; 
[ en Esp](https://es.wikipedia.org/wiki/Matriz_de_confusi%C3%B3n) ; [Wikipedia-en](https://en.wikipedia.org/wiki/Confusion_matrix)
### Deming Shewhart
[vignette](https://cran.r-project.org/web/packages/qualityTools/vignettes/qualityTools.pdf) ;
[paquete](https://cran.r-project.org/web/packages/qcc/index.html)


## Ejercicio.
El ejercicio es sencillo. Una empresa ha hecho una encuesta para **conocer las marcas que prefieren sus clientes** en función de algunas de sus atributos. Es lógico pensar que se encontrará una relación entre el sueldo y marcas caras pero ¿Hay algo más?
El caso es que al recoger la encuesta algunos datos se han perdido. Para no perder esa información se pide que completemos los datos con lo que sí sabemos y luego hagamos el análisis.
Me entregan dos ficheros. En uno tenemos las instancias completas y en el otro tenemos las instancias defectuosas.

## Mi planteamiento.
Primero me gustaría poder hacer el ejercicio sin instancias defectuosas. ¿Seré capaz de completarlo con un resultado coherente? ¿Debo elegir al azar un método de análisis o realizar varios y quedarme con el que más me guste o exacto? ¿Debo fiarme de los datos que me entregan?
Por último debo predecir los datos faltantes y con todos ellos volver a empezar.

## Modo de programación
Lo que haré será tener una "*hojaEnSucio.R*". En ella me siento libre de realizar todas las pruebas de código que desee. No tengo que ir borrando mis ensayos sino que las líneas se van acumulado consecutivamente. Aquellas líneas que se consoliden para la correcta ejecución del ejercicio se pasan al documento "*PasosFuncionan.R*"
 
## Avance
Primera aproximación: [imito lo de resources](https://github.com/meetsCode/Mod2T3Luis/wiki/Primera-aproximación:-imito-lo-de-resources#primera-aproximación-imito-lo-de-resources)  
Primera aproximación: [absorción de los datos](https://github.com/meetsCode/Mod2T3Luis/wiki/Primera-aproximación:-absorción-de-los-datos)  
Primera aproximación: [revisión datos](https://github.com/meetsCode/Mod2T3Luis/wiki/Revisión-datos)  
Primera aproximación: [el modelo knn](https://github.com/meetsCode/Mod2T3Luis/wiki/El-modelo-knn)  
Primera aproximación: [el modelo RF](https://github.com/meetsCode/Mod2T3Luis/wiki/El-modelo-rf)  
Primera aproximación: [predicciones](https://github.com/meetsCode/Mod2T3Luis/wiki/completar-tabla)