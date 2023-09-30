## 1. Crear Controlador Negocio
Agregaremos el NegocioController para realizar la administración de los datos de negocio.
Este controlador pertenecerá al área "Admin", entonces nos ubicamos en el directorio "Areas" y pulsamo clic derecho sobre "Controllers" dentro de "Admin".
![image](https://github.com/PozoCode/ECommerce/assets/35204280/4f726d07-5716-43ef-b116-4a46e1b2773b)

Posteriormente seleccionamos agregar "Controlador".
![image](https://github.com/PozoCode/ECommerce/assets/35204280/ea2bc954-a443-47a1-b6c5-dcd655f90845)

Seleccionamos "Controladoe de MVC: en blanco".
![image](https://github.com/PozoCode/ECommerce/assets/35204280/61666cf7-c460-45bb-b59f-ac8e0912e049)

Ahora indicamos el nombre "NegocioController" y procedemos a crearlo.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/28cdedb9-25a7-4bbf-99fc-66406aa9fad0)

## 2. Configurar Controlador Negocio
El controlador debe contener siempre el área en el que estamos.
También llamaremos a las configuraciones que realizamos de la unidad de trabajo.

```csharp start_from=1
[Area("Admin")]
public class NegocioController : Controller
{
	private readonly IUnidadTrabajo _unidadTrabajo;

	public NegocioController(IUnidadTrabajo unidadTrabajo)
	{
		_unidadTrabajo = unidadTrabajo;
	}

	#region ObtenerTodos
	[HttpGet]
	public async Task<IActionResult> Index()
	{
		var negocios = await _unidadTrabajo.Negocio.GetAll();

		return View(negocios);
	}
	#endregion
}
```
![image](https://github.com/PozoCode/ECommerce/assets/35204280/988df747-f579-4442-b2ea-bca37c1c1cd6)


## 3. Agregar vista
Nos ubicaremos en el nombre del método y pulsaremos clic derecho y seleccionaremos "Agregar vista".
![image](https://github.com/PozoCode/ECommerce/assets/35204280/f0b6d7d6-a252-49fb-ad82-481cbf8d6105)

Seleccionamos vista de razor y pulsamos en agregar.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/3f411137-848a-404b-a4db-0bd2cd9f5da3)

Dejamos las primeras opciones por defecto y seleccionamos el Layout que tomará nuestra vista.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/9fb55e88-8720-458e-9f8d-540b69aefa0e)

![image](https://github.com/PozoCode/ECommerce/assets/35204280/40e8d5a7-fbfb-4676-8940-11ccf2a80985)

Finalmente pulsamos agregar y notaremos que nuestra vista fue creada.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/0d7b6bc8-dc3b-4f4b-b023-56ad0687418c)

Dejamos un código de ejemplo para pintar los datos de la tabla Negocio.
```cshtml
@model IEnumerable<NegocioModel>
@{
    ViewData["Title"] = "Index";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

<div class="row">
    <div class="col-12">
        <div class="card border mt-2">
            <div class="card-header">
                <h3><strong>Lista de negocios</strong></h3>
            </div>
        </div>
        <div class="card-body">
            <div class="table-responsive">
                @if (Model.Count() > 0)
                {
                    <table class="table table-striped" id="tablaUsuarios" width="100%" cellspacing="0">
                        <thead class="bg-dark text-white">
                            <tr>
                                <th>Código</th>
                                <th>Nombre</th>
                                <th>Descripción</th>
                                <th>Estado</th>
                                <th>Acciones</th>
                            </tr>
                        </thead>
                        <tbody>
                            @foreach (var negocio in Model)
                            {
                                <tr>
                                    <td>@Html.DisplayFor(m => negocio.NegocioId)</td>
                                    <td>@Html.DisplayFor(m => negocio.Nombre)</td>
                                    <td>@Html.DisplayFor(m => negocio.Descripcion)</td>
                                    <td>@Html.DisplayFor(m => negocio.Estado)</td>
                                    <td>
                                        <a class="btn btn-warning" title="Editar" asp-action="Edit" asp-route-id="@negocio.NegocioId"><i class="fa-solid fa-user-pen"></i></a>
                                        <a class="btn btn-info" title="Ver detalle" asp-action="Detail" asp-route-id="@negocio.NegocioId"><i class="fas fa-eye"></i></a>
                                        <a class="btn btn-danger" title="Eliminar" asp-action="Delete" asp-route-id="@negocio.NegocioId"><i class="far fa-trash-alt"></i></a>
                                    </td>
                                </tr>
                            }
                        </tbody>
                    </table>
                }
                else
                {
                    <p>No hay registros</p>
                }
            </div>
        </div>
    </div>
</div>
```
Si ejecutamos el proyecto y nos dirigimos hasta la pantalla de Negocio, veremos que ya contamos con los datos de la tabla Negocios en pantalla.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/04c40c81-75e1-4ac9-99a9-61691e8149ae)

## 4. Agregar librerías de terceros
## 4.1. Datatables
Esta librería nos permitirá trabajar con nuestras tablas y las visualizaciones.
[DataTables](https://datatables.net/)

Para agregar la librería al proyecto debemos ingresar a la siguiente url [Manual](https://datatables.net/manual/installation)
Dentro del enlace encontraremos dos url.

![image](https://github.com/PozoCode/ECommerce/assets/35204280/4f5dec40-37d8-4d08-8271-25872394091f)

Ambas debemos copiarlas en el archivo Layout.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/7a4c2756-c9fc-40ec-a75f-55bdb6eadbb0)

## 4.2. Sweetalert
Nos permitirá trabajar con alertas o notificaciones en la pantalla.
[Sweetalert](https://sweetalert.js.org/)

Para su implementación debemos acceder a la siguiente URL [Manual](https://sweetalert.js.org/guides/).

![image](https://github.com/PozoCode/ECommerce/assets/35204280/f4ab461b-3f40-4096-900d-e3ddf6055849)

## 4.3. Toastr
Es otra librería que nos permitirá mostrar mensajes de notificaciones para confirmar operaciones, etc.
[Toastr](https://cdnjs.com/libraries/toastr.js)

Para su implementación debemos ingresar a la siguiente URL: [Toast](https://cdnjs.com/libraries/toastr.js/latest)
![image](https://github.com/PozoCode/ECommerce/assets/35204280/e3bfd2fe-84db-44f8-a969-5bb1e9c3eeed)

## 4.4. Bootrstrao Icons
Nos permite utilizar una cantidad enorme de iconos que harán de nuestra interfaz más amigable.
Debemos ingresar a la URL [Icons](https://icons.getbootstrap.com/#install)

## 5. Implementar datatable a Lista de negocios
Debemos abrir el archivo que contiene los javascript.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/f5ec85d0-cf14-4bf9-9b6d-f45253a9a8c2)

Agregaremos un método que nos permitirá filtrar nuestras tablas
```javascript
function FilterTable(tabla) {
    $(document).ready(function () {
        //Llamar a datatable
        $(tabla).DataTable({
            language: {
                "decimal": "",
                "emptyTable": "No hay información",
                "info": "Mostrando _START_ a _END_ de _TOTAL_ Entradas",
                "infoEmpty": "Mostrando 0 to 0 of 0 Entradas",
                "infoFiltered": "(Filtrado de _MAX_ total entradas)",
                "infoPostFix": "",
                "thousands": ",",
                "lengthMenu": "Mostrar _MENU_ Entradas",
                "loadingRecords": "Cargando...",
                "processing": "Procesando...",
                "search": "Buscar:",
                "zeroRecords": "Sin resultados encontrados",
                "paginate": {
                    "first": "Primero",
                    "last": "Ultimo",
                    "next": "Siguiente",
                    "previous": "Anterior"
                }
            },
        });
    });
};
```

Esta función llama a la librería datable que agregamos en el paso previo y recibe cómo parametro un identificador de tabla.

## 5.1. Llamar al js para tener los filtros en nuestra tabla de lista de negocios.
Modificamos el html que tenemos para mostrar nuestro listado de negocios.

```csharp
@model IEnumerable<NegocioModel>
@{
    ViewData["Title"] = "Index";
    Layout = "~/Views/Shared/_Layout.cshtml";
}


<div class="row">
    <div class="col-12">
        <div class="card border mt-2">
            <div class="card-header">
                <h3><strong>Lista de negocios</strong></h3>
            </div>
        </div>
        <div class="container-fluid mt-2">
            <div class="row justify-content-end">
                <div class="col-auto">
                    <a asp-action="Upsert" class="btn btn-primary"><i class="bi bi-bag-plus-fill"></i> Agregar Negocio</a>
                </div>
                <div class="col-auto">
                    <button type="button" class="btn btn-success" title="Exportar a Excel" id="btnExport" data-kt-menu-trigger="click" data-kt-menu-placement="bottom-end">
                        <i class="bi bi-filetype-csv"></i>
                    </button>
                </div>
                <div class="col-auto">
                    <button type="button" class="btn btn-danger" title="Exportar a PDF" id="btnExportPDF" data-kt-menu-trigger="click" data-kt-menu-placement="bottom-end">
                        <i class="bi bi-file-earmark-pdf"></i>
                    </button>
                </div>
            </div>
        </div>
        <div class="card-body">
            <div class="table-responsive">
                @if (Model.Count() > 0)
                {
                    <table class="table table-striped" id="NegociosTable" width="100%" cellspacing="0">
                        <thead class="bg-dark text-white">
                            <tr>
                                <th>Código</th>
                                <th>Nombre</th>
                                <th>Descripción</th>
                                <th>Estado</th>
                                <th>Acciones</th>
                            </tr>
                        </thead>
                        <tbody>
                            @foreach (var negocio in Model)
                            {
                                <tr>
                                    <td>@Html.DisplayFor(m => negocio.NegocioId)</td>
                                    <td>@Html.DisplayFor(m => negocio.Nombre)</td>
                                    <td>@Html.DisplayFor(m => negocio.Descripcion)</td>
                                    <td>@Html.DisplayFor(m => negocio.Estado)</td>
                                    <td>
                                        <a class="btn btn-warning" title="Editar" asp-action="Upsert" asp-route-id="@negocio.NegocioId"><i class="bi bi-pencil-square"></i></a>
                                        <a class="btn btn-success" title="Ver detalle" asp-action="Detail" asp-route-id="@negocio.NegocioId"><i class="bi bi-eye"></i></a>
                                        <a class="btn btn-danger" title="Eliminar" asp-action="Delete" asp-route-id="@negocio.NegocioId"><i class="bi bi-trash"></i></a>
                                    </td>
                                </tr>
                            }
                        </tbody>
                    </table>
                }
                else
                {
                    <p>No hay registros</p>
                }
            </div>
        </div>
    </div>
</div>

@section Scripts
{
    <script>
        new FilterTable('#NegociosTable');
    </script>
}
```
Vemos que al final, tenemos una seccion llamada "scripts", en este apartado haremos una invocación al js agregado para los datatable y enviaremos el parametro del la tabla de negocios.

Ahora nuestra pantalla de lista ne negocio tendrá un conjunto de botones que nos permitirán filtrar, paginar y ordenar nuestros datos.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/5c81e632-11e4-4e43-bc95-1df274cf544c)

***

## 6. Método Upsert
Para poder añadir y actualizar registros haremos uso de un sólo método y pantalla, este será el upsert.

> ACTUALIZA(Update): Si aún no contamos con un registro con el id enviado al método.

> CREA(Insert): Si no envuamos un id al método.

![image](https://github.com/PozoCode/ECommerce/assets/35204280/7ac7fe22-6dcd-4035-aa64-3399822182fa)

## 6.1. Añadir método Upsert
Dentro de nuestro controlador Negocio, agregaremos el método Upsert, esté método tendrá cómo parámetro opcional el id. Este id nos servirá para identificar si realizaremos una creación o una actualización.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/ee4a2b55-fe3d-4344-b848-7ac355772751)

```csharp
public async Task<IActionResult> Upsert(int? id)
{
	NegocioModel negocio = new NegocioModel();

	if(id == null)
	{
		// Creamos negocio
		negocio.Estado = true;
		return View(negocio);
	}

	// Actualizamos negocio
	negocio = await _unidadTrabajo.Negocio.Get(id.GetValueOrDefault());

	if(negocio == null)
	{
		return NotFound();
	}
	return View(negocio);
}
```
Finalmente, será necesario agregar la vista Upsert.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/4fab6142-d258-4e3e-8e37-51c70271b098)

Si compilamos el aplicativo, notaremos que tanto cómo la opción "Crear nuevo negocio" y los botones de "Editar" llaman al método Upsert.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/f99c9d71-f30e-4199-8dd3-f4177bbd6718)



