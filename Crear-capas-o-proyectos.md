La creación e múltiples proyectos se realiza para separar el proyecto en capas.

## 1. Agregar Proyectos a la solución
Debemos hacer clic derecho sobre la solución, luego "Agregar" y finalmente "Nuevo Proyecto".
![image](https://github.com/PozoCode/ECommerce/assets/35204280/bd374458-35cb-48b3-9454-bc3e329e0f0e)

Seleccionamos la opción de "Biblioteca de clases" y pulsamos en "Siguiente".
![image](https://github.com/PozoCode/ECommerce/assets/35204280/a600e630-163b-4be3-a7f1-d00053b18c8e)

En la siguiente pantalla debemos ingresar un nombre, este nombre debe tener la premisa del proyecto principal, en este caso es "Ecommerce.NombreProyecto".
![image](https://github.com/PozoCode/ECommerce/assets/35204280/70c2ebec-cf02-4de4-981c-06198ca7b391)

Ahora debemos seleccionar la versión de .NET. Es importante que sea la misma con la que creamos la solución o el proyecto.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/fd028b57-c8f5-48f6-8b39-3a62654bb626)

Notaremos que se crea el nuevo proyecto dentro de la solución.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/460c4f71-3258-4b0c-8d7d-37961edc601f)

_**Este proyecto tendrá la siguiente estructura, esto se puede lograr repitiendo el paso 1 hasta lograr tenerlo de la siguiente manera.**_
![image](https://github.com/PozoCode/ECommerce/assets/35204280/0efe1257-8d4a-4223-86cf-9605e98cec5b)

## 2. Preparar proyecto AccesoDatos
Debemos mover la carpeta "Data" del proyecto de Inicio al proyecto "AccesoDatos".
![image](https://github.com/PozoCode/ECommerce/assets/35204280/3f593f51-a0b8-4e8e-bc2f-c09e3529544f)

Tras mover la carpeta, notaremos que el proyecto tendrá múltiples errores, esto se debe a los paquetes Nuget, ya que el proyecto "AccesoDatos" no tiene instalado los Nugets necesarios.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/26416fc0-1546-42c9-8fe6-29e6e94e9964)

Para instalar los paquetes Nuget necesarios podemos ubicar nuestro cursos en cada error resaltado y hacer la siguiente acción.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/37f69ce8-5ce7-4415-8738-7c1589566066)

Se iniciará el administrador de Nuget y debemos buscar siempre los que son CORE.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/076d6d7b-abab-4bcd-8356-13f82773b681)

Debemos realizar el proceso anterior hasta desaparecer todos los errores de los siguientes tres archivos.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/28128f64-7002-48ba-8a15-afffba9729b0)

Debemos abrir el "ApplicationDbContext" y realizar la modificación del NameSpace.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/e7e00f62-95e8-4204-a253-a22d8e181a8e)

Finalmente podemos eliminar las migraciones y nuestro proyecto "AccesoDatos" quedaría de la siguiente manera.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/222509e6-6a8b-48ca-8798-ff71163acb76)

## 3. Preparar Proyecto Modelos
Debemos agregar la carpeta "ViewModels" dentro del proyecto "Modelos".
![image](https://github.com/PozoCode/ECommerce/assets/35204280/ea8e72fe-ffd3-483a-b74a-d9ed401db6d0)

Debemos mover el archivo "ErrorViewModel" ubicado en la carpeta Models del proyecto principal a la carpeta "ErrorViewModel" y quedará de la siguiente manera.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/ad5e0a04-e254-4eaf-96b5-72700e5344d6)

Finalmente, no debemos olvidar que debemos cambiar el "NameSpace" del archivo "ErrorViewModel".
![image](https://github.com/PozoCode/ECommerce/assets/35204280/ad325503-7fa7-440a-9a14-00a48f64a05f)

## 4. Preparar Proyecto Utilidades
Debemos agregar una clase publica estática donde estarán las denominaciones estáticas.
Para agregar la clase "DS", debemos pulsar clic derecho sobre el proyecto Utilidades y seguir los siguientes pasos.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/cf1ee7ff-d657-4769-b5de-6106e2eb0151)

En la pantalla que aparece, debemos nombrar la clase cómo "DS" y pulsamos en "Agregar".
![image](https://github.com/PozoCode/ECommerce/assets/35204280/42fe97a2-b038-42e1-b16f-b0bc05621823)

Realizamos la modificación del DS para que sea pública y estática.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/b2cfcf2c-0a17-4825-916b-1ba251a46af8)



