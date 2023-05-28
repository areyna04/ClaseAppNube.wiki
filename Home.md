# Desarrollo de Software en la Nube.

| Proyecto    | Cloud Conversion Tool.  |
|---|---|
| **Team**       | 14 | 

| Integrantes |Nombre             |   Rol                       | Correo|
| :---: | :---: | :---: | :---: |
|     1        | Wilson aponte     | Scrum Master   | w.aponte@uniandes.edu.co     |
|     2        | Leonardo Wilches  | Product Owner  | l.wilchesm@uniandes.edu.co   |
|     3        | Arturo Reyna      | Desarrollador  | a.reyna@uniandes.edu.co      |
|     4        | Mario Gomez       | Desarrollador  | mr.gomezc1@uniandes.edu.co   |


## Contexto
Se requiere desarrollar aplicación Web que permita a un usuario registrarse, realizar login y posteriormente subir un archivo en cualquier formato multimedia, elegir entre 3 formatos de compresión: ZIP, TAR.GZ, TAR.BZ2 y la aplicación devuelve el archivo cargado en formato comprimido según la elección realizada de formato de compresión por el usuario.

## Requerimientos Funcionales:

| HU | Descripción |
|--|--|
|1| Desarrollar y exponer un servicio REST (POST) para crear una cuenta de usuario en la aplicación. Para crear una cuenta se deben especificar los campos: usuario, correo electrónico y contraseña. El correo electrónico debe ser único en la plataforma dado que este se usa para la autenticación de los usuarios en la aplicación.|
|2| Desarrollar y exponer un servicio REST (POST) para iniciar sesión en la aplicación web, el usuario provee el correo electrónico/usuario y la contraseña con la que creó la cuenta de usuario en la aplicación.|
|3| Desarrollar y exponer un servicio REST (GET) para listar todas las tareas de conversión de un usuario.|
|4| Desarrollar y exponer un servicio REST (POST) para subir y cambiar el formato de un archivo. El usuario debe proveer el archivo que desea convertir, el formato al cual desea cambiarlo |
|5| Desarrollar y exponer un servicio REST (GET) para obtener la información de una tarea de conversión específica.|
|6| Desarrollar y exponer un servicio REST (GET) que permite recuperar/descargar el archivo que original o el archivo procesado de un usuario.|
|7| Desarrollar y exponer un servicio REST (DELETE) para borrar el archivo original y el archivo convertido de un usuario, si y sólo si el estado del proceso de conversión es Disponible.|

## Entrega 5: Sistema de Conversión Cloud - Despliegue en PaaS

### Arquitectura:

[Arquitectura, conclusiones y consideraciones](https://uniandes-my.sharepoint.com/:b:/g/personal/a_reyna_uniandes_edu_co/EZ4PmkfpO-ROhgtKxN9K6y0BdXM8nP6AkE7ErWeHk2fxeQ?e=EY1dAh)

### Video Evidencia:

[Video Entrega 5](https://uniandes-my.sharepoint.com/:v:/g/personal/mr_gomezc1_uniandes_edu_co/Eb1y193_D0dFuQ1Bnw9v1aYBK0GZwE-VU5JmvpBWoY22Ww?e=V8hTK6)

### Pruebas

[Escenario y pruebas de Estres API Rest y Batch](https://uniandes-my.sharepoint.com/:b:/g/personal/a_reyna_uniandes_edu_co/Ea-19OLAxJNJrQXCh1PRxp8BhZGwabJrDCtv0d1AivEaTA?e=lFmZq2)

## Entrega 4: Sistema de Conversión Cloud - Escalabilidad en el Backend

### Arquitectura:

[Arquitectura, conclusiones y consideraciones](https://uniandes-my.sharepoint.com/:b:/g/personal/a_reyna_uniandes_edu_co/ERysBFKGFRBMiOS6QlXgymEBF1aTG83gE0DNcQniLen99Q?e=5ETeR1)

### Video

[Video Entrega 4](https://uniandes-my.sharepoint.com/:v:/g/personal/mr_gomezc1_uniandes_edu_co/EcjGxVFw5QpAuZ-izZl7mL0BD5iteEBrW2HI1EKCAIlNOw?e=EyzJb5)

### Pruebas

[Escenario y Pruebas de Estres](https://uniandes-my.sharepoint.com/:b:/g/personal/a_reyna_uniandes_edu_co/EVqxrCNPQmlHoCWRw6x5mbUBtFIHtlFaObAm3yv2t-hH_g?e=mBeD5t)

## Entrega 3 : Sistema de Conversión Cloud - Escalabilidad en la Capa Web

### Arquitectura

[Arquitectura, conclusiones y consideraciones](https://uniandes-my.sharepoint.com/:b:/g/personal/a_reyna_uniandes_edu_co/EcRAxzq1HUVPoldOh3DuWrMBPnHsMAhfnAZZ2HX04mDZ5g?e=7QqnWd)

### Video

[Video Entrega 3](https://uniandes-my.sharepoint.com/:v:/g/personal/mr_gomezc1_uniandes_edu_co/ETTWuoXfuwpCj1dUEsU_GGQBEbVKD9OKKF4sPSrLCxxTwA?e=M5lGmd)

### Ambiente GCP:

### Pruebas

[Escenario y Pruebas de Estres]()

## Entrega 1 : Entorno Tradicional 

### Arquitectura:

![Arquitectura_App_convertidor_v2](https://user-images.githubusercontent.com/111325464/232382610-d2d3f9f3-f4d9-447e-8f71-b5cc320f74d0.JPG)

### Video 

[Video Entrega 1](https://uniandes-my.sharepoint.com/:v:/g/personal/a_reyna_uniandes_edu_co/ETkwxJhlV2lJuEImK4xY3jQBQeSPELIcQMqw7fUfwruvbw?e=l9Ggi0)

### Pruebas

[Pruebas](https://uniandes-my.sharepoint.com/:w:/g/personal/a_reyna_uniandes_edu_co/ESJ2THy8oopBhkjCAPpFocoB8nGrdZhPM99veiRjy2MW-A?e=YFsGJA)

## Entrega 2 : Despliegue Sencillo en la Nube

### Arquitectura

[Arquitectura, conclusiones y consideraciones](https://uniandes-my.sharepoint.com/:b:/g/personal/a_reyna_uniandes_edu_co/EUUfkg9kq-1PjVZ0g-TpmRgB4HPtE8sdqWMMnwEa_9Eodw?e=jt9OB4)

### Video

[Video Evidencia Entrega 2](https://uniandes-my.sharepoint.com/:v:/g/personal/mr_gomezc1_uniandes_edu_co/ERA-BG4sZdlEsWWJvjICBPoB9b4sgg0TgJc5ss0SD2jWGw?e=ZegdKI)

## Ambiente GCP:

Fileserver, Web-API, Worker-Celary-redis(instance-1)

![image](https://user-images.githubusercontent.com/111325464/233878797-7b91af87-68e6-4477-b07f-126bd80209c1.png)

Cloud-SQL

![image](https://user-images.githubusercontent.com/111325464/233878979-e5de9aa0-53e1-4b87-b822-6f59f7edfacb.png)

### Pruebas

[Escenario y Pruebas de Estrés API REST y Batch](https://uniandes-my.sharepoint.com/:b:/g/personal/a_reyna_uniandes_edu_co/ERfBhPiM8z5MvnDuF91pIp0Bo7joh3g1kZ58UVQeujYHjg?e=fVWwLG)

## Requerimientos No Funcionales:

Tecnología: 
   Backend: Python + FLASK + celery + redis + Gunicorn + nginx
   FrontEnd: Postman
   Gestión Proyecto: GitHub

Tiempo: Se debe culminar en 2 Sprint.

## Teamwork Postman and Collection request
[Invitación para colaborar](https://app.getpostman.com/join-team?invite_code=6b67743e903ad9a7e24953ea16bc394a)


[Collection](https://miso202302-g14.postman.co/workspace/Team-Workspace~bee83e6a-727a-4647-89b8-cfbace73d365/request/26935270-cd802589-74aa-48cc-a555-3344f0023ee7)


## Control de Cambios


| ID        |     c1                                               |
| :---: | --- |
| Tipo      |     Tipo cambio, Tecnología, componente,etc          |
| Cambio    |     Descripción de cambio.                           |
| Impacto   |     Impacto generado.                                |
| Desición  |     descripción La decisión realizada justificación. |


