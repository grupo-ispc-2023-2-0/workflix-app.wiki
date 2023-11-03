### Notas aclaratorias

**Apk-Debug** 
Aplicación instalable en Telefonos Android
[Descarga Apk Workflix](https://github.com/grupo-ispc-2023-2-0/workflix-app/blob/main/app-debug.apk)
<br></br>
<br></br>
### El repositorio consta de tres carpetas: documentos, workflix y backend.

**Carpeta documentos:**

Dentro de esta carpeta se encuentra el Documento IEEE830, los diagramas, una carpeta Testing (con lo solicitado para el sprint 2), una carpeta de imágenes.

**Carpeta workflix:**

Dentro de esta carpeta se encuentra la aplicación realizada en Android Studio. Para hacer la conexión a base de datos se deben cambiar las urls de los archivos Apis, Login y Registrer, por la url correspondiente en cada máquina. Siempre conservar la ruta a la cual se debe acceder(ej: /servicios - /usuarios)


_Ruta Apis.java: workflix/app/src/main/java/tec/ispc/workflix/utils/Apis.java_

![image](https://github.com/grupo-ispc-2023-2-0/workflix-app/assets/106571110/4e22cd43-2c8e-4d57-a540-f4c65b80155b)

_Ruta Login.java: workflix/app/src/main/java/tec/ispc/workflix/views/ui/login/LoginActivity.java_

![image](https://github.com/grupo-ispc-2023-2-0/workflix-app/assets/106571110/83cf4535-a3ff-4d5b-9264-176b348f3b89)

_Ruta Register.java: workflix/app/src/main/java/tec/ispc/workflix/views/ui/register_

![image](https://github.com/grupo-ispc-2023-2-0/workflix-app/assets/106571110/d817a74f-c63f-4d83-b43e-9e8de516f0db)


**Carpeta backend:**

En esta carpeta se encuentra todo el código de backend realizado con Springboot.<br></br>
<br></br>
Para hacer correr la base de datos:
<br></br>
1.- En el archivo application.properties con la ruta ..\workflix-app\backend\workflix\src\main\resources\application.properties
en lugar de "acavatupass", se debe cambiar por la contraseña correspondiente a la base de datos propia.

![image](https://github.com/grupo-ispc-2023-2-0/workflix-app/assets/106571110/6a914698-a2c9-41ce-882b-28aa06c5342d)

2. En el archivo WorkflixApplication.java con la ruta: ..\workflix-app\backend\workflix\src\main\java\com\tec\workflix\WorkflixApplication.java
<br></br>
se deba presionar el icono de run que debe aparecer en verde en la parte superior del IDE, como se ve en la siguiente imagen.

![image](https://github.com/grupo-ispc-2023-2-0/workflix-app/assets/106571110/2389fa11-6ae7-4c98-882d-6f508d5fa176)

Una vez realizados estos pasos se crea la base de datos con sus respectivas tablas a travez de un ORM, si no existe, o se actualiza si existe. 
<br></br>
<br></br>

Luego de que se corre la aplicación (previa modificación de urls) el usuario se puede dar de alta y los datos se guardarán en la base de datos. Una vez registrado, se puede loguear, editar perfil, cambiar foto, descripción y servicio que presta.
Para crear un usuario administrador, se deber registrar el usuario mediante la app y luego desde worckbench (o similar) cambiar el valor is_admin cargado por default a 1 (valor 1 = is_admin) para poder visualizar el dashboard de admistrador y desde allí realizar el CRUD tanto de usuarios profesionales como de servicios.

![image](https://github.com/grupo-ispc-2023-2-0/workflix-app/assets/106571110/27695b74-083f-4de6-bd4e-af3a9a39497e)


# Video explicativo de todo el proceso para correr la base de datos y la aplicación

## https://youtu.be/QlHIeOVMwUU


