## 1. configurara la cadena de conexion
En el archivo appsettings encontraremos la cadena de conexión, debemos modificar la cadena que tenemos por defecto.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/ccb4fd48-4a7e-466e-83a4-8ef4fb7faa25)

En mi caso y podría funcionar a todos, tendré la siguiente cadena.

`"DefaultConnection": "Server=(LocalDb)\\MSSQLLocalDB;Database=ECommerceBD;Trusted_Connection=True;MultipleActiveResultSets=true"`

**Server =>** Indica el servidor de base de datos.

![image](https://github.com/PozoCode/ECommerce/assets/35204280/7053e2d1-5444-4228-8d77-2651277afc5b)

**Database =>** Indica el nombre de nuestra base de datos que generaremos tras nuestra primera migración.

## 2. Primera migración identity
Cuando creamos el proyecto, seleccionamos que tenga autenticación individual, esto genera las tablas que usaremos para la gestión de usuarios y roles.
Para la primera migración, debemos realizar el siguiente código.

`add-migration "Mensaje de la migración"`

debemos asegurarnos que este comando lo realizamos en el proyecto AccesoDatos, de lo contrario dará error.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/ff2e8df0-b5f5-472c-a15e-b7f2ee3376c7)

Si el comando se ejecutó de forma correcta debemos realizar el paso final, el cual es ejecutar el siguiente comando en la terminal.
`update-database`

Este comando debe actualizar la base de datos y notaremos que ya contamos con la base de datos y las tablas entity creadas.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/b1a6aa2a-4b08-49c7-94c4-50c61858157f)

## 3. Configurar el Fluent API
Fluent API es una forma avanzada de especificar la configuración del modelo que cubre todo lo que las anotaciones de datos pueden hacer, además de algunas configuraciones más avanzadas que no son posibles con las anotaciones de datos (Data anotations). Las anotaciones de datos y la API fluida se pueden usar juntas, pero Code First da prioridad a la API Fluent > las anotaciones de datos > las convenciones predeterminadas.

Para configurar el Fluent API, primero debemos agregar el siguiente método de reescritura en al ApplicationDbContext.

```csharp
protected override void OnModelCreating(ModelBuilder builder)
{
	base.OnModelCreating(builder);
	builder.ApplyConfigurationsFromAssembly(Assembly.GetExecutingAssembly());
}
```

![image](https://github.com/PozoCode/ECommerce/assets/35204280/31113310-a1b8-42de-988e-11cd2fe3d64d)

## 4. Agregar modelo y archivo de configuración
Cuando queremos crear una tabla, es necesario agregar un modelo, es así que a cada tabla de base de datos le corresponde un modelo.
Cuando creamos un modelo podemos hacer uso de las Data Anotations que son atributos que podemos ir agregando a los campos de un modelo, por ejemplo, podemos indicar que campo será llave primaria, la longitud o tamaño que tendrá, etc.

![image](https://github.com/PozoCode/ECommerce/assets/35204280/66bb8f62-5ca3-4b62-af16-17a2fa921683)

Pero los Data Anotations no son suficientes, es por ello que usaremos el Fluent API.

## 4.1. Agregar modelo de Comercio
En el proyecto "Modelos" agregaremos una nueva clase llamada "ComercioModel" y definiremos los siguientes campos para la tabla.
a. **ComercioId =>** Será la llave primaria de la tabla.
a. **Nombre=>** Será el Nombre del comercio
a. **Descripcion=>** Será una pequeña descripción del negocio.
a. **Estado=>** Representará el estado, activo o inactivo.

```csharp
public class NegocioModel
{
	[Key]
	public int NegocioId { get; set; }

	[Required(ErrorMessage ="El Nombre es obligatorio")]
	[MaxLength(60, ErrorMessage ="El nombre no debe superar los 60 caracteres")]
	public string Nombre { get; set;}

	[Required(ErrorMessage = "La descripción es obligatorio")]
	[MaxLength(100, ErrorMessage = "La descripción no debe superar los 100 caracteres")]
	public string Descripcion { get; set; }

	[Required(ErrorMessage ="El estado es obligatorio")]
	public bool Estado { get; set; }
}
```
![image](https://github.com/PozoCode/ECommerce/assets/35204280/2c76fca9-fd54-41b6-a8ec-eebb0c890c84)

Hasta el momento sólo hemos hecho uso de los Data Anotations. Si realizaríamos una migración, la tabla sería creada, pero cómo comentamos, no basta realizar está configuración, es mejor hacerlo por el FLuent API.

## 4.1. Agregar Fluent API de Comercio
Dentro del proyecto AccesoDatos, debemos crear una carpeta que contendrá todas las configuraciones que realizaremos a los modelos con el Fluent API.
Por ejemplo, para el modelo Negocio que creaos en el paso anterior, agregaremos una clase llamada "NegocioConfiguracion" donde indicaremos las características que tendrá esta tabla.

```csharp
public class NegocioConfiguracion : IEntityTypeConfiguration<NegocioModel>
{
	public void Configure(EntityTypeBuilder<NegocioModel> builder)
	{
		builder.Property(x => x.NegocioId);
		builder.Property(x => x.Nombre).IsRequired().HasMaxLength(60);
		builder.Property(x => x.Descripcion).IsRequired().HasMaxLength(100);
		builder.Property(x => x.Estado).IsRequired();
		
	}
}
```
![image](https://github.com/PozoCode/ECommerce/assets/35204280/01bbd102-a967-4c93-815d-79270009ba7e)

Cómo último paso nos queda agregar una configuración, si ahora mismo nosotros realizamos la migración, en base de datos se tomará NegocioModel cómo nombre de la tabla, lo que queremos es que sólo se llame "Negocio", esta configuración la realizaremos en el "ApplicationDbContext" dentro de la configuración de Fluent.

`builder.Entity<NegocioModel>().ToTable("Negocio");`

![image](https://github.com/PozoCode/ECommerce/assets/35204280/cba601e5-eb55-46a6-9620-3b7726090a3b)

Ahora estamos listos para realizar la migración.

![image](https://github.com/PozoCode/ECommerce/assets/35204280/0d8227ce-cf1d-46ca-9c26-6df91e3b0838)

