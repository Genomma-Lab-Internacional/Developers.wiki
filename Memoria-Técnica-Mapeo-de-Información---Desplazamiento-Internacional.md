## Tabla de Contenido
1. Resumen ejecutivo
2. Mapeo Información por país
* USA
* CARICAM
* Colombia
* Perú
* Ecuador
* Brasil
* Argentina
* Cono Sur
3. Catálogos para el Cruce de información GLI
* Maestro Productos
* Maestro Sucursales
* Matriz de Precios
* Calendario Interno
4. Diccionario de objetos
* Estructura Consolidados País

## Resumen Ejecutivo

El Presente documento busca documentar la estructura de información correspondiente al desplazamiento semanal de la empresa a nivel global, por lo cual se indicarán los servidores, data base, tablas, vistas con las cuales se puede obtener la información de cada uno de los países. Se realizará en tres fases las cuales serán:

•	Tablas que contienen la información por cliente y consolidados.
•	Catálogos para cruzar información (Productos, Clientes, Tipos de Cambio)
•	Diccionario de los objetos que conforman las tablas.
•	Vistas que facilitan la consulta y relación entre las tablas

La información actualmente se toma de dos instancias APPSGL y SFEDWH01, en APPSGL se toma los consumibles para los entregables en aplicativos web (War Room), la información para otros consumibles (Cubo de Información, QlikSense, etc ) se toman de SFEDWH01.

Los permisos para entrar a estas instancias se solicitan al equipo de IT e iran directo a la cuenta del usuario, la única cuenta genérica que se puede generar sería para el caso de QlikSense con el dominio de Infovisontv.

La información de los clientes la dividiremos en:
•	B2B (Servicio de empresa a empresa, información que nos comparte directamente e cliente desde su portal)
•	No B2B (Información compartida en archivos planos via e-mail)
•	Inactivos (Clientes que ya no comparten información)











IMPORTANTE: La información incluida en este documento ha sido preparada para ser utilizada en el contexto de este proyecto. No debe ser utilizada como modelo o precedente en ninguna situación fuera del propósito. Este documento no debe ser copiado o reproducido por ningún medio. Se ha realizado un gran esfuerzo en la preparación de este documento para asegurar que la información presentada es correcta al momento de impresión. 
El material contenido en este documento tiene información confidencial que pertenece a Genomma Lab Internacional. No podrá ser utilizada, fotocopiada, duplicada o revelada para cualquier propósito diferente a los indicados por Genomma Lab Internacional, quien tendrá el derecho de duplicar, utilizar o revelar la información.
2	MAPEO DE INFORMACIÓN POR PAÍS

USA. Cuenta actualmente con información de 8 clientes activos:
Servidor: SFEDWH01
Database: Gnm_MasterOp

 
