El problema que tenia con mi script era que no se estaban almacenando la información del botón presionado de manera correcta en el array de la contraseña. 

Para solucionar esto lo que hice fue cambiar la parte que leía que botón estaba presionado para el defuse de la bomba. antes estaba tratando de usar ejemplo
un solo if para los 3

`PasswordTry[x] = evBtnsData;`

para solucionarlo deje esa idea atras e hice 
cada uno dentro de su propio if

`PasswordTry[x] = X_BTN;`