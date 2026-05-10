# Pipeline de Análisis — Heart Disease Dataset

Análisis exploratorio del dataset cardiovascular de la UCI.

El pipeline carga, limpia y analiza 303 registros clínicos para explorar patrones asociados a enfermedades cardíacas.

## Autor

Mario José Morales Barquero

Instituto de Analítica y Negocios — Lima, Perú

Curso 1: Git & GitHub para Data Science

## Instalación

pip install ucimlrepo pandas matplotlib seaborn

## Ejecución

Abrir y ejecutar el notebook main.ipynb en orden.

## Estructura del proyecto

data/ Datos generados por el notebook ignorados por Git

outputs/ Figuras y resúmenes generados ignorados por Git

main.ipynb Notebook principal del pipeline

README.md Descripción del proyecto

.gitignore Archivos excluidos del control de versiones

## Historial de la Fase 1

6103d0e (HEAD -> main) feat: analisis exploratorio con tres visualizaciones
385128f feat: limpieza de valores invalidos y duplicados
cc6e475 feat: inspeccion inicial del dataset
39fd04b feat: cargar dataset cardiovascular desde UCI
5e7e544 chore: agregar notebook principal del pipeline
cf13dbd chore: inicializar estructura del proyecto


## Resultado clave
El 45.9% de los pacientes del dataset presenta enfermedad cardíaca.


## Decisiones del historial

En la Fase 2 se usó `git reset HEAD~1` para deshacer un commit cuyo mensaje no era descriptivo ("cambios"). Los archivos modificados se conservaron y se volvieron a commitear con un mensaje que explica claramente qué cambió y por qué.

Esta práctica es útil antes de hacer push al remoto, cuando aún es posible reescribir el historial local sin afectar a otros colaboradores.


- Rama visualizaciones: boxplot de colesterol agregado.
- Rama visualizaciones: boxplot de colesterol agregado.
- Rama estadisticas: resumen por grupo de edad agregado.

## Historial final del proyecto

* 1dc8f70 docs: documentar correccion de historial en README
* 04998a5 docs: agregar resultado clave del EDA en README
* 7d1b9c8 docs: registrar historial de fase 1 en README
* 6103d0e feat: analisis exploratorio con tres visualizaciones
* 385128f feat: limpieza de valores invalidos y duplicados
* cc6e475 feat: inspeccion inicial del dataset
* 39fd04b feat: cargar dataset cardiovascular desde UCI
* 5e7e544 chore: agregar notebook principal del pipeline
* cf13dbd chore: inicializar estructura del proyecto
