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

## 5. Agregar referencias
### 5.1. Referencias del proyecto ECommerce
Debemos pulsar clic derecho sobre el proyecto Ecommerce.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/9662cfb5-b957-4d04-9dae-5483e1470a39)

Ahora debemos realizar los siguientes pasos.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/5fe87d38-02da-492f-b832-8f90e8f32bbb)

En la pantalla agregaremos las 3 referencias.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/be6eb0a5-816f-4667-98e7-29c502980c4a)

### 5.2. Referencias del proyecto AccesoDatos
Debemos pulsar clic derecho sobre el proyecto AccesoDatos.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/eb26649a-446d-48a0-aca5-8cf49fc870db)

Ahora debemos realizar los siguientes pasos.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/447a1131-92de-4c4c-a20e-0b6a2146e158)

En la pantalla agregaremos las 2 referencias.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/56b14830-115b-4194-9197-0a2edb313f4e)

### 5.3. Referencias del proyecto Modelos
Debemos pulsar clic derecho sobre el proyecto Modelos.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/9c6073b6-ebd2-4766-b89b-2cb0e5882b5e)

Ahora debemos realizar los siguientes pasos.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/e356bdf1-7e69-4778-ba71-f86dfd825050)

En la pantalla agregaremos la referencia.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/50b8138f-ea17-4dd7-b6d5-0ee2d08699d3)

***
Lo que hicimos en el paso 5 es agregar referencias e indicar las dependencias, es así que.
ECommerce depende de los proyectos AccesoDatos, Modelos y Utilidades.
AccesoDatos depende de los proyectos Modelos y Utilidades.
Modelos depende sólo de Utilidades.
Utilidades no depende de nadie.
***

## 6. Solucionar los errores que tenemos tras la preparación del proyecto
Debemos hacer doble clic sobre cada error que tenemos, de esta forma Visual Studio nos llevará hasta el punto del error.
Por ejemplo, podemos ver que el error se da porque hace referencia al directorio o proyecto en la estructura antigua.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/44c3b5d5-1dfb-45b6-b1fa-1caee09f8c04)

Si actualizamos tal cómo se muestra en la imagen anterior, veremos que los errores relacionados a ese tema desapareceran.

Notaremos que a medida que tratamos los errores, Visual Studio nos dará recomendaciones.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/0e4c898c-272d-4b0f-b95d-2456b916e96e)

Debemos hacer estos mismos pasos hasta quitar todos los errores.

Cuando quitemos todos los errores, debemos ubicarnos en la solución y pulsar clic derecho.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/5325ada6-bf6c-406f-a987-c16bd14bf8d9)

Debemos pulsar en la opción "Recompilar Solución", esto hará que todos los errores que aún no corregimos se muestren.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/aa0ce3ac-d8bc-4afa-a0af-00b03fd869de)

Uno de los errores se dará en los "_ViewImports" y debemos actualizar los namespaces.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/e83be27b-8132-4ac1-b3af-93b156eddca0)

Debemos recompilar la solución e ir subsanando los errores encontrados.


***
Si al pulsar doble clic en el error no nos dirige a la página del error, podemos ver la ruta e identificarla.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/79ab5abc-c889-49cf-a2c0-bccf46794940)

Algunos errores podrían ser poco descriptivos y podrían tratarse de agregar using
![image](https://github.com/PozoCode/ECommerce/assets/35204280/506652fa-2568-4ea7-bd3f-98889ae5cedc)
