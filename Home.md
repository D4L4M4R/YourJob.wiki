public partial class SQLContext : DbContext
{

    private static readonly Type[] EnumerationTypes = {
        typeof(EntityTypeEnum),
        typeof(RequestTypeEnum),
        typeof(ChangeStockReasonEnum),
        typeof(EmailTypeEnum),
        typeof(ViewTypeEnum),
        typeof(ReservationStatusEnum),
        typeof(FieldTypeRestrictionEnum)
    };

    private string _connectionString = string.Empty;
    public SQLContext(string conectionString) : this(new DbContextOptionsBuilder<SQLContext>().UseSqlServer(conectionString).Options)
    {

    }
    public SQLContext(DbContextOptions<SQLContext> options) : base(options)
    {

    }







using (var context = new TestSQLContext(options))
