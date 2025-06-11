DeleteLogById_ShouldWork me da este error:

Message: 
  Microsoft.EntityFrameworkCore.DbUpdateException : An error occurred while saving the entity changes. See the inner exception for details.
  ---- Microsoft.Data.Sqlite.SqliteException : SQLite Error 19: 'NOT NULL constraint failed: LogApp.Date'.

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
  LogRepositoryTest_L1.DeleteLogById_ShouldWork() line 96
  --- End of stack trace from previous location ---
  ----- Inner Stack Trace -----
  SqliteException.ThrowExceptionForRC(Int32 rc, sqlite3 db)
  SqliteDataReader.NextResult()
  SqliteCommand.ExecuteReader(CommandBehavior behavior)
  SqliteCommand.ExecuteDbDataReader(CommandBehavior behavior)
  RelationalCommand.ExecuteReader(RelationalCommandParameterObject parameterObject)
  ReaderModificationCommandBatch.Execute(IRelationalConnection connection)