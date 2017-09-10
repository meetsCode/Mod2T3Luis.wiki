# Primera aproximación: absorción de los datos

## De excel a csv.
Como solo conozco el comando de absorción de .csv uso el LibreOffice para transformarlo. Observo que el fichero contiene datos en formato muy distinto del que se exige por parte del ejercicio. 
El fichero tiene dos pestañas (libros) en la segunda está la información: las instancias y en la primera está la leyenda de los códigos de de las columnas que son categóricos.
Cuando guarde el documento como .csv tengo eu vigilar que las comas quedan substituidas por puntos.
Las columnas sueldos y prestamos tienen más decimales de los que deberían pero los voy a dejar tal cual y lo arreglaré desde R. 
Observo que los nombres de las columnas no son como en la actividad se espera. También lo cambiaré desde R.   
## Código en R.

Las etiquetas **levels** y **labels** ayudan a resolver el problema de la factorización.

``
factor(dataRaw, levels = c(0, 1, 2, 3, 4),
                labels = c("Less_than_High_School_Degree",  
                           "Master_s_Doctoral_or_Professional_Degree"))
``

como se ve

