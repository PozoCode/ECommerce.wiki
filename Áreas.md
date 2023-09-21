Cuando el proyecto recién es creado, sólo dispone de la área de Identity. Las áreas las ubicaremos en la carpeta Areas.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/ce05e14e-b3ce-4566-bd84-3e8cab7eef16)

## 1. Agregar y preparar área inventario
## 1.1. Agregar
Para agregar una nueva área, debemos pulsar clic derecho sobre la carpeta.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/33cfef7a-a32a-4d09-a8bc-dfbda98d78a9)

Luego debemos seguir los siguientes pasos.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/bc186ec0-8fa2-443e-bbe2-09280bf3526b)

En el siguiente cuadro debemos seleccionar "Área de MVC".
![image](https://github.com/PozoCode/ECommerce/assets/35204280/ddba362e-9fd1-49b0-9aa5-2534692d9fcc)

Finalmente indicamos el nombre.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/2d42607c-dc93-4938-95f5-3e109a942030)

Si todo ha marchado bien, notaremos que se crea el área Inventario.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/703899c5-3896-4269-b893-38725896aed1)

## 1.2. Preparar
Cómo ya configuramos el proyecto en capaz, los modelos y el acceso a datos se encuentran en proyectos separados, por lo tanto no es necesario tener la carpeta Models y Data en la área creada, por tanto, procederemos a eliminarlos.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/e7329825-c59d-473d-bb2c-7bae31825b34)

Ahora que creamos nuevas áreas, es necesario que configuremos el archivo "Program.cs" para que tome en cuenta las áreas.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/91f8a05a-2836-47bf-a051-cc7a79775710)

Finalmente debería quedar de la siguiente manera.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/f0049b80-abf8-49e3-a8f3-38f2204f5d3e)

## 1.3. Mover el Home y las vistas
Queremos que el Home se encuentre dentro del área de Inventarios, para eso moveremos el controlador.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/1ce4f990-e3fd-4b86-8cc5-dcbfef93cef8)

Tras mover el controlador, debemos tener en consideración que debemos agregar siempre el atributo "Area()", cada controlador debe tener la identificación al área al que pertenece.
Del mismo modo, debemos tomar en cuenta los NameSpace.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/c5e70a18-621c-4eba-b2c8-e8b89e44544e)

Cómo sabemos, cada controlador tiene una carpeta con el mismo nombre dentro de las "Views", cómo movimos el HomeController, es necesario mover la carpeta con sus vistas.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/9d34bbfe-441b-41b9-84d7-6fa990542ec4)

Tras movel las vistas, el proyecto debería quedar de la siguiente manera.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/72e71394-66c9-43aa-8342-74886c3561d8)

Si compilamos el proyecto ahora mismo, notaremos que no nos cargan las body y los header.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/6d27f087-f595-4f16-974c-00e6f3962c7b)

Esto sucede porque las vistas consumen archivos que tenemos en la carpeta Views del proyecto padre.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/429474c6-de07-4cd9-9208-5a9e4d25018f)

Para solucionar este error, tendremos que copiar ambos archivos en la carpeta Views de nuestra nueva área.
Tras copiar ambos archivos tendremos el proyecto de la siguiente manera.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/5f9be141-43cc-4e2c-813b-62c9d50ed700)

Ahora sólo queda agregar la referencia correcta del archivo "_Layout".
![image](https://github.com/PozoCode/ECommerce/assets/35204280/556021f6-c015-4539-a697-bc383a4221d9)

Si volvemos a cargar la aplicación, notaremos que se visualiza de forma correcta ahora.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/d6ddef5b-2312-4f33-8e8e-706edd1a5c6e)

## 2. Agregar y preparar área admin
## 1.1. Agregar
Para agregar una nueva área, debemos pulsar clic derecho sobre la carpeta.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/33cfef7a-a32a-4d09-a8bc-dfbda98d78a9)

Luego debemos seguir los siguientes pasos.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/bc186ec0-8fa2-443e-bbe2-09280bf3526b)

En el siguiente cuadro debemos seleccionar "Área de MVC".
![image](https://github.com/PozoCode/ECommerce/assets/35204280/ddba362e-9fd1-49b0-9aa5-2534692d9fcc)

Finalmente indicamos el nombre.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/8644aaa8-a5af-441e-ad17-46ae48526725)

Si todo ha marchado bien, notaremos que ya tenemos nuestra nueva área.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/bdac03cd-caaa-412c-a70b-c7f1360cc038)

## 2.2. Preparar
Cómo ya configuramos el proyecto en capaz, los modelos y el acceso a datos se encuentran en proyectos separados, por lo tanto no es necesario tener la carpeta Models y Data en la área creada, por tanto, procederemos a eliminarlos.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/9a2292e2-20f8-40ac-ac16-519b4935e444)

Ahora quedaría configurar las vistas, tal cómo lo hicimos con el área de Inventario, procederemos a llevarnos los archivos para contar con los header y footer.
El proyecto debería quedar con la siguiente estructura.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/d562b6e6-8e1f-451e-86d7-0fde6b55531a)


