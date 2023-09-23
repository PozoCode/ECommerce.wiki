El Patrón Unit of Work es un patrón de diseño que se utiliza para agrupar varias operaciones (usualmente de una base de datos) en una sola "unidad de trabajo", asegurando que todas estas operaciones se ejecuten o no se ejecuten.

Lo mas fácil es que veamos un ejemplo; Digamos que tienes un comercio electrónico. Un usuario hace un pedido, el cual involucra varios pasos como verificar el inventario, crear la orden, descontar el inventario y finalmente, enviar una confirmación por correo electrónico. Cada uno de estos pasos modifica el estado de tu aplicación. (en un monolito, en [arquitecturas distribuídas].

Si algo sale mal en medio del proceso, necesitas asegurarte de que la base de datos no quede en un estado inconsistente. Aquí es donde el Patrón Unit of Work es útil. Garantiza que todas las operaciones se realicen con éxito, o si hay una que falla, entonces todas las operaciones se deshacen (roll back).

Esta lógica se puede aplicar a cualquier otra aplicación. 

En resumen, lo importante es que apliquemos Unit Of Work para todas aquellas operaciones que necesitan alterar más de una tabla en la base de datos, aunque también podemos tener escenarios donde llamamos a APIs de terceros, pero en el 99% de los casos, va a ser exclusivo de la base de datos.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/d1977798-c579-44a9-80d4-feb39cbcf31d)

## 1. Implementar interfaz genérica
Dentro del proyecto "AccesoDatos" debemos crear un nuevo directorio o carpeta llamado "Repositorio".
![image](https://github.com/PozoCode/ECommerce/assets/35204280/0b17fb2f-46a9-4655-81ef-122b40861ae8)

Dentro del directorio "Repositorio" debemos agregar una subdirectorio o carpeta llamada IRepositorio.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/fe749322-fb36-4491-bac5-0156c48936e5)

En IRepositorio agregaremos una interface, pulsamos clic derecho sobre el "IRepositorio".
![image](https://github.com/PozoCode/ECommerce/assets/35204280/573e97ec-0c70-44ca-a794-066c43540158)

A continuación seleccionamos agregar un nuevo elemento
![image](https://github.com/PozoCode/ECommerce/assets/35204280/6a26fe50-3463-40a6-9baa-d73a940ed923)

Seleccionamos el tipo Interface, la nombramos cómo "IRepositorio" y agregamos.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/b6d57ae4-9d20-47de-a264-260f80a05e39)

El el IRepositorio agregaremos todos los métodos con los que trabajaremos.

```csharp
 public interface IRepositorio<T> where T : class
{
	//Métodos que usaremos en el proyecto

	Task<T> Get(int id);

	Task<IEnumerable<T>> GetAll(
		Expression<Func<T, bool>> filters = null,
		Func<IQueryable<T>, IOrderedQueryable<T>> orderBy = null,
		string includeProperties = null,
		bool isTracking = true
		);

	Task<T> GetFirst(
		Expression<Func<T, bool>> filters = null,
		string includeProperties = null,
		bool isTracking = true
		);

	Task Add(T entidad);

	void Remove(T entidad);

	void RemoveRange(IEnumerable<T> entidad);
}
```

![image](https://github.com/PozoCode/ECommerce/assets/35204280/3b62bbfd-508c-4848-b77e-3ebf507a3e00)

## 2. Implementar repositorio genérico
Debemos agregar una clase llamada "Repositorio" dentro del directorio "Repositorio" del proyecto AccesoDatos.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/1e559945-6d1f-431b-bdec-f0b96994b82c)

Este repositorio genérico será una herencia de la IRepositorio y tendrá los métodos y las acciones.
```csharp
public class Repositorio<T> : IRepositorio<T> where T : class
{

	private readonly ApplicationDbContext _context;
	internal DbSet<T> dbSet;

	public Repositorio(ApplicationDbContext context)
	{
		_context = context;
		dbSet = _context.Set<T>();
	}

	// Insert into table
	public async Task Add(T entidad)
	{
		await dbSet.AddAsync(entidad);
	}

	// Select * from where id
	public async Task<T> Get(int id)
	{
		return await dbSet.FindAsync(id);
	}

	public async Task<IEnumerable<T>> GetAll(Expression<Func<T, bool>> filters = null, 
		Func<IQueryable<T>, IOrderedQueryable<T>> orderBy = null,
		string includeProperties = null, bool isTracking = true)
	{
		IQueryable<T> query = dbSet;
		if(filters != null)
		{
			query = query.Where(filters);
		}

		if(includeProperties != null)
		{
			foreach (var propertie in includeProperties.Split(new char[] {','}, StringSplitOptions.RemoveEmptyEntries))
			{
				query = query.Include(propertie);
			}
		}

		if(orderBy != null)
		{
			query = orderBy(query);
		}

		if (!isTracking)
		{
			query = query.AsNoTracking();
		}

		return await query.ToListAsync();

	}

	public async Task<T> GetFirst(Expression<Func<T, bool>> filters = null, string includeProperties = null, bool isTracking = true)
	{
		IQueryable<T> query = dbSet;
		if (filters != null)
		{
			query = query.Where(filters);
		}

		if (includeProperties != null)
		{
			foreach (var propertie in includeProperties.Split(new char[] { ',' }, StringSplitOptions.RemoveEmptyEntries))
			{
				query = query.Include(propertie);
			}
		}
		
		if (!isTracking)
		{
			query = query.AsNoTracking();
		}

		return await query.FirstOrDefaultAsync();
	}

	public void Remove(T entidad)
	{
		dbSet.Remove(entidad);
	}

	public void RemoveRange(IEnumerable<T> entidad)
	{
		dbSet.RemoveRange(entidad);
	}
}
```

Finalmente tendremos toda la configuración de repositorio realizada para el proyecto.
![image](https://github.com/PozoCode/ECommerce/assets/35204280/06ad8ade-a7dc-46ec-b0dc-f58bf3b07fe9)


