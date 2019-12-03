
Cargar la Información al `Excel` que se encuentra en la Ruta:

[\\sfenas02a\DashboardQlikSense\CARTERA](\\sfenas02a\DashboardQlikSense\CARTERA)

1. Descargar la Base Cuentas por Cobrar que envían al correo. 
2. La estructura del `Excel` de Origen y el destino es exactamente igual solo copiar los datos después del histórico.

![Cuentas por cobrar](https://genommalabimages.s3.amazonaws.com/cuentasporcobrar.jpg)

Al `Excel` de destino agregar el `TmpID` de la Base que se cargará en el siguiente  ejemplo sigue `20191001`.

![Cuentas por cobrar](https://genommalabimages.s3.amazonaws.com/cuentasporcobrar2.jpg)

Actualizar los datos del `Excel` para que se Transforme la información en una sola columna la información se visualiza en la Hoja `Transform` guardar el `Excel` y cerrarlo.

3. Ingresar  a `Qlik Sense Hub`:

[https://172.16.20.81/hub/my/work](https://172.16.20.81/hub/my/work) 

En el área Work buscar la aplicación `CuentasCobrar-V3` en la esquina superior izquierda dirigirnos al `Data Load Editor` en el apartado `SQL` visualizar el script y modificar la `FechaFactura`.
La primer Fecha es la `(Fecha a Visualizar)-12 Meses` y la Segunda Fecha es la Fecha a Visualizar Ejemplo: si el mes a visualizar es Octubre la primer fecha seria  `20181101`  y la segunda `20191031`.
Cargar la aplicación con `Load Data`.

![Cuentas por cobrar](https://genommalabimages.s3.amazonaws.com/cuentasporcobrar3.jpg)

![Cuentas por cobrar](https://genommalabimages.s3.amazonaws.com/cuentasporcobrar4.jpg)

4. Para publicar la aplicación Dirigirnos al `Qlik Management Console`:

[https://172.16.20.81/qmc/apps](https://172.16.20.81/qmc/apps)

Seleccionar la aplicación y publicarla  seleccionar el `Stream Everyone`.

![Cuentas por cobrar](https://genommalabimages.s3.amazonaws.com/cuentasporcobrar5.jpg)

![Cuentas por cobrar](https://genommalabimages.s3.amazonaws.com/cuentasporcobrar6.jpg)

