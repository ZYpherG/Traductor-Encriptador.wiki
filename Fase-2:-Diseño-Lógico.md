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

##  Implementación del Árbol AVL y Encriptación     

Cada línea de código está comentada para explicar su propósito dentro del proyecto.    
Esto incluye la definición de nodos, inserción en el árbol AVL, y el proceso de encriptación de palabras utilizando una palabra clave específica. Las capturas de pantalla proporcionan una representación visual de la implementación y ejecución del código.    


A continuación, se presenta la implementación del árbol AVL y el proceso de encriptación, con comentarios detallados para cada línea de código:    

Traductor en fase de idioma español a francés
  

![image](https://github.com/ZYpherG/Traductor-Encriptador/assets/163704995/240be12e-65cc-4460-826c-0353d0927f61)    

![image](https://github.com/ZYpherG/Traductor-Encriptador/assets/163704995/f9145d7b-30f1-4e5d-81ef-59494db66b0e)





Proceso de encriptación del idioma francés
 
 
![image](https://github.com/ZYpherG/Traductor-Encriptador/assets/163704995/cbf62dcf-97cc-42a6-bea6-4ecd5d77e0a4)    

![image](https://github.com/ZYpherG/Traductor-Encriptador/assets/163704995/adb37f65-150e-4ae3-bc00-dc541a08eb61)    

![image](https://github.com/ZYpherG/Traductor-Encriptador/assets/163704995/1fc1cd11-9078-471d-8f12-f3ce72c9892e)



 

Mostrar palabras en francés integradas al traductor    

![image](https://github.com/ZYpherG/Traductor-Encriptador/assets/163704995/08d6436c-08ea-4fc7-879e-86a9211f62fd)

 
Árbol AVL de la traducción al francés     

![image](https://github.com/ZYpherG/Traductor-Encriptador/assets/163704995/bee5c801-aa26-4dd2-9eb8-092c2988e89f)     

![image](https://github.com/ZYpherG/Traductor-Encriptador/assets/163704995/6ad6feaf-f0de-42df-8bb2-3bcf63ec3234)    




 
 
Traductor en fase de idioma español al alemán     

![image](https://github.com/ZYpherG/Traductor-Encriptador/assets/163704995/126bfbc3-3543-442c-a2ba-fc47d8723270)    

![image](https://github.com/ZYpherG/Traductor-Encriptador/assets/163704995/fb0211db-20e9-4cea-848d-f50d140c0163)


   
Proceso de encriptación del idioma alemán    

![image](https://github.com/ZYpherG/Traductor-Encriptador/assets/163704995/27f0409c-fb1c-4b6d-954c-746f6200d613)     

![image](https://github.com/ZYpherG/Traductor-Encriptador/assets/163704995/d2dd36ce-e43d-4285-9f4d-6ec1ee66d756)    


 
 
Mostrar palabras en alemán integradas al traductor     

![image](https://github.com/ZYpherG/Traductor-Encriptador/assets/163704995/07a290ee-b7cd-48d9-883f-73501868839f)    



 
Árbol AVL de la traducción al alemán    

![image](https://github.com/ZYpherG/Traductor-Encriptador/assets/163704995/cb2c0ca9-fb0d-4a23-89e7-18d5e4ba153b)     

![image](https://github.com/ZYpherG/Traductor-Encriptador/assets/163704995/002a5677-48b8-41f3-afcb-c20aa59f14e4)     

###   Alfabeto     

Este sistema de encriptación asigna un código único a cada letra del alfabeto.     
Las vocales se reemplazan con códigos que comienzan con "U" seguido de un número del 1 al 5.    
Las letras (excepto las vocales) se reemplazan con códigos que comienzan con "m" seguido de un número del 1 al 22.    
Las letras (excepto las vocales) se reemplazan con códigos que comienzan con "g" seguido de un número del 1 al 22.   

Requerimientos y Funcionamiento del proyecto, el sistema de encriptación debe realizar las siguientes acciones:    


Encriptar las Palabras: Leer la cadena de texto y reemplazar cada letra con su código correspondiente según el alfabeto de encriptación.     
   
   

Vocales:      

![2](https://github.com/ZYpherG/Traductor-Encriptador/assets/163704995/0ac10d4f-00ad-4494-9700-7d11a1b26443)


Abecedario:    

![202477](https://github.com/ZYpherG/Traductor-Encriptador/assets/163704995/261daf16-067b-425c-9fcd-1a1ff52c633c)    



####    Ejemplo de Encriptación    

Supongamos que queremos encriptar la palabra "hola":    


h → m6     
o → U4     
l → m9     
a → U1     
El resultado encriptado sería "m6U4m9U1".     


Esta encriptación garantiza que las palabras almacenadas y procesadas mantengan su confidencialidad y puedan ser sugeridas o buscadas de manera segura en el sistema.
