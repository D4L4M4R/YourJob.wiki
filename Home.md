Este test:

[Fact]
public async Task GetCampaignOfferByQuoteId_ShouldReturnExpected()
{
    // Arrange
    var quoteId = "QUOTE-TEST";
    var campaignOmegaId = "OMEGA-001";

    var campaign = NewCampaignSQL();
    var offer = new CampaignOfferSQL
    {
        Id = 1,
        QuoteId = quoteId,
        Campaign = campaign
    };

    var connection = new SqliteConnection("DataSource=:memory:");
    var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

    using (var context = new SQLContext(options))
    {
        context.Campaigns.Add(campaign);
        context.SaveChanges();
        context.CampaignOffer.Add(offer);
        context.SaveChanges();

        var repo = new CampaignOfferRepository(TestHelper.GetIConfigurationRoot());

        // Act
        var result = await repo.GetCampaignOfferByQuoteIdWithContext(context, quoteId, campaignOmegaId);

        // Assert
        result.Should().NotBeNull();
        result.QuoteId.Should().Be(quoteId);
        result.Campaign.OmegaId.Should().Be(campaignOmegaId);
    }
}


private CampaignSQL NewCampaignSQL()
{
    var owner = new OwnerSQL()
    {
        Id = 1,
        CountryCode = "ES",
        Locale = "ES",
        Name = "Test",
        Subscription = "Sub"
    };

    var cg = new CampaignGroupSQL()
    {
        Id = 1,
        Car = new CarSQL("1.5 cti", "-", "-", "-",
                new CampaignParentSQL()
                {
                    Id = 1,
                    BodyStyle = "BodyStyle",
                    BrandName = "Toyota",
                    ModelName = "Prius",
                    Owner = owner,
                    ModelYearRange = "2015-2016",
                    MaximumOutputPower = "250",
                    TransmissionType = "manual",
                    FuelType = "Diesel",
                    DriveSystem = "manual",
                    SKU = "GSA256894"
                }),
        SKU = "GSA2963014"
    };

    var country = new CountrySQL() { CountryCode = "ES", Owner = owner, Locale = "ES", Name = "Spain", Active = true };
    var c = new CampaignSQL("1234", 1, "1234", country: country, campaignGroup: cg, InfrastructureConstants.EUR)
    {
        Id = 1
    };
    return c;
}

Me está devolviendo este error:

Message: 
  Microsoft.EntityFrameworkCore.DbUpdateException : An error occurred while saving the entity changes. See the inner exception for details.
  ---- Microsoft.Data.Sqlite.SqliteException : SQLite Error 1: 'no such table: Owner'.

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
  SQLContext.SaveChanges() line 435
  CampaignOfferRepositoryTest_L1.GetCampaignOfferByQuoteId_ShouldReturnExpected() line 111
  --- End of stack trace from previous location ---
  ----- Inner Stack Trace -----
  SqliteException.ThrowExceptionForRC(Int32 rc, sqlite3 db)
  SqliteCommand.PrepareAndEnumerateStatements()+MoveNext()
  SqliteCommand.GetStatements()+MoveNext()
  SqliteDataReader.NextResult()
  SqliteCommand.ExecuteReader(CommandBehavior behavior)
  SqliteCommand.ExecuteDbDataReader(CommandBehavior behavior)
  RelationalCommand.ExecuteReader(RelationalCommandParameterObject parameterObject)
  ReaderModificationCommandBatch.Execute(IRelationalConnection connection)
