### Documento de Entrega – Proyecto 1 – Etapa 2 

Sebastián Palma – 202222498 

María Paula Murillo – 202224530 

Juan Esteban Vásquez – 202220053 

## Sección 1. 

En esta parte del trabajo, decidimos tomar los pasos realizados en la etapa 1 en términos de transformación y creación del modelo, intentando lograr que el Pipeline generado se encargara de tomar la totalidad del set de datos para procesarlos fácilmente. Luego, decidimos reemplazar algunos pasos por otros que resultaron ser muy útiles, como por ejemplo unificando algunos pasos para que resultara un poco más eficiente el nuevo modelo. Finalmente, se exporta el Pipeline en un archivo por el nombre de modelo_entrenado.pkl, pues preferimos utilizar Pickle y no Joblib por su facilidad de manejo. 
![image](https://github.com/user-attachments/assets/d1c17a89-8717-45c0-89e4-466c1ef8709c)
 

 

Luego, al crear el API de manejo de solicitudes con un front y un back, utilizamos FastAPI y Uvicorn para la creación de la página local en HTML y para el manejo de las solicitudes en formato JSON y CSV. Creamos los dos endpoints, cada uno con sus respectivas restricciones y manejos de datos para generar las predicciones y el re-entreno del modelo de manera sencilla, comprensible y además rápida. Probando los dos endpoints, verificamos que efectivamente se lanzan valores correctos para cada uno, donde en el primer caso se muestra una predicción por cada texto y además enseña las probabilidades de que sea verdadera y falsa.  
![image](https://github.com/user-attachments/assets/c1c45b23-4e76-4198-a39f-9a7266389f17)

 

Para el segundo, verificamos que luego de entrenar al modelo (con una cantidad significativa de datos), enseña de manera apropiada las métricas correspondientes (recall, f-score y precisión). De esta forma, consideramos esta sección estaba realizada de manera adecuada. Para la realización de este endpoint presentamos diferentes ideas sobre como el usuario podría reentrenar el modelo: 

# Entrenamiento desde cero **(Sebastian Palma)**:

El usuario ingresa las noticias que le gustaría que el modelo aprendiera por medio de un archivo CSV que contenga la columna “Titulo”, “Descripción” y “Label”. Esto para reentrenar el modelo nuevamente teniendo en cuenta solo estas nuevas noticias ingresadas por el usuario. Con esto el usuario podría entrenar el modelo con noticias más recientes y específicas que el usuario considere importantes. Sin embargo, al reentrenarlo sin tener en cuenta los datos antiguos, se necesita que el usuario ingrese una gran cantidad de noticias para generar un modelo fiable.  

 

# Entrenamiento por Incremental de datos **(Juan Esteban Vásquez)**:  

Con este método el modelo ya entrenado se reentrena continuamente cada vez que recibe nuevos datos. Esto elimina la necesidad de entrenar desde cero. Una de las ventajas de este método es su rapidez y eficiencia. Es mayormente usado cuando se reciben datos constantemente o en tiempo real. Por el contrario, una de sus desventajas es que no todos los modelos soportan hacer actualizaciones contantes. 

 

# Fine-Tuning **(María Paula Murillo)**: 

Con este método se toma el modelo ya funcional y entrenado, y se refina un poco más usando nuevos conjuntos de datos. Esta forma ahorra recursos computacionales y permite una adaptación fácil y rápida de ser necesario. Los entrenamientos no se realizan tan seguido como en el entrenamiento incremental, sino cada vez que hay un conjunto de datos lo suficientemente grande. Un problema que puede generar fine-tunning es que si los datos no están bien balanceados pueden sesgar el modelo.  

Finalmente, entre todas las propuestas decidimos implementar la del Entrenamiento desde cero.  
![image](https://github.com/user-attachments/assets/4e9335c4-1a32-4f1d-929a-d4411442076b)


## Sección 2. 

# Descripción del usuario/rol de la organización que usará la aplicación 

La aplicación está dirigida para editores de medios de comunicación, periodistas y verificadores de datos o fact-checkers. Estos usuarios necesitan una herramienta confiable para el análisis e identificación de noticias falsas para poder tomar decisiones basadas en la información recolectada. De esta manera, el proceso de negocio se relaciona a la manera en la que la aplicación debe apoyar a la identificación de procesos de verificación de contenido escrito en medios de comunicación, especialmente en los masivos. Esto ayuda a fortalecer la credibilidad de las fuentes de datos y de los mismos usuarios que utilicen la aplicación, al tener una barrera adicional de verificación de validez de la información. Finalmente, identificamos que es importante contar con 3 factores especialmente útiles para los usuarios, que serían la agilidad con la que se procesa la información a comparación de métodos manuales o de comparación masiva, proporcionar información con evidencias para respaldar decisiones editoriales y además mitigación de riesgos a nivel de trabajo con noticias que puedan ser ambiguas o incoherentes en ciertos aspectos. 

# Recursos informáticos y aplicación 

Identificamos que los recursos que son requeridos en este punto del proyecto no son realmente muchos. Una máquina con capacidades decentes de procesamiento y con una memoria RAM capaz de manejar eficazmente datos basta. Es decir, para el modelo seleccionado, con un dataset de hasta decenas de miles de entradas se puede lograr en dispositivos de capacidades regulares. Sin embargo, si se llevase a un nivel más avanzado de lo que se puede lograr, y la cantidad de noticias que se podrían alimentar al modelo, estaríamos hablando de horas de entrenamiento de un modelo. En este caso, se requeriría de plataformas cloud o servidores con mayores capacidades de procesamiento. En futuras iteraciones también se podría considerar un sistema de API en el que un recurso externo pudiera integrar esta capacidad de verificación de noticias de manera mucho más sencilla. 

Sin embargo, encontramos también que esta aplicación cuenta con sus riesgos, pues es cierto que a pesar de que puede ser muy útil, no es 100% preciso, pues es muy complejo identificar la veracidad de una noticia por solamente su contenido y por las palabras que se utilizan en una noticia. Además, pueden llegar a existir problemas relacionados con la privacidad de los usuarios si se procesan datos sensibles, por lo que debe darse un buen manejo de la información sensible de acuerdo con las leyes de los territorios en donde se haga disponible esta aplicación para evitar problemas legales. 

## Sección 3. 

Se realizaron pruebas de uso con distintos individuos. Posteriormente, las personas completaron una encuesta acerca de su experiencia al usar la aplicación. Los resultados se pueden visualizar en las siguientes graficas.  

# Pregunta 1. 

![image](https://github.com/user-attachments/assets/ba40d8ee-e581-4abc-ac16-036adf8706b0)
 

# Pregunta 2. 

![image](https://github.com/user-attachments/assets/ad8f372a-0fcf-4111-ae95-3dc7fed3e83e)


# Pregunta 3. 

![image](https://github.com/user-attachments/assets/eb9b04a3-4e8b-48b2-82ce-944b1aa5a963)


# Pregunta 4. 

 
![image](https://github.com/user-attachments/assets/3163ddec-6cb3-40c7-90e2-03e4ee941df5)

 

# Pregunta 5. 

![image](https://github.com/user-attachments/assets/d4721dd4-2495-4e18-a67f-67e8e19f3ab7)
 

# Pregunta 6. 

![image](https://github.com/user-attachments/assets/ac23ac17-2998-497e-afc7-0fd1efcad77f)
 

# Pregunta 7. 

![image](https://github.com/user-attachments/assets/317df6bb-8831-40e3-8c1a-96ca19d77315)


Con estos resultados podemos concluir que en términos generales la aplicación es fácil de usar, entender y útil para las personas. A pesar de esto, hay una oportunidad de mejora para hacer la aplicación aún más accesible y los resultados más fáciles de entender. 

## Sección 4. 

La distribución del trabajo que tuvimos fue equitativa, pues consideramos que era lo más correcto. De todas maneras, estuvimos en constante comunicación y logramos colaborar entre nosotros en los momentos en que hubo confusiones o problemas relacionados al desarrollo del código. Definimos que cada integrante recibiría aproximadamente un 33.3% de la carga del trabajo, y en general podemos penar que así fue. Además, definimos los siguientes roles, como fueron propuestos en la guía de trabajo: 

**Líder del Proyecto:** Sebastián Palma 

**Ingeniero de Datos:** Sebastián Palma 

**Ingeniero de Software (diseño y resultados):** Juan Esteban Vásquez 

**Ingeniero de Software (aplicación final):** María Paula Murillo 

De esta manera intentamos asegurarnos de que el proyecto se realizara de manera adecuada y que se lograra repartir el trabajo de la manera más equitativa posible.  


Los trabajos se dividieron de la siguiente forma:

API(4 horas): Juan Vasquez
Front(4 Horas): María Paula Murillo
Pipeline (4 Horas): Sebastián Palma
Video (30 minutos): Sebastián Palma

El documento fue trabajado y editado por todos los integrantes del equipo