# Instalación
### MongoDB Community 6.0.5
El siguiente link nos llevará a la página para descargar MongoDB Community Server: https://www.mongodb.com/try/download/community
Seleccionaremos la plataforma Windows, Versión 6.0.5

Entonces se descargará el paquete de instalación msi, procedemos a darle doble click y seguiremos los pasos de instalación dejando las opciones por default, cuando lleguemos a la instalación de Mongo como servicio lo dejamos en "Network Service User". Habiendo seguido estos pasos también deberíamos de haber descargado MongoDB Compass.

Para más información se deja la guía de instalación de MongoDB Community en Windows: 
https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-windows/
### Mongosh (MongoDB Shell)
El siguiente link es donde podremos descargar Mongosh, seleccionando la versión sea para Windows y versión 1.8.2. Mongosh es la aplicación por medio de la cual podremos estar accediendo a nuestras bases de dato para ver sus contenidos.
https://www.mongodb.com/try/download/shell

Link de proceso de instalación de MongoDB Shell.
https://www.mongodb.com/docs/mongodb-shell/

Para acceder a Mongosh podemos buscarlo como aplicación en nuestro sistema o entrar al Simbolo del Sistema (cmd) y usar el comando "mongosh" para iniciarlo.
# Librerías
### Capa de Aplicación

`MongoDB.Bson` Version 2.19.1
### Capa de Infraestructura de MongoDB

`MongoDB.Driver` Version 2.19.1

`MongoDB.Driver.Core` Version 2.19.1
# Código
## BsonCollectionAttribute
`BsonCollectionAttribute `es una clase que se ubica en la carpeta de **Entidades** en **Dominio**, su funcion es permitir a las otras entidades tener un atributo donde se guarde el **nombre de su Coleccion** de MongoDB
```
using System;
using System.Collections.Generic;
using System.Text;

namespace Consultorio.Dominio.Entidades
{
    [AttributeUsage(AttributeTargets.Class, Inherited = false)]
    public class BsonCollectionAttribute : Attribute
    {
        public string CollectionName { get; }

        public BsonCollectionAttribute(string collectionName)
        {
            CollectionName = collectionName;
        }
    }
}
```
Ejemplo de aplicacion: 
```
namespace Consultorio.Dominio.Entidades
{
    [BsonCollection("Clientes")]
    public class Cliente : Persona
    {
        ...
    }
}
```
## MongoContext.cs

`MongoContext.cs` es la clase del contexto donde almacenamos la configuracion necesaria para acceder a la base de datos de Mongo, esta configuracion se extrae de `appsettings.json`

```
using MongoDB.Driver;
using System;
using System.IO;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using Microsoft.Extensions.Configuration;
using Consultorio.Dominio.Entidades;

namespace Consultorio.infraestructura.MongoDB.Context
{
    public class MongoContext
    {

        public readonly MongoClient mongoClient;
        public readonly IMongoDatabase database;
        public IConfigurationRoot Configuration { get; }

        public MongoContext()
        {
            Configuration = new ConfigurationBuilder().SetBasePath(Directory.GetCurrentDirectory()).AddJsonFile("appsettings.json").Build();
            mongoClient = new MongoClient(Configuration["MongoDBDatabase:ConnectionString"]);
            database = mongoClient.GetDatabase(Configuration["MongoDBDatabase:DatabaseName"]);
        }
    }
}
```

## appsettings.json

En `appsettings.json` se necesitaran dos cosas, `ConnectionString `y `DatabaseName`, el `ConnectionString `lo obtenemos de **MongoDB Compass** justo al entrar:

![image](https://github.com/Jose-Antonio-7/Projecto-consultorio/assets/123270797/d4c59e1e-fc45-4bc2-855d-7a83d5035242)

Y `DatabaseName `corresponde al nombre que le hayas dado a la base, en este caso Consultorio

```
"MongoDBDatabase": {
    "ConnectionString": "mongodb://localhost:27017",
    "DatabaseName": "Consultorio",
  },
```
## Repositorio generico

`Repository.cs` tiene la funcion de nuestro **repositorio generico**, la diferencia mas grande y lo que supuso el mayor reto a trabajar fue que **MongoDB no puede utilizar Entity Framework**, por lo que no podemos asignarle el nombre de **Coleccion **(equivalente de **tabla**) como ya habiamos hecho:

```
public DbSet<Cliente> Clientes { get; set; }
public DbSet<Doctor> Doctores { get; set; }
public DbSet<Consulta> Consultas { get; set; }
public DbSet<User> Users { get; set; }
```

En lugar de esto hicimos lo comentado arriba de agregar el atributo `BsonCollection`, de manera que se utilice en el siguiente codigo extrayendose en `GetCollectionName`

```
using Consultorio.Dominio.Entidades;
using Consultorio.Dominio.Repositorios;
using Consultorio.infraestructura.MongoDB.Context;
using MongoDB.Bson;
using MongoDB.Bson.Serialization;
using MongoDB.Driver;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Consultorio.infraestructura.MongoDB.Repositorios
{
    public class Repository<T> : IRepository<T> where T : Entity
    {
        private readonly MongoContext _mongoContext;
        private readonly IMongoCollection<T> _collection;

        public Repository()
        {
            _mongoContext = new MongoContext();
            _collection = _mongoContext.database.GetCollection<T>(GetCollectionName(typeof(T)));

        }

        //Este metodo es lo que nos permite extraer el nombre de la coleccion (equivalente a tabla en MongoDB) dependiendo de la clase 
        //y usarlo para las operaciones
        private protected string GetCollectionName(Type documentType)
        {
            return ((BsonCollectionAttribute)documentType.GetCustomAttributes(
                    typeof(BsonCollectionAttribute),
                    true)
                .FirstOrDefault())?.CollectionName;
        }

        public Task AcceptChanges()
        {
            throw new NotImplementedException();
        }

        public async Task<List<T>> GetAll()
        {
            return await _collection.Find(_ => true).ToListAsync();
        }

        public async Task<T> GetById( string id)
        {
            var resultado = await _collection.Find(x => x.Id.Equals(id)).FirstOrDefaultAsync();
            return resultado;
        }

        public async Task Save(T entity)
        {
            await _collection.InsertOneAsync(entity);
        }
    }
}
```

## Program.cs
**Infraestructura MongoDB**

Esto esta pendiente de revision, comentarlo no afecta el funcionamiento, esto se debe probablemente a que `MongoContext` hace lo mismo de manera separada y es el que esta implementado en los repositorios. Por lo que esta parte se puede ignorar de momento

```
builder.Services.Configure<MongoDBDatabaseSettings>(
  builder.Configuration.GetSection("MongoDBDatabase"));

builder.Services.AddSingleton<MongoDBDatabaseSettings>(serviceProvider =>
  serviceProvider.GetRequiredService<IOptions<MongoDBDatabaseSettings>>().Value);

builder.Services.AddScoped(typeof(IRepository<>), typeof(Repository<>));
```

Para hacer el cambio entre SQLServer y MongoDB solo se necesita descomentar el que se quiere usar y comentar el otro. Ejemplo usando MongoDB:

```
using Consultorio.infraestructura.MongoDB.Repositorios;
//using Consultorio.infraestructura.SqlServer.Repositorios;
```
# Referencias
- [Introduccion basica a MongoDB con ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-mongo-app?view=aspnetcore-7.0&tabs=visual-studio)
- [Ejemplo de implementacion (Incluye MongoContext)](https://github.com/EduardoSampaio/projeto-ddd-asp.core-mongodb)
- [Implementacion de un repositorio generico MongoDB](https://medium.com/@marekzyla95/mongo-repository-pattern-700986454a0e)