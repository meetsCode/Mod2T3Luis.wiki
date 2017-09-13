# Primera aproximación: revisión datos
## Introducción
La revisión de los datos es una tarea obligatoria que no debo saltarme nunca.
## Formato correcto.
Lo primero es ver si todos las columnas tienen los datos en el formato deseado. En este caso es si son enteros o float los que deben serlo y si son categóricas las que lo deban ser. En el caso de las categóricas puede ser necesario ver si están todas las clases.
## Tengo NA?
Luego buscar NA (si es que no salieron ya en el párrafo anterior).
## Filas tramposas
Luego buscar filas que sean copias de otras (trampas en los instancias).
## Operaciones correctas.
Luego buscar columnas que sean resultados de operaciones de otras. ¿Están los cálculos bien hechos? No debo fiarme y repasarlos yo.
## Outliers
Los outliers son cifras que se salen del comportamiento del grupo. ¿Son correctas? ¿Las debo eliminar por incorrectas o por el contrario su comportamiento es especial y debo atenderlas? En cualquier caso debo anotar las que quito y porqué.
## Columnas
¿Entiendo lo que representa cada columna? ¿Su nombre lo representa o lleva a confusión? ¿Tienen sentido sus valores/Unidades?
### Correlación, Overfit
¿Hay columnas relacionadas que contienen dos veces la misma información. Hay métodos muy sensibles al overfit y eso hay que tenerlo en cuenta.
## Final
Cuando los datos están limpios puedo pasar al siguiente paso: [el modelo knn](https://github.com/meetsCode/Mod2T3Luis/wiki/El-modelo-knn)