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

Los tres últimos puntos no sé cómo abordarlos. ¿Feature selección? ¿Cómo puedo hacer eso con variables categóricas (en este caso nominales)? Con contínuas lo tenía claro: `cor()` era la función delatora. Creo que voy a salirme de R para volver a Weka porque tenía una manera de visualizar los datos muy cómoda.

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
Me ha tardado 1 hora y 32 minutos (19:07 hasta 20:39) en un MacBook pro de 2010 con 4Gigas de Ram y de dos núcleos. Se puso caliente la CPU.

#### resumen del resultado:
He observado resultados muy distintos en función de la semilla estadística usada.
##### semilla 1234 
con el código `set.seed(1234)`y tras los cálculos anteriores obtuve los mensajes:
```R
> examenModeloRF <- predict(modelRF, testSet)  #make predictions
> postResample(examenModeloRF, testSet$brand)  #performace measurment
 Accuracy     Kappa 
0.9215686 0.8335783 
> 
> # Accuracy      Kappa 
> # 0.60304122  0.06136794
> # Esto es más o menos que lo de antes? K=19  0.6022682  0.06497997 ? parece igual ¿Lo es?
> 
> plot(examenModeloRF, testSet$brand) #plot predicted verses actual
> # Esto es como la matriz de confusión pero puesto en modo gráfico. 
> # ¡Ojo! que la diagonal gráfica hay que leerla con la diagonal contraria a cuando se muestra con datos.
> confusionMatrix(examenModeloRF, testSet$brand)
Confusion Matrix and Statistics

          Reference
Prediction Acer Sony
      Acer  852  103
      Sony   93 1451
                                          
               Accuracy : 0.9216          
                 95% CI : (0.9103, 0.9318)
    No Information Rate : 0.6218          
    P-Value [Acc > NIR] : <2e-16          
                                          
                  Kappa : 0.8336
```


***



## Conclusión.
Tengo un modelo con una accuracy y una kappa aceptables pero no buenas. Aún así tiro adelante con esto.
## Final.
Con el modelo ya construido voy al siguiente paso: [completar tabla](https://github.com/meetsCode/Mod2T3Luis/wiki/completar-tabla)