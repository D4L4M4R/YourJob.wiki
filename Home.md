public class TestMarketplaceResultLine : MarketplaceResultLine
{
    public TestMarketplaceResultLine(string errorMessage)
    {
        ErrorMessage = errorMessage;
        LineNumber = 1;
        OriginalRecordNumber = 1;
        ErrorCode = "TEST_CODE";
        ErrorType = "TEST_TYPE";
    }
}


var errors = new List<MarketplaceResultLine>
{
    new TestMarketplaceResultLine("Error 1"),
    new TestMarketplaceResultLine("Error 2")
};
