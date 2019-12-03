1. Tener acceso a la ruta compartida:
[\\sfenas02a\DashboardQlikSense\INNOVACIÓN](\\sfenas02a\DashboardQlikSense\INNOVACIÓN)
Depositar los archivos con el mismo nombre, reemplazar  los anteriores.

![Innovacion](https://genommalabimages.s3.amazonaws.com/innovacion.JPG)

Se encuentran 4 Archivos xls son necesarios para cargar el dashboard de innovación.
2. Ingresar a `Qlik Sense Hub` -> [https://172.16.20.81/hub/my/work](https://172.16.20.81/hub/my/work)
con las siguientes credenciales:
3. En la sección `Work` Abrir la aplicación `Extractor información`

![Innovacion](https://genommalabimages.s3.amazonaws.com/innovacion2.JPG)

Cargar la Aplicación Load Data esta aplicación Genera Los `QVD`'s.
4. Abrir la aplicación `Transformer Innovación` –>  Cargar la aplicación `Load Data`, esta aplicación renombra los campos de los `QVD`´s.

![Innovacion](https://genommalabimages.s3.amazonaws.com/innovacion3.JPG)

5. Abrir `Qlik Management Console` -> [https://172.16.20.81/qmc/](https://172.16.20.81/qmc/)
Click en `Tasks`.

![Innovacion](https://genommalabimages.s3.amazonaws.com/innovacion4.JPG)

Se mostrarán todas las aplicaciones publicadas seleccionar la tarea con nombre `Innovacion` y click en `start`, iniciara la carga de información , para monitorear cuando la carga este completa click  en el botón Reload.

![Innovacion](https://genommalabimages.s3.amazonaws.com/innovacion5.JPG)






