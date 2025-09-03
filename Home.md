    [ExcludeFromCodeCoverage]
    public class CountryDelegationInsertCommand : CountryDelegationUpdateCommand
    {            

        public CountryDelegationInsertCommand(bool isAmz, string awsAccessKeyId, string secretKey, string mWSAuthToken, string sellerId, 
            string amzPayAwsAccessKeyId, string amzPaySecretKey, string amzPaySellerId, string amzPayClientId, bool active, bool canAcceptDenied, 
            bool readOrders, string countryMarketplaceId, string marketplaceDelegationId, bool sendRequest) 
            : base(isAmz, awsAccessKeyId, secretKey, mWSAuthToken, 
                sellerId, amzPayAwsAccessKeyId, amzPaySecretKey, amzPaySellerId, amzPayClientId, active, canAcceptDenied, readOrders, 
                countryMarketplaceId, sendRequest)
        {
            MarketplaceDelegationId = marketplaceDelegationId;
        }
        public string MarketplaceDelegationId { get; internal set; }
    }

[ExcludeFromCodeCoverage]
public class CountryDelegationUpdateCommand: CommandEncryptedBase
{
    internal protected CountryDelegationUpdateCommand()
    {

    }
      
    public CountryDelegationUpdateCommand(bool isAmz, string awsAccessKeyId, string secretKey, string mWSAuthToken, string sellerId, string amzPayAwsAccessKeyId, 
        string amzPaySecretKey, string amzPaySellerId, string amzPayClientId, bool active, bool canAcceptDenied, bool readOrders, string countryMarketplaceId, bool sendRequest):this()
    {
        IsAmz = isAmz;
        AwsAccessKeyId = awsAccessKeyId;
        SecretKey = secretKey;
        MWSAuthToken = mWSAuthToken;
        SellerId = sellerId;
        AmzPayAwsAccessKeyId = amzPayAwsAccessKeyId;
        AmzPaySecretKey = amzPaySecretKey;
        AmzPaySellerId = amzPaySellerId;
        AmzPayClientId = amzPayClientId;
        Active = active;
        CanAcceptDenied = canAcceptDenied;
        ReadOrders = readOrders;
        CountryMarketplaceId = countryMarketplaceId;
        SendRequest = sendRequest;
        Encrypt();
    }

    public string MWSAuthToken { get; internal set; }
    public string SellerId { get; internal set; }
    public string AmzPayAwsAccessKeyId { get; internal set; }
    public string AmzPaySecretKey { get; internal set; }
    public string AmzPaySellerId { get; internal set; }
    public string AmzPayClientId { get; internal set; }
    public bool Active { get; internal set; }
    public bool CanAcceptDenied { get; internal set; }
    public bool ReadOrders { get; internal set; }
    public string CountryMarketplaceId { get; internal set; }
    public bool IsAmz { get; internal set; }
    public string AwsAccessKeyId { get; internal set; }
    public string SecretKey { get; internal set; }
    public bool SendRequest { get; internal set; }


    private void Encrypt()
    {
        EncryptValues(
            (nameof(AwsAccessKeyId)),
            (nameof(SecretKey)),
            (nameof(MWSAuthToken)),
            (nameof(SellerId)),
            (nameof(AmzPayAwsAccessKeyId)),
            (nameof(AmzPaySecretKey)),
            (nameof(AmzPaySellerId)),
            (nameof(AmzPayClientId))
            );
    }
}