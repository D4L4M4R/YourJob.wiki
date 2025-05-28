    public class InsertPartnerOrderCommand
    {

        public InsertPartnerOrderCommand(PartnerOrderModel partnerOrder, string marketplaceId)
        {
            PartnerOrder = partnerOrder;
            MarketplaceId = marketplaceId;
        }

        public PartnerOrderModel PartnerOrder { get; private set; }
        public string MarketplaceId { get; private set; }
    }

using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using Newtonsoft.Json;
using Omega.Business.Models.Order;

namespace Omega.Business.Partner.Models.Order;

public class PartnerOrderModel : OrderExternalBase
{
    [JsonProperty("id")]
    public string Id { get; set; }

    [JsonProperty("campaignId")]
    public string CampaignId { get; set; }

    [JsonProperty("quantityOrdered")]
    public int QuantityOrdered { get; set; }

    [JsonProperty("pricing")]
    [Required]
    public PartnerPricingModel Pricing { get; set; }

    [JsonProperty("customerInfo")]
    public PartnerCustomerInformationModel CustomerInfo { get; set; }

    [JsonProperty("customAttributes")]
    public List<PartnerCustomAttributeModel> CustomAttributes { get; set; }

    [JsonProperty("marketplaceId")]
    public string MarketplaceId { get; set; }

    [JsonProperty("countryURI")]
    public string CountryURI { get; set; }

    [JsonProperty("countrySource")]
    public string CountrySource { get; set; }

    [JsonProperty("owner")]
    public string Owner { get; set; }

    [JsonProperty("returnInformation")]
    public ReturnInfoModel ReturnInformation { get; set; }

    [JsonProperty("reservationId")]
    public int? ReservationId { get; set; }
}

public class PartnerCustomAttributeModel
{
    [JsonProperty("key")]
    public string Key { get; set; }

    [JsonProperty("value")]
    public string Value { get; set; }
}

using System;

namespace Omega.Business.Partner.Models.Order;

public class PartnerCustomerInformationModel
{
    public string Name { get; set; }

    public string Surname1 { get; set; }

    public string Surname2 { get; set; }

    public string IdCard { get; set; }

    public string Gender { get; set; }

    public string Occupation { get; set; }

    public DateTime BirthDate { get; set; }

    public string Email { get; set; }

    public string Phone { get; set; }

    public string Province { get; set; }

    public string StateOrRegion { get; set; }

    public string City { get; set; }

    public string PostalCode { get; set; }

    public string Nationality { get; set; }

    public string AddressLine1 { get; set; }

    public string AddressLine2 { get; set; }

    public string AddressLine3 { get; set; }

    public string AddressLine4 { get; set; }

    public string StreetType { get; set; }

    public string StreetName { get; set; }

    public string FullName
    {
        get
        {
            string text = string.Empty;
            string text2 = string.Empty;
            if (!string.IsNullOrWhiteSpace(Name))
            {
                text = Name + " ";
            }

            if (!string.IsNullOrWhiteSpace(Surname1))
            {
                text2 = Surname1 + " ";
            }

            return text + text2 + Surname2;
        }
    }

    public string BusinessName { get; set; }
}

using System;
using System.ComponentModel.DataAnnotations;
using System.Runtime.Serialization;
using Omega.Business.Base.Enums;

namespace Omega.Business.Models.Order;

[DataContract]
public class ReturnInfoModel
{
    private DateTime? _returnDate;

    [Required]
    [DataMember(Name = "returnDate")]
    public string ReturnDate
    {
        get
        {
            if (!_returnDate.HasValue)
            {
                return null;
            }

            return _returnDate.Value.Date.ToString("yyyy-MM-ddT00:00:00.0000000Z");
        }
        set
        {
            _returnDate = (DateTime.TryParse(value, out var result) ? new DateTime?(result) : null);
        }
    }

    [DataMember(Name = "address1")]
    public string Address1 { get; set; }

    [DataMember(Name = "address2")]
    public string Address2 { get; set; }

    [DataMember(Name = "address3")]
    public string Address3 { get; set; }

    [DataMember(Name = "address4")]
    public string Address4 { get; set; }

    [DataMember(Name = "city")]
    public string City { get; set; }

    [DataMember(Name = "postCode")]
    public string PostCode { get; set; }

    [DataMember(Name = "businessName")]
    public string BusinessName { get; set; }

    [DataMember(Name = "fulfilmentType")]
    public FulfilmentTypeEnum? FulfilmentType { get; set; }

    [DataMember(Name = "locationCode")]
    public string LocationCode { get; set; }

    [DataMember(Name = "phone")]
    public string Phone { get; set; }

    [DataMember(Name = "stateOrRegion")]
    public string StateOrRegion { get; set; }
}