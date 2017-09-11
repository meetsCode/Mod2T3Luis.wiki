# Primera aproximación: absorción de los datos

## De excel a csv.
Como solo conozco el comando de absorción de .csv uso el LibreOffice para transformarlo. Observo que el fichero contiene datos en formato muy distinto del que se exige por parte del ejercicio. 
El fichero tiene dos pestañas (libros) en la segunda está la información: las instancias y en la primera está la leyenda de los códigos de de las columnas que son categóricos.
Cuando guarde el documento como .csv tengo eu vigilar que las comas quedan substituidas por puntos.
Las columnas sueldos y prestamos tienen más decimales de los que deberían pero los voy a dejar tal cual y lo arreglaré desde R. 
Observo que los nombres de las columnas no son como en la actividad se espera. También lo cambiaré desde R.   
## Código en R.
Este es una representación de las líneas más importantes de este código.
````
. . .
dataFormated$salary <- round(dataRaw$salary, digits = 2)  
. . .   
dataFormated$credit <- as.integer(dataRaw$credit)   
. . .    
dataFormated$brand <- factor(dataRaw$brand, levels = 0:1,
                               labels = c("Acer", "Sony"))
````
Las etiquetas **levels** y **labels** ayudan a resolver el problema de la categorización ( factor() ).
e


## Final
Cuando sé que datos están bien absorvidos puedo pasar al siguiente paso: [revisión de los datos absorbidos](https://github.com/meetsCode/Mod2T3Luis/wiki/Revisión-datos)