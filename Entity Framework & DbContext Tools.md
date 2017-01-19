Cofoundry uses Entity Framework Code First as its ORM strategy. You are free to use other tools and methodologies for your data access but using EF will allow you to re-use some of the existing Cofoundry features.


## DbContext Tools

There are a handful of ways to create a DbContext in EF, but our approach is to hand-code it using a few helpers to cut down on boilerplate. Here's an example:

```csharp
using Cofoundry.Core;
using Cofoundry.Domain.Data;
using System.Data.Entity;

public partial class MySiteDbContext : DbContext
{
    static MySiteDbContext()
    {
        Database.SetInitializer<MySiteDbContext>(null);
    }

    public MySiteDbContext()
        : base(DbConstants.ConnectionStringName)
    {
        DbContextConfigurationHelper.SetDefaults(this);
    }

    public DbSet<Cat> Cats { get; set; }
    public DbSet<Dog> Dogs { get; set; }
        
    protected override void OnModelCreating(DbModelBuilder modelBuilder)
    {
        modelBuilder
            .UseDefaultConfig()
            .Map(new CatMap())
            .Map(new DogMap());
    }
}
```

See the [SPASite Sample](https://github.com/cofoundry-cms/Cofoundry.Samples.SPASite) for an example of this.

#### DB Context

- `DbContextConfigurationHelper.SetDefaults(dbContext)`: Adds a console logger and disables lazy loading (to prevent accidental [n+1 queries](https://secure.phabricator.com/book/phabcontrib/article/n_plus_one/))

#### Constants

- `DbConstants.ConnectionStringName`: The connection string name for the Cofoundry db connection which you can re-use for other connections to the Cofoundry database.
- `DbConstants.DefaultAppSchema`: The default/suggested schema for your applications tables "app", but you can alternatively use you own.
- `DbConstants.CofoundrySchema`: The schema for Cofoundry tables "Cofoundry"

#### Mapping

 - `dbModelBuilder.UseDefaultConfig()`: Shortcut that sets the default schema to 'app' and removes the `PluralizingTableNameConvention`.
 - `dbModelBuilder.Map`: A shortcut to `dbModelBuilder.Configurations.Add(mapper)` that allows method chaining.

#### CMS Data Class Mapping

You can mix classes from the Cofoundry DbContext into your own DbContext if you want to link to entities like Images, Users or Pages. To pull in the mappings you can use `dbModelBuilder.MapCofoundryContent()` in the `OnModelCreating` override.


## Executing Stored Procedures & Raw Sql 

`IEntityFrameworkSqlExecutor` helps you to execute raw SQL statements against an EF DataContext, including methods for executing table queries, scalar queries, commands and commands with an output parameter.

```csharp
public class SetCatFavoriteCommandHandler : IAsyncCommandHandler<SetCatFavoriteCommand>
{
    private readonly IEntityFrameworkSqlExecutor _entityFrameworkSqlExecutor;

    public SetCatFavoriteCommandHandler(
        IEntityFrameworkSqlExecutor entityFrameworkSqlExecutor
        )
    {
        _entityFrameworkSqlExecutor = entityFrameworkSqlExecutor;
    }

    public Task ExecuteAsync(SetCatFavoriteCommand command, IExecutionContext executionContext)
    {
        return _entityFrameworkSqlExecutor
            .ExecuteCommandAsync("app.Cat_SetFavorite",
                new SqlParameter("@CatId", command.CatId),
                new SqlParameter("@UserId", executionContext.UserContext.UserId),
                new SqlParameter("@IsLiked", command.IsLiked),
                new SqlParameter("@CreateDate", executionContext.ExecutionDate)
                );
    }
}
```

## Managing transactions

For the most part transaction management isn't necessary because EF wraps `SaveChanges()` in a transaction for us. For occasions when we need to run a transaction across multiple statements Cofoundry has `ITransactionScopeFactory` which abstracts EF transactions and additionally allows us to use nested transaction scopes.

```csharp
public class AddBlogPostHandler
{
    private readonly MyDbContext _myDbContext;
    private readonly ITransactionScopeFactory _transactionScopeFactory;

    public AddBlogPostHandler(
        MyDbContext myDbContext,
        ITransactionScopeFactory transactionScopeFactory
        )
    {
        _myDbContext = myDbContext;
        _transactionScopeFactory = transactionScopeFactory;
    }

    public async Task ExecuteAsync(AddBlogPostCommand command)
    {
        using (var scope = _transactionScopeFactory.Create())
        {
            // .. code to create and add a draft blog post to the context
            await _myDbContext.SaveChangesAsync();

            var publishBlogPostCommand = new PublishBlogPostCommand();
            // ..set some variables on the PublishBlogPostCommand
            await PublishBlogPostAsync(command);

            scope.Complete();
        }
    }
}
```

Why not use `TransactionScope`? There are issues with using TransactionScope and 
EF async (invoking MSDTS) and also it is not currently supported in .Net Core.


