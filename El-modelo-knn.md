# Construir el modelo knn  
## Introducción
En este ejercicio hacemos dos modelos (o uno dos veces). El primero es para completar las soluciones faltantes del estudio. Una vez que tengamos todas las instancias completas hacernos un segundo modelo con el que concluir cual es el tipo de cliente que tenemos.  
Lo que sé es que tengo que usar esto:
* data splitting
* pre-processing
* feature selection
* model tuning using resampling
* variable importance estimation

## Completando las carencias.
Como se indica en la tarea tenemos dos ficheros resultantes de la encuesta. Uno con todos los campos bien rellenados y un segundo fichero al que le faltan campos. Con el primer fichero debo rellenar el segundo.  
Hago por lo tanto un modelo para rellenar el segundo.
### Set de train y test
Creo un trainSet y testSet. Antes lo hacía a mano. El paquete *caret* lo hace por mi.

#### data splitting
debo abandonar el código:
```R
trainPosition <- sample(x = nrow(dataFormated), 
                        size = (round(nrow(dataFormated)*0.75)) )
trainSet <- dataFormated[trainPosition, ]
testSet <- dataFormated[-trainPosition, ]
```
para adoptar algo así:
```R
# define an 75%/25% train/test split of the dataset
trainPosition <- createDataPartition(dataFormated$brand, p = .75, list = FALSE)
trainSet <- dataFormated[trainPosition,]
testSet <- dataFormated[-trainPosition,]
```
Es interesante ver que en la primera forma no se indica qué atributo es el importante y por lo tanto quizás se escoja un subconjunto no representativo. En la segunda forma indico que la columna clave es *brand* y por lo tanto  la función imagino que busca la manera de que haya suficientes representantes de cada clase para que no haya sesgo o desvío (bias). Esto era muy difícil de ver si lo hacía a mano.


### El modelo en sí
Con *caret* hay que crear tres líneas. Primero creo un objeto que llaman "control", marco la semilla para el cálculo y por último genero el modelo en sí.  
Realmente no sé para qué sirve esto del Control. Es que tampoco entiendo qué parámetros le estoy metiendo. Puf.
#### Cross-validation
primero debo programar el *cross-validation*. Esto ni tan siquiera lo hice a mano la vez anterior porque era muy complejo. Ahora es tan fácil como indicarlo en una línea de esa manera:
```R
#10 fold cross validation
fitControl <- trainControl(method = "repeatedcv", number = 10, repeats = 10)
```
Lo de *repeatedcv* imagino que significa que lo repita por CV (Cross-Validation)

#### El modelo en sí
El modelo lo llevo a cabo así:
```R
#train Stepwise Linear regression model
LMFit1 <- train(TotalSolarRad~., data = training, method = "leapSeq", trControl=fitControl)
```
En mi caso y como busco el KNN busco en la lista de esta web y lo dejo:

```R
knnModel <- train(brand ~.,
                  data=trainSet,
                  method="knn",
                  trControl=fitControl,
                  preProcess=c("center","scale"),
                  tuneLength=10)
```
Me ha tardado unos 10 minutos (23:06 hasta 23:16) en un MacBook pro de 2010 con 4Gigas de Ram y de dos núcleos. Se puso caliente la CPU.
#### resumen del resultado:
He observado resultados muy distintos en función de la semilla estadística usada.
##### semilla 1234 
con el código `set.seed(1234)`y tras los cálculos anteriores obtuve los mensajes:
```R
knnModel
#predictor variables
predictors(knnModel)
```
y devuelven:
````
k-Nearest Neighbors 

7501 samples
   6 predictor
   2 classes: 'Acer', 'Sony' 

Pre-processing: centered (34), scaled (34) 
Resampling: Cross-Validated (10 fold, repeated 10 times) 
Summary of sample sizes: 6750, 6751, 6751, 6751, 6751, 6750, ... 
Resampling results across tuning parameters:

  k   Accuracy   Kappa     
   5  0.5571924  0.03994642
   7  0.5762839  0.06455262
   9  0.5836717  0.06818617
  11  0.5904045  0.07014177
  13  0.5937499  0.06874443
  15  0.5957645  0.06476961
  17  0.6006151  0.06751793
  19  0.6022682  0.06497997
  21  0.6002817  0.05459267
  23  0.5982815  0.04525399

Accuracy was used to select the optimal model using  the largest value.
The final value used for the model was k = 19.

. . . 

[1] "salary"                                         "age"                                           
 [3] "elevelHigh_School_Degree"                       "elevelSome_College"                            
 [5] "elevelx4_Year_College_Degree"                   "elevelMaster_s_Doctoral_or_Professional_Degree"
 [7] "carBuick"                                       "carCadillac"                                   
 [9] "carChevrolet"                                   "carChrysler"                                   
[11] "carDodge"   . . .    

````
No entiendo el mensaje de "parameters" ¿Se limita a enumerarlos?

El caso es que K=19 es el ideal.  Pero la práctica me pide que Evalue en función de Accuracy y Kappa. El caso es que por Accuracy gana K=19 pero por Kappa gana K=11
NO SÉ HACER ESO!!!!!Por qué sacrifico el Kappa? 

##### semilla 998 
con el código `set.seed(998)` y tras los cálculos anteriores obtuve los mensajes:
```R
knnModel
#predictor variables
predictors(knnModel)
```
y devuelven:

```
> knnModel
k-Nearest Neighbors 

7501 samples
   6 predictor
   2 classes: 'Acer', 'Sony' 

Pre-processing: centered (34), scaled (34) 
Resampling: Cross-Validated (10 fold, repeated 10 times) 
Summary of sample sizes: 6751, 6751, 6751, 6751, 6751, 6750, ... 
Resampling results across tuning parameters:

  k   Accuracy   Kappa     
   5  0.5541795  0.02976663
   7  0.5713361  0.04999289
   9  0.5846143  0.06192704
  11  0.5908004  0.06425526
  13  0.5968798  0.06767589
  15  0.5989332  0.06539664
  17  0.5975860  0.05599329
  19  0.5953862  0.04497528
  21  0.5927337  0.03338779
  23  0.5927202  0.02843859

Accuracy was used to select the optimal model using  the largest value.
The final value used for the model was k = 15.
```
y 
```
> predictors(knnModel)
 [1] "salary"                                         "age"                                           
 [3] "elevelHigh_School_Degree"                       "elevelSome_College"                            
 [5] "elevelx4_Year_College_Degree"                   "elevelMaster_s_Doctoral_or_Professional_Degree"
 [7] "carBuick"                                       "carCadillac"                                   
 [9] "carChevrolet"                                   "carChrysler"                                   
[11] "carDodge"                                       "carFord" 
```
respectivamente.
Una tabla aquí estaría bien.  Puedo hacer una tabla si uso el paquete *pander*. Ver el código de *PasosFuncionan.R* función `pander()`


### Probando el modelo (testing).
Ahora pruebo el resultado el modelo con una cantidad de la que conozco el resultado.
#### con la semilla 1234
```R
> #make predictions
> examenModelo <- predict(knnModel, testSet)
> postResample(examenModelo, testSet$brand)
  Accuracy      Kappa 
0.60304122 0.06136794

> #plot predicted verses actual
> plot(examenModelo, testSet$brand)
```

¿Y aquí cómo comparo con lo que debería? ¿Si la Accuracy o la Kappa es mayor o menor es bueno o malo? ¿Cual es la diferencia asumible?
              Accuracy    Kappa
Para K=19     0.6022682  0.06497997  
Para testing  0.60304122 0.06136794
parece igual ¿Lo son?

![comparativa observado-calculado con testSet](https://github.com/meetsCode/Mod2T3Luis/blob/master/graficaTestSetPrueba.png)

#### con la semilla 998
```R
> #make predictions
> examenModelo <- predict(knnModel, testSet)
> postResample(examenModelo, testSet$brand)
  Accuracy      Kappa 
0.6166467 0.1063153

> #plot predicted verses actual
> plot(examenModelo, testSet$brand)
```
Con esta nueva semilla he mejorado de un 6% a un 10% de Kappa !!!!
Se puede ver como la diagonal de abajo a arriba ha engordado frente a la gráfica anterior.
![comparativa observado-calculado con testSet](https://github.com/meetsCode/Mod2T3Luis/blob/master/graficaTestSetPrueba2.png)  

Con Pander la cosa se vería así:... esto tengo que estudiarlo.
```R
ft_orig <- frqtab(wdbc$diagnosis)
pander(ft_orig, style="rmarkdown", caption="Original diagnosis frequencies (%)")

|  Acer  |  Sony  |
|:------:|:------:|
| 0.3782 | 0.6218 |

Table: Original frequencies (%)

```


|  Acer  |  Sony  |
|:------:|:------:|
| 0.3782 | 0.6218 |

Table: Original frequencies (%)

***

#performace measurment
postResample(testPredLM1, testing$TotalSolarRad)

#plot predicted verses actual
plot(testPredLM1,testing$TotalSolarRad)


## Conclusión.
Tengo un modelo con una accuracy y una kappa aceptables pero no buenas. Aún así tiro adelante con esto.
## Final.
Con el modelo ya construido voy al siguiente paso: [construir modelo RF](https://github.com/meetsCode/Mod2T3Luis/wiki/El-modelo-rf)