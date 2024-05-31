# Fase 2: Diseño Lógico


En esta fase se agrega la estructura de Árbol AVL al proceso de cargar y buscar las palabras en el archivo, lo que permite guardar el historial de búsqueda del usuario, encriptando las palabras buscadas para posteriormente sugerirle cuáles son las palabras más buscadas por él.    

Para el proceso de encriptación, se utiliza la siguiente clave:
Palabra clave: Umg    

U representa todas las vocales.    
m representa todas las letras minúsculas del alfabeto menos las vocales.    
g representa todas las letras mayúsculas del alfabeto menos las vocales.    

Se leen las cadenas de texto y se reemplazan las vocales y letras, generando tres archivos resultantes:    

Un archivo con la llave, que contendrá la palabra "Umg".    
Un archivo con la conversión resultante.    
Un archivo con la información original.    