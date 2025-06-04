public abstract class MarketplaceResultLine
{
    public int LineNumber { get; set; }

    public int OriginalRecordNumber { get; set; }

    public string ErrorCode { get; set; }

    public string ErrorType { get; set; }

    public string ErrorMessage { get; set; }
}