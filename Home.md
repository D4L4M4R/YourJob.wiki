public class TestSQLContext : SQLContext
{
    public TestSQLContext(DbContextOptions options) : base(options) { }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);

        // Solución para test: ViewReporting necesita una PK para SQLite
        modelBuilder.Entity<ViewReporting>().HasKey(x => new { x.CampaignName, x.Locale });
    }
}


using (var context = new TestSQLContext(options))
