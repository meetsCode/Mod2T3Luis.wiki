# Escoger el modelo 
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
Creo un trainSet y testSet. Antes lo hacía a mano. Caret lo hace por mi.

#### data splitting
debo abandonar el código:
````
trainPosition <- sample(x = nrow(dataFormated), 
                        size = (round(nrow(dataFormated)*0.75)) )
trainSet <- dataFormated[trainPosition, ]
testSet <- dataFormated[-trainPosition, ]
````
para adoptar algo así:
````
# define an 75%/25% train/test split of the dataset
trainPosition <- createDataPartition(dataFormated$brand, p = .75, list = FALSE)
trainSet <- dataFormated[trainPosition,]
testSet <- dataFormated[-trainPosition,]
````
Es interesante ver que en la primera forma no se indica qué atributo es el importante y por lo tanto quizás se escoja un subconjunto no representativo. En la segunda forma indico que la columna clave es *brand* y por lo tanto  la función imagino que busca la manera de que haya suficientes representantes de cada clase para que no haya sesgo o desvío (bias). Esto era muy difícil de ver si lo hacía a mano.


### El modelo en sí
Con Caret hay que crear tres líneas. Primero creo un objeto que llaman "control", marco la semilla para el cálculo y por último genero el modelo en sí.  
Realmente no sé para qué sirve esto del Control. Es que tampoco entiendo qué parámetros le estoy metiendo. Puf.
#### Cross-validation
primero debo programar el Cross-validation. Esto ni tan siquiera lo hice a mano la vez anterior porque era muy complejo. Ahora es tan fácil como indicarlo en una línea de esa manera:
````
#10 fold cross validation
fitControl <- trainControl(method = "repeatedcv", number = 10, repeats = 10)
````
Lo de *repeatedcv* imagino que significa que lo repita por CV (Cross-Validation)

#### El modelo en sí
El modelo lo llevo a cabo así:
````
#train Stepwise Linear regression model
LMFit1 <- train(TotalSolarRad~., data = training, method = "leapSeq", trControl=fitControl)
````
En mi caso y como busco el KNN busco en la lista de esta web y lo dejo:

````
knnModel <- train(brand ~.,
                  data=trainSet,
                  method="knn",
                  trControl=fitControl,
                  preProcess=c("center","scale"),
                  tuneLength=10)
````
Me ha tardado unos 10 minutos (23:06 hasta 23:16) en un MacBook pro de 2010 con 4Gigas de Ram y de dos núcleos. Se puso caliente la CPU.


***

#predictor variables
predictors(LMFit1)


#make predictions
testPredLM1 <- predict(LMFit1, testing)


#performace measurment
postResample(testPredLM1, testing$TotalSolarRad)

#plot predicted verses actual
plot(testPredLM1,testing$TotalSolarRad)