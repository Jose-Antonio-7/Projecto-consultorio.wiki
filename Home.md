# Instalación
### MongoDB Community 6.0

### Mongosh (MongoDB Shell)
# Librerías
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

# Referencias
- [Introduccion basica a MongoDB con ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-mongo-app?view=aspnetcore-7.0&tabs=visual-studio)
- [Ejemplo de implementacion (Incluye MongoContext)](https://github.com/EduardoSampaio/projeto-ddd-asp.core-mongodb)
- [Implementacion de un repositorio generico MongoDB](https://medium.com/@marekzyla95/mongo-repository-pattern-700986454a0e)