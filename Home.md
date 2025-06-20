El test queda así:

[Fact]
public void GetViewReportings_ShouldFilterByLocaleAndDate()
{
    //ARRANGE
    var connection = new SqliteConnection("DataSource=:memory:");
    var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;
    var now = DateTime.UtcNow;

    using (var context = new SQLContext(options))
    {
        context.Database.OpenConnection();
        context.Database.EnsureCreated();

        context.vw_reporting.AddRange(
            new ViewReporting
            {
                Locale = "ES",
                LastUpdateOmega = now.AddHours(-1),
                CampaignName = "Campaign 1"
            },
            new ViewReporting
            {
                Locale = "FR",
                LastUpdateOmega = now.AddHours(-3),
                CampaignName = "Campaign 2"
            },
            new ViewReporting
            {
                Locale = "ES",
                LastUpdateOmega = now.AddHours(-6),
                CampaignName = "Campaign 3"
            }
        );

        context.SaveChanges();

        //ACT
        var resultES = _viewsRepository.Object.GetViewReportingsWithContext(context, "ES", now.AddHours(-2));
        var resultAll = _viewsRepository.Object.GetViewReportingsWithContext(context, "", now.AddHours(-4));

        //ASSERT
        resultES.Should().HaveCount(1);
        resultES[0].Locale.Should().Be("ES");
        resultES[0].CampaignName.Should().Be("Campaign 1");

        resultAll.Should().HaveCount(2);
        resultAll.Any(x => x.Locale == "ES").Should().BeTrue();
        resultAll.Any(x => x.Locale == "FR").Should().BeTrue();
    }
}

Pero me da este error:

  Message: 
    System.InvalidOperationException : Unable to track an instance of type 'ViewReporting' because it does not have a primary key. Only entity types with a primary key may be tracked.

  Stack Trace: 
    StateManager.GetOrCreateEntry(Object entity, IEntityType entityType)
    InternalDbSet`1.SetEntityStates(IEnumerable`1 entities, EntityState entityState)
    InternalDbSet`1.AddRange(TEntity[] entities)
    ViewsRepositoryTest_L1.GetViewReportings_ShouldFilterByLocaleAndDate() line 45
    RuntimeMethodHandle.InvokeMethod(Object target, Void** arguments, Signature sig, Boolean isConstructor)
    MethodBaseInvoker.InvokeWithNoArgs(Object obj, BindingFlags invokeAttr)