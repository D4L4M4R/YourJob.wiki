Este es el payload de countryDelegation:

{
    "lastTimeOrderRead": "2020-02-18T00:00:00",
    "marketplaceDelegationId": "14",
    "countrySource": "ES",
    "marketplaceDelegationName": "Spanish LDA",
    "canAcceptDenied": true,
    "active": true,
    "readOrders": false,
    "sendRequest": true,
    "awsAccessKeyId": "",
    "secretKey": [
        null
    ],
    "mWSAuthToken": "",
    "sellerId": "",
    "amzPayAwsAccessKeyId": "",
    "amzPaySellerId": "",
    "amzPayClientId": "",
    "countryMarketplaceId": "81429",
    "amzPaySecretKey": "",
    "countryId": 0,
    "id": 70
}


y esta es la clase en la api:

[ExcludeFromCodeCoverage]
public class CountryDelegation
{
    [DataMember(Name = "canAcceptDenied", EmitDefaultValue = false, IsRequired = true)]
    [JsonProperty(PropertyName = "canAcceptDenied")]
    public bool CanAcceptDenied { get; set; }

    [DataMember(Name = "awsAccessKeyId", EmitDefaultValue = false)]
    [JsonProperty(PropertyName = "awsAccessKeyId")]
    public string AwsAccessKeyId { get; set; }

    [DataMember(Name = "secretKey", EmitDefaultValue = false)]
    [JsonProperty(PropertyName = "secretKey")]
    public string SecretKey { get; set; }

    [DataMember(Name = "mWSAuthToken", EmitDefaultValue = false)]
    [JsonProperty(PropertyName = "mWSAuthToken")]
    public string MWSAuthToken { get; set; }

    [DataMember(Name = "sellerId", EmitDefaultValue = false)]
    [JsonProperty(PropertyName = "sellerId")]
    public string SellerId { get; set; }

    [DataMember(Name = "amzPayAwsAccessKeyId", EmitDefaultValue = false)]
    [JsonProperty(PropertyName = "amzPayAwsAccessKeyId")]
    public string AmzPayAwsAccessKeyId { get; set; }

    [DataMember(Name = "amzPaySellerId", EmitDefaultValue = false)]
    [JsonProperty(PropertyName = "amzPaySellerId")]
    public string AmzPaySellerId { get; set; }

    [DataMember(Name = "amzPayClientId", EmitDefaultValue = false)]
    [JsonProperty(PropertyName = "amzPayClientId")]
    public string AmzPayClientId { get; set; }

    [DataMember(Name = "active", EmitDefaultValue = false, IsRequired = true)]
    [JsonProperty(PropertyName = "active")]
    public bool Active { get; set; }

    [DataMember(Name = "lastTimeOrderRead", EmitDefaultValue = false)]
    [JsonProperty(PropertyName = "lastTimeOrderRead")]
    public DateTime? LastTimeOrderRead { get; set; }

    [DataMember(Name = "readOrders", EmitDefaultValue = false, IsRequired = true)]
    [JsonProperty(PropertyName = "readOrders")]
    public bool ReadOrders { get; set; }

    [DataMember(Name = "marketplaceDelegationId", EmitDefaultValue = false)]
    [JsonProperty(PropertyName = "marketplaceDelegationId")]
    public string MarketplaceDelegationId { get; set; }

    [DataMember(Name = "countryId", EmitDefaultValue = false)]
    [JsonProperty(PropertyName = "countryId")]
    public int? CountryId { get; set; }

    [DataMember(Name = "countryDelegationEmail", EmitDefaultValue = false)]
    [JsonProperty(PropertyName = "countryDelegationEmail")]
    public CountryDelegationEmail CountryDelegationEmail { get; set; }

    [DataMember(Name = "countryMarketplaceId", EmitDefaultValue = false)]
    [JsonProperty(PropertyName = "countryMarketplaceId")]
    public string CountryMarketplaceId { get; set; }

    [DataMember(Name = "countrySource", EmitDefaultValue = false)]
    [JsonProperty(PropertyName = "countrySource")]
    public string CountrySource { get; set; }

    [DataMember(Name = "id", EmitDefaultValue = false)]
    [JsonProperty(PropertyName = "id")]
    public int? Id { get; set; }

    [DataMember(Name = "marketplaceDelegationName", EmitDefaultValue = false)]
    [JsonProperty(PropertyName = "marketplaceDelegationName")]
    public string MarketplaceDelegationName { get; set; }

    [DataMember(Name = "amzPaySecretKey", EmitDefaultValue = false)]
    [JsonProperty(PropertyName = "amzPaySecretKey")]
    public string AmzPaySecretKey { get; set; }

    [DataMember(Name = "sendRequest", EmitDefaultValue = false)]
    [JsonProperty(PropertyName = "sendRequest")]
    public bool SendRequest { get; set; }

    public override string ToString()
    {
        StringBuilder stringBuilder = new StringBuilder();
        stringBuilder.Append("class CountryDelegation {\n");
        stringBuilder.Append("  CanAcceptDenied: ").Append(CanAcceptDenied).Append("\n");
        stringBuilder.Append("  AwsAccessKeyId: ").Append(AwsAccessKeyId).Append("\n");
        stringBuilder.Append("  SecretKey: ").Append(SecretKey).Append("\n");
        stringBuilder.Append("  MWSAuthToken: ").Append(MWSAuthToken).Append("\n");
        stringBuilder.Append("  SellerId: ").Append(SellerId).Append("\n");
        stringBuilder.Append("  AmzPayAwsAccessKeyId: ").Append(AmzPayAwsAccessKeyId).Append("\n");
        stringBuilder.Append("  AmzPaySellerId: ").Append(AmzPaySellerId).Append("\n");
        stringBuilder.Append("  AmzPayClientId: ").Append(AmzPayClientId).Append("\n");
        stringBuilder.Append("  Active: ").Append(Active).Append("\n");
        stringBuilder.Append("  LastTimeOrderRead: ").Append(LastTimeOrderRead).Append("\n");
        stringBuilder.Append("  ReadOrders: ").Append(ReadOrders).Append("\n");
        stringBuilder.Append("  MarketplaceDelegationId: ").Append(MarketplaceDelegationId).Append("\n");
        stringBuilder.Append("  CountryId: ").Append(CountryId).Append("\n");
        stringBuilder.Append("  CountryDelegationEmail: ").Append(CountryDelegationEmail).Append("\n");
        stringBuilder.Append("  CountryMarketplaceId: ").Append(CountryMarketplaceId).Append("\n");
        stringBuilder.Append("  CountrySource: ").Append(CountrySource).Append("\n");
        stringBuilder.Append("  Id: ").Append(Id).Append("\n");
        stringBuilder.Append("  MarketplaceDelegationName: ").Append(MarketplaceDelegationName).Append("\n");
        stringBuilder.Append("  AmzPaySecretKey: ").Append(AmzPaySecretKey).Append("\n");
        stringBuilder.Append("}\n");
        return stringBuilder.ToString();
    }

    public string ToJson()
    {
        return JsonConvert.SerializeObject(this, Formatting.Indented);
    }
}