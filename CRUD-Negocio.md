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

```csharp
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


