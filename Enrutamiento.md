## 1. Enrutamiento Simple
Dentro de cada Controllador encontraremos múltiples métodos que hacen el llamado a Vistas.
Por ejemplo, el HomeController al crear el proyecto tiene dos métodos que nos redirigen a dos rutas.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/2034674b-f96d-47e4-825b-cd07f7e62847)

Si ejecutamos la aplicación, veremos que existe un formato que nombra las url.

**NomControlador/NomMétodo**
![image](https://github.com/PozoCode/ECommerce/assets/35204280/8178cad9-b324-491a-a2d9-fe2001e04bf3)

Este enrutamiento corresponde al siguiente código.

```csharp
// asp-controller => Nombre del controlador
// asp-action => Nombre del método ubicado dentro del controlador nombrado en el asp-controller
<a class="nav-link text-dark" asp-area="" asp-controller="Home" asp-action="Index">Home</a>
```

El código anterior corresponde al html que pinta los menú que tiene el aplicativo.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/bb05525a-b6d2-4ae9-a7a8-ba9bf4fe5beb)

## 2. Enrutamiento con Áreas
Cuando nuestro proyecto es grande, es común ver múltiples áreas, a continuación una imagen descriptiva.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/5f58fdda-e714-46fd-aaa9-ee8df15fc851)

Identity => Seguridad, login, permisos, roles.

Inventario => Funcionalidad de inventarios del ECommerce.

Admin => Administrador

![image](https://github.com/PozoCode/ECommerce/assets/35204280/c02d6441-0b2a-4ece-abf8-a6ff54007444)
