
## Estructura para definir pruebas (según charla de QA)

- Nombre de Caso de Prueba
- Prioridad = { Menor , Mayor , Crítica , Bloqueo }
- Precondiciones:
  * Precond_1
  * Precond_2
  * ...
- Descripción: 
  * Breve explicación de qué aspecto verifica la prueba
- Pasos
  * (acción , resultado esperado)
  * (acción , resultado esperado)
  * ...

**NOTAS**
- Pasos <= 20, sino pensar en dividir el caso en más casos
- Jerarquizar casos de prueba, para que si hay que realizar uno, 
  se prueban los que dependen de él y no todo de nuevo
~~~
        *Si hay cambios por los que hay probar F, se prueban G y H también
   A --- B ---- C ---- D
          \
              E --- F ---- G     
                     \ 
                      ---- H
~~~

## Casos de Prueba para Funcionalidad Implementada

#### Requisitos previos (para cualquier caso de prueba) :  
* Tener la app instalada


#### 1) Descarga de layouts
- Prioridad: Menor
- Descripción: verifica que puedan descargarse layouts de un servidor válido
- Precondiciones: 
	- Estar en actividad `Available Layouts`
	- Tener un servidor válido configurado

| Paso | Resultado esperado |
|-----|-----|
|Presionar algún botón con el nombre de un layout  | 1. Se abre un diálogo informando que se está consultando el lenguaje local. <br>*Si  no está el local sale una lista con los lenguajes disponibles y se notifica con un Toast.* <br>2. Finalmente aparece un nuevo diálogo con el nombre del layout y la descripción del mismo.
|Presionar `Descargar`| 1. Aparece un diálogo de `Descargando...` <br> 2. Desaparece el diálogo y se notifica de estado de la operación  por un Toast (éxito o fracaso). <br>3. En el directorio `...osmtracker/layouts/` se crea una carpeta con el nombre del layout (si usa ícono) y su archivo xml `nombre_iso.xml`. <br>4. En `Buttons Presets` se lista el layout descargado|

#### 2) Funcionalidad del diálogo `Github Repository Settings`
- Prioridad: Menor
- Descripción: se verifica el correcto funcionamiento del diálogo que se utiliza para configurar el servidor que se consulta
- Precondiciones: 
	- Estar en `AvailableLayouts` .
	- Internet
	
| Paso | Resultado esperado |
|-----|-----|
|Presionar el botón de configuración|Se muestra el diálogo de configuración de servidor|
|Presionar `default`| 1. Se inhabilita el checkbox presionado y se habilita el opuesto <br> 2. Se bloquean los tres campos de texto <br> 3. Los campos de texto se llenan con los datos por defecto|
|Presionar `custom`| 1. Se inhabilita el checkbox presionado y se habilita el opuesto <br> 2. Se habilitan los tres campos de texto <br>|
|Presionar `cancel`|1. Se cierra el diálogo |
|Presionar save| 1. Se cierra el diálogo <br> 2. Se notifica la validez o invalidez de los datos ingresados|


#### 3) Verificar correctitud de los `Github Repository Settings` por defecto
- Prioridad: Menor
- Descripción: se verifica que el servidor que se consulta por defecto es correcto, para evitar error al iniciar `AvailableLayouts`
- Precondiciones: 
	- Estar en `AvailableLayouts` y presionar el botón de configuración.
	- Internet
	
| Paso | Resultado esperado |
|-----|-----|
| Presionar el checkbox `default` |Los campos de texto __no__ quedan vacíos|
| Presionar `save`|Toast informando que el servidor es __válido__ |

#### 4) Borrado de layouts
- Prioridad: Menor
- Descripción: se prueba que al borrar un layout se borren todos sus archivos relacionados.
- Precondiciones: 
	- Estar en `ButtonsPresets`
	- Tener almenos un layout descargado
	
| Paso | Resultado esperado |
|-----|-----|
|Mantener presionado un layout| Aparece un menú con `Update and Install` y `Delete`|
|Presionar `delete` | Aparece un diálogo de confirmación|
|Presionar `yes` | Se muestran dos diálogos: <br> 1. El archivo se ha borrado <br> 2. El directorio se ha borrado (si se usaban íconos) <br> 3. Se borra el archivo `xml` y opcionalmente la carpeta de íconos del directorio `.../osmtracker/layouts/` |

#### 5) Consulta de los layouts disponibles en el servidor configurado
- Prioridad: Menor
- Descripción: se verifica que la app sea capaz de consultar los layouts disponibles en el servidor
- Precondiciones: 
	- Estar en `ButtonsPresets`

| Paso | Resultado esperado |
|-----|-----|
|Presionar `(+)`|Se listan los layouts correspondientes a los que realmente se encuentran en la ubicación configurada (servidor). <br> __Si__ no hay ninguno, se muestra un TextView informándolo|

#### 6) Cambio entre layouts
- Prioridad: Menor
- Descripción: se asegura que la app es capaz de cambiar de layout
- Precondiciones:
	- Tener al menos un layout descargado
	- Estar en `ButtonsPresets`

| Paso | Resultado esperado |
|-----|-----|
|Presionar un layout|Se desmarca el anterior y se selecciona __solo__ el presionado|
|Ir a `TrackLogger`|Se muestran los botones y sus labels correspondientes al layout|


## Casos de Prueba para Funcionalidad Anterior

#### 7) Grabar una traza

- Prioridad: Menor
- Descripción: se asegura que la app es capaz de grabar nuevas trazas
- Precondiciones:
	- GPS activado y conexión establecida
	- Tener seleccionado un layout válido
	- Posicionarse en `TrackManager`

| Paso | Resultado esperado |
|-----|-----|
|Presionar `(+)`| Se abre `TrackLogger` y se muestran los botones del layout|
|Presionar algún botón| Se muestra un Toast informando que se registró el elemento|
|Presione el `diskette`| 1. Vuelve a `TrackManager` y se lista la nueva traza <br> 2. El valor de `Trackpoints` es igual a la cantidad de botones presionado durante la grabación|


#### 8) Exportar una traza a gpx
- Prioridad: Menor
- Descripción: verifica que la app es capaz de exportar una traza a `gpx` correctamente
- Precondiciones:
	- Almenos una traza ya grabada
	- Memoria disponible para la exportación
	- Estar en `TrackManager`

| Paso | Resultado esperado |
|-----|-----|
| Mantenga presionada una traza| Se muestra un menú|
|Presione `exportar a gpx`| 1. Se muestra un diálogo del proceso (podría no notarse por la rapidez del proceso) <br> 2. Se vuelve a `TrackManager` <br> 3. A la traza le aparece un círculo verde en el extremo derecho <br> 4. En `.../osmtracker/` se crea una nueva carpeta llamada `año-mes-dia_hh_mm_ss` y dentro, un archivo `aaaa-mm-dd_hh_mm_ss.gpx` (año mes dia hora segundo)|


#### 9) Subir una traza a OSM
- Prioridad: Menor
- Descripción: verifica que la app es capaz de subir una traza a OSM
- Precondiciones:
	- Cuenta válida en OSM
	- Almenos una traza grabada
	- Estar en `TrackManager`

| Paso | Resultado esperado |
|-----|-----|
|Mantener presionada una traza| Se muestra un menú de opciones, entre ellas `subir a OSM`|
|Presione `subir a OSM`| Se lanza otra actividad con: <br> 1. La hora y fecha de la traza <br> 2. Campo para descripción <br> 3. Campo para las etiquetas <br> 4. Dropdown para la visiblidad (privada, pública, trazable, identificable)|
|Presione `save & upload`|No se puede subir una traza con la descripción vacía|
|Llene la descripción y opcionalmente los tags|Lo escrito se muestra correctamente|
|Presione `save & upload`|1. Si no se ha loggeado con OSM se abre el navegador en el `login` de OSM y luego de ingresar las credenciales, vuelve a la actividad donde presionó `upload` <br> 2. Ingrese sus credenciales y otorge permisos a la app <br> 3. Se muestra un diálogo confirmando la subida exitosa <br> 4. Ahora la traza tiene un ícono con un flecha hacia arriba|

