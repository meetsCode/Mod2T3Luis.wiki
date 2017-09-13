# Construir el modelo RF (Random Forest)  
## Introducción
En este ejercicio corresponde al punto 3.4 del Plan of Attack. La intención es repetir los cálculos anteriores pero con un modelo distinto, el Random Forest (RF). Una vez que tengamos ambos estudios compararemos los resultados y escogeremos a uno de ellos para realizar la predicción de los datos faltantes.
No tengo claro aún cómo podremos dar consejos a los ejecutivos para dirigir mejor a la empresa.
En el punto anterior nos pedían que tuviéramos en cuentas estos puntos:
* data splitting
* pre-processing
* feature selection
* model tuning using resampling
* variable importance estimation
De lo anterior los tres últimos puntos no sé cómo abordarlos. ¿Feature selección? ¿Cómo puedo hacer eso con variables categóricas (en este caso nominales)? Con contínuas lo tenía claro: `cor()` era la función delatora. Creo que voy a salirme de R para volver a Weka porque tenía una manera de visualizar los datos muy cómoda.


## Set de train y test
Para poder comparar RF y knn debo usar los mismos datos. En este caso usaré de la misma manera los mismos trainSet y testSet. En este apartado, por lo tanto no hago nada. 

## Cross-validation
Al igual que en punto anterior usaré el mismo control de Cross-validation que ya está generado. Eso me permite comparar correctamente los resultados.

## El modelo en sí
El modelo es fácil de implementar:

```R
knnModel <- train(brand ~.,
                  data=trainSet,
                  method="rf",
                  trControl=fitControl,
                  #preProcess=c("center","scale"),
                  metric="Accuracy",
                  tuneLength=3)
```
Me ha tardado unos 10 minutos (19:07 hasta 19:17) en un MacBook pro de 2010 con 4Gigas de Ram y de dos núcleos. Se puso caliente la CPU.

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