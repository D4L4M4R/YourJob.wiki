El test me daba este error:

Message: 
  System.InvalidOperationException : Unable to track an instance of type 'EvolutionExtendedSQL' because it does not have a primary key. Only entity types with a primary key may be tracked.

Stack Trace: 
  StateManager.GetOrCreateEntry(Object entity, IEntityType entityType)
  InternalDbSet`1.SetEntityStates(IEnumerable`1 entities, EntityState entityState)
  InternalDbSet`1.AddRange(TEntity[] entities)
  ViewsRepositoryTest_L1.GetEntitiesEvolutionExtended_ShouldReturnAllResults() line 162
  RuntimeMethodHandle.InvokeMethod(Object target, Void** arguments, Signature sig, Boolean isConstructor)
  MethodBaseInvoker.InvokeWithNoArgs(Object obj, BindingFlags invokeAttr)

así que en la clase TestSQLContext, añadí esta línea:

modelBuilder.Entity<EvolutionExtendedSQL>().HasKey(x => new { x.Id });

quedando la clase así:

        public class TestSQLContext : SQLContext
        {
            public TestSQLContext(DbContextOptions<SQLContext> options) : base(options) { }

            protected override void OnModelCreating(ModelBuilder modelBuilder)
            {
                base.OnModelCreating(modelBuilder);

                // Solution for the test: ViewReporting needs a PK for SQLite
                modelBuilder.Entity<ViewReporting>().HasKey(x => new { x.CampaignName, x.Locale });
                modelBuilder.Entity<EvolutionExtendedSQL>().HasKey(x => new { x.Id });
            }
        }


y el test así:

[Fact]
public void GetEntitiesEvolutionExtended_ShouldReturnAllResults()
{
    // Arrange
    var connection = new SqliteConnection("DataSource=:memory:");
    var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

    var entity1 = new EvolutionExtendedSQL
    {
        Id = 1,
        Locale = "ES",
        LastUpdateOmega = new DateTime(2024, 01, 10),
        Action = "created"
    };

    var entity2 = new EvolutionExtendedSQL
    {
        Id = 2,
        Locale = "ES",
        LastUpdateOmega = new DateTime(2024, 01, 15),
        Action = "updated"
    };

    var excluded = new EvolutionExtendedSQL
    {
        Id = 3,
        Locale = "FR",
        LastUpdateOmega = new DateTime(2024, 01, 05),
        Action = "excluded"
    };

    using (var context = new TestSQLContext(options))
    {
        context.EntitiesEvolutionExtended.AddRange(entity1, entity2, excluded);
        context.SaveChanges();

        // Act
        var result = _viewsRepository.Object.GetViewEntitiesEvolutionExtendedWithContext(context, "ES", new DateTime(2024, 01, 08));

        // Assert
        result.Should().NotBeNull();
        result.Should().HaveCount(2);
        result.Should().OnlyContain(x => x.Locale == "ES" && x.LastUpdateOmega >= new DateTime(2024, 01, 08));
        result.Select(x => x.Action).Should().Contain(["created", "updated"]);
    }
}

pero ahora me da este error:

Message: 
  Microsoft.EntityFrameworkCore.DbUpdateException : An error occurred while saving the entity changes. See the inner exception for details.
  ---- Microsoft.Data.Sqlite.SqliteException : SQLite Error 1: 'no such table: EntitiesEvolutionExtended'.

Stack Trace: 
  ReaderModificationCommandBatch.Execute(IRelationalConnection connection)
  BatchExecutor.Execute(IEnumerable`1 commandBatches, IRelationalConnection connection)
  RelationalDatabase.SaveChanges(IList`1 entries)
  StateManager.SaveChanges(IList`1 entriesToSave)
  StateManager.SaveChanges(StateManager stateManager, Boolean acceptAllChangesOnSuccess)
  <>c.<SaveChanges>b__112_0(DbContext _, ValueTuple`2 t)
  NonRetryingExecutionStrategy.Execute[TState,TResult](TState state, Func`3 operation, Func`3 verifySucceeded)
  StateManager.SaveChanges(Boolean acceptAllChangesOnSuccess)
  DbContext.SaveChanges(Boolean acceptAllChangesOnSuccess)
  DbContext.SaveChanges()
  SQLContext.SaveChanges() line 433
  ViewsRepositoryTest_L1.GetEntitiesEvolutionExtended_ShouldReturnAllResults() line 163
  RuntimeMethodHandle.InvokeMethod(Object target, Void** arguments, Signature sig, Boolean isConstructor)
  MethodBaseInvoker.InvokeWithNoArgs(Object obj, BindingFlags invokeAttr)
  ----- Inner Stack Trace -----
  SqliteException.ThrowExceptionForRC(Int32 rc, sqlite3 db)
  SqliteCommand.PrepareAndEnumerateStatements()+MoveNext()
  SqliteCommand.GetStatements()+MoveNext()
  SqliteDataReader.NextResult()
  SqliteCommand.ExecuteReader(CommandBehavior behavior)
  SqliteCommand.ExecuteDbDataReader(CommandBehavior behavior)
  RelationalCommand.ExecuteReader(RelationalCommandParameterObject parameterObject)
  ReaderModificationCommandBatch.Execute(IRelationalConnection connection)

No sé si he hecho bien o es que me falta algo