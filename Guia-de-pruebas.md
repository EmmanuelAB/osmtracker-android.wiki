## Estructura para definir pruebas (según charla de QA)

#### Nombre de Caso de Prueba
- Prioridad = { Menor , Mayor , Critica , Bloqueo }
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

#### Requisitos previos: 
* Tener la app instalada
* Una cuenta en OSM


#### 1) Descarga de layouts
Precondiciones: estar en actividad `Available Layouts`
- Moverse a  y verificar que el servidor es válido
- Descargar algún layout
- Volver a `Buttons Presets` y verificar que se lista el recién descargado
- Seleccionarlo y grabar una traza
- Presionar `update & install` desde `Buttons Presets`  para el layout descargado y verificar que la actualización es exitosa
por defecto 

#### 2) Funcionalidad del diálogo `Github Repository Settings`
- Al presionar `default` deben inhabilitarse el checkbox presionado y los tres campos de texto que además quedan con los datos por defecto
- Al presionar `custom` deben habilitarse los tres campos de texto y desahibilitarse el checkbox presionado

#### 3) Verificar correctitud de los `Github Repository Settings` por defecto
- Abrir el diálogo
- Marcar el checkbox `default`
- Verificar que los tres campos de texto se inhabilitan para su edición y no quedan vacíos
- Presionar `save`
- Esperar el mensaje que verifica la validez de los datos (los datos por default deben ser válidos)

#### 4) Borrado de layouts
- Bajar algún layout
- Presionar su opción de `delete` (tras mantenerlo presionado) desde `Buttons Presets` y confirmar la acción (`yes`)
- Esperar dos mensajes de borrado exitoso: el del layout (xml) y opcionalmente el del directorio de íconos 

#### 5) Consulta de los layouts disponibles en el servidor configurado
- Colocarse en `Available Layouts` y cambiar el servidor a otro válido
- Esperar la confirmación de que el servidor es válido
- Verificar que se han listado los layouts correspondientes a los que realmente se encuentran en la ubicación configurada.

#### 6) Cambio entre layouts
- Para cada layout mostrado en `Buttons Presets` seleccionarlo y verificar que se muestran los botones correspondientes al grabar una traza.

## Casos de Prueba para Funcionalidad Anterior

#### 7) Grabar una traza
- Activar GPS
- Posicionarse en la pantalla inicial
- Presionar `(+)`
- Esperar hasta que se habiliten los botones, esto sucede cuando ya se ha establecido conexión GPS estable y se está listo para empezar la traza
- Registrar varios puntos en la traza
- Guardar la traza con el botón de diskette

#### 8) Exportar una traza a gpx
- Mantenga presionada la traza
- Presione `exportar a gpx`
- Aparecerá un punto verde en la traza
- Repetir el proceso cambiando la ruta donde se exportarán las trazas y verificar que se crea el nuevo directorio

#### 9) Subir una traza a OSM
- Mantenga presionada la traza
- Presione `subir a OSM`
- Agrege una descripción y  pulse `save & upload`
- Si no ha iniciado sesión en OSM se le abrirá el navegador para que coloque sus credenciales y autorice la app para subir trazas
- Espere mientras se suben los datos
- Finalmente aparecerá un diálogo informándole del éxito del proceso 