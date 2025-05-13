using ALD.RepositoryBaseCosmosDB.Models;
using Infrastructure;
using Newtonsoft.Json;
using PartnerCommunicator.Abstractions.Models;
using System;
using System.Diagnostics.CodeAnalysis;

namespace RepositoryCosmosDB.Models
{
	/// <summary>
	/// Order in cosmos
	/// </summary>
	[ExcludeFromCodeCoverage]
	public class OrderDocument : Order, ICosmosEntity
	{
		[JsonProperty("returnInformation", NullValueHandling = NullValueHandling.Ignore)]
		public ReturnInfo ReturnInformation { get; set; }
		[JsonIgnore]
		public string PartitionKey => CountrySource;
	}
	/// <summary>
	/// Return information
	/// </summary>
	public class ReturnInfo
	{
		/// <summary>
		/// Return address
		/// </summary>
		[JsonProperty("returnAddress", NullValueHandling = NullValueHandling.Ignore)]
		public ReturnAddress ReturnAddress { get; set; }

		/// <summary>
		/// Date when the return will be done
		/// </summary>
		[JsonProperty("returnDate", NullValueHandling = NullValueHandling.Ignore)]
		public DateTime? ReturnDate { get; set; }
	}
	/// <summary>
	/// Return address information
	/// </summary>
	public class ReturnAddress
	{
		[JsonProperty("address1")]
		public string Address1 { get; set; }

		[JsonProperty("address2", NullValueHandling = NullValueHandling.Ignore)]
		public string Address2 { get; set; }

		[JsonProperty("address3", NullValueHandling = NullValueHandling.Ignore)]
		public string Address3 { get; set; }

		[JsonProperty("address4", NullValueHandling = NullValueHandling.Ignore)]
		public string Address4 { get; set; }


		[JsonProperty("phone", NullValueHandling = NullValueHandling.Ignore)]
		public string Phone { get; set; }


		[JsonProperty("stateOrRegion", NullValueHandling = NullValueHandling.Ignore)]
		public string StateOrRegion { get; set; }

		[JsonProperty("businessName", NullValueHandling = NullValueHandling.Ignore)]
		public string BusinessName { get; set; }

		[JsonProperty("city")]
		public string City { get; set; }

		[JsonProperty("postCode")]
		public string PostCode { get; set; }

		/// <summary>
		/// Enumeration value. Should be set to either delivery or collection.
		/// </summary>
		[JsonProperty("fulfilmentType")]
		public FulfilmentType? FulfilmentType { get; set; }

		/// <summary>
		/// Meaningful name or convention for identifying a collection point.
		/// </summary>
		[JsonProperty("locationCode", NullValueHandling = NullValueHandling.Ignore)]
		public string LocationCode { get; set; }
	}
}

#region Assembly PartnerCommunicator.Abstractions, Version=8.0.2.0, Culture=neutral, PublicKeyToken=null
// C:\Users\EXMA1460\.nuget\packages\ald.omega.partnercommunicator.abstractions.2.2\8.0.2\lib\net8.0\PartnerCommunicator.Abstractions.dll
// Decompiled with ICSharpCode.Decompiler 8.1.1.7464
#endregion

using System;
using System.Collections.Generic;
using Newtonsoft.Json;

namespace PartnerCommunicator.Abstractions.Models;

//
// Summary:
//     Order information
public class Order
{
    //
    // Summary:
    //     Cosmos Id
    [JsonProperty("id")]
    public string Id { get; set; }

    //
    // Summary:
    //     Id of the campaign in the country
    [JsonProperty("campaignId")]
    public string CampaignId { get; set; }

    //
    // Summary:
    //     Quantity ordered
    [JsonProperty("quantityOrdered")]
    public int QuantityOrdered { get; set; }

    //
    // Summary:
    //     Pricing selected
    [JsonProperty("pricing")]
    public Pricing Pricing { get; set; }

    //
    // Summary:
    //     Customer information
    [JsonProperty("customerInfo")]
    public CustomerInformation CustomerInfo { get; set; }

    //
    // Summary:
    //     List of custom attributes
    [JsonProperty("customAttributes")]
    public List<CustomAttribute> CustomAttributes { get; set; }

    //
    // Summary:
    //     Id of the order in the partner
    [JsonProperty("marketplaceOrderId")]
    public string MarketplaceOrderId { get; set; }

    //
    // Summary:
    //     PartnerId
    [JsonProperty("marketplaceId")]
    public string MarketplaceId { get; set; }

    //
    // Summary:
    //     Current status
    [JsonProperty("orderStatus")]
    public string OrderStatus { get; set; }

    //
    // Summary:
    //     Date of the last modification
    [JsonProperty("lastUpdateDate")]
    public DateTime LastUpdateDate { get; set; }

    //
    // Summary:
    //     CountrySource related with the campaign. Required to find the new orders.
    [JsonProperty("countrySource")]
    public string CountrySource { get; set; }

    //
    // Summary:
    //     Country contract process URL.
    [JsonProperty("countryURI")]
    public string CountryURI { get; set; }

    //
    // Summary:
    //     ContractId
    public string ContractId { get; set; }

    //
    // Summary:
    //     Car number plate
    public string NumberPlate { get; set; }

    //
    // Summary:
    //     Delivered Date when the insurance will start
    public string DeliveredDate { get; set; }

    //
    // Summary:
    //     Insurance reference number
    public string InsuranceReference { get; set; }

    //
    // Summary:
    //     Iban
    public string IBAN { get; set; }

    //
    // Summary:
    //     It indicates whether or not the order is synchronous
    public bool? Sync { get; set; }

    //
    // Summary:
    //     Reservation internal id
    public int? ReservationId { get; set; }

    //
    // Summary:
    //     From json Order
    //
    // Parameters:
    //   json:
    public static Order FromJson(string json)
    {
        return JsonConvert.DeserializeObject<Order>(json, Converter.Settings);
    }
}
#if false // Decompilation log
'346' items in cache
------------------
Resolve: 'System.Runtime, Version=8.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'
Found single assembly: 'System.Runtime, Version=8.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'
Load from: 'C:\Program Files\dotnet\packs\Microsoft.NETCore.App.Ref\8.0.8\ref\net8.0\System.Runtime.dll'
------------------
Resolve: 'System.Net.Http, Version=8.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'
Found single assembly: 'System.Net.Http, Version=8.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'
Load from: 'C:\Program Files\dotnet\packs\Microsoft.NETCore.App.Ref\8.0.8\ref\net8.0\System.Net.Http.dll'
------------------
Resolve: 'System.Security.Cryptography, Version=8.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'
Found single assembly: 'System.Security.Cryptography, Version=8.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'
Load from: 'C:\Program Files\dotnet\packs\Microsoft.NETCore.App.Ref\8.0.8\ref\net8.0\System.Security.Cryptography.dll'
------------------
Resolve: 'System.Net.Primitives, Version=8.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'
Found single assembly: 'System.Net.Primitives, Version=8.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'
Load from: 'C:\Program Files\dotnet\packs\Microsoft.NETCore.App.Ref\8.0.8\ref\net8.0\System.Net.Primitives.dll'
------------------
Resolve: 'Azure.Identity, Version=1.10.4.0, Culture=neutral, PublicKeyToken=92742159e12e44c8'
Found single assembly: 'Azure.Identity, Version=1.10.4.0, Culture=neutral, PublicKeyToken=92742159e12e44c8'
Load from: 'C:\Users\EXMA1460\.nuget\packages\azure.identity\1.10.4\lib\netstandard2.0\Azure.Identity.dll'
------------------
Resolve: 'Azure.Security.KeyVault.Secrets, Version=4.6.0.0, Culture=neutral, PublicKeyToken=92742159e12e44c8'
Found single assembly: 'Azure.Security.KeyVault.Secrets, Version=4.6.0.0, Culture=neutral, PublicKeyToken=92742159e12e44c8'
Load from: 'C:\Users\EXMA1460\.nuget\packages\azure.security.keyvault.secrets\4.6.0\lib\netstandard2.0\Azure.Security.KeyVault.Secrets.dll'
------------------
Resolve: 'Azure.Core, Version=1.37.0.0, Culture=neutral, PublicKeyToken=92742159e12e44c8'
Found single assembly: 'Azure.Core, Version=1.37.0.0, Culture=neutral, PublicKeyToken=92742159e12e44c8'
Load from: 'C:\Users\EXMA1460\.nuget\packages\azure.core\1.37.0\lib\net6.0\Azure.Core.dll'
------------------
Resolve: 'Ald.Omega.Business, Version=8.0.1.0, Culture=neutral, PublicKeyToken=null'
Found single assembly: 'Ald.Omega.Business, Version=8.2.0.0, Culture=neutral, PublicKeyToken=null'
WARN: Version mismatch. Expected: '8.0.1.0', Got: '8.2.0.0'
Load from: 'C:\Users\EXMA1460\.nuget\packages\ald.omega.business\8.2.0-preview.25127.3\lib\net8.0\Ald.Omega.Business.dll'
------------------
Resolve: 'System.Collections, Version=8.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'
Found single assembly: 'System.Collections, Version=8.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'
Load from: 'C:\Program Files\dotnet\packs\Microsoft.NETCore.App.Ref\8.0.8\ref\net8.0\System.Collections.dll'
------------------
Resolve: 'Newtonsoft.Json, Version=13.0.0.0, Culture=neutral, PublicKeyToken=30ad4fe6b2a6aeed'
Found single assembly: 'Newtonsoft.Json, Version=13.0.0.0, Culture=neutral, PublicKeyToken=30ad4fe6b2a6aeed'
Load from: 'C:\Users\EXMA1460\.nuget\packages\newtonsoft.json\13.0.3\lib\net6.0\Newtonsoft.Json.dll'
------------------
Resolve: 'System.Runtime.Serialization.Primitives, Version=8.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'
Found single assembly: 'System.Runtime.Serialization.Primitives, Version=8.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'
Load from: 'C:\Program Files\dotnet\packs\Microsoft.NETCore.App.Ref\8.0.8\ref\net8.0\System.Runtime.Serialization.Primitives.dll'
------------------
Resolve: 'System.ComponentModel.Annotations, Version=8.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'
Found single assembly: 'System.ComponentModel.Annotations, Version=8.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'
Load from: 'C:\Program Files\dotnet\packs\Microsoft.NETCore.App.Ref\8.0.8\ref\net8.0\System.ComponentModel.Annotations.dll'
------------------
Resolve: 'System.Linq.Expressions, Version=8.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'
Found single assembly: 'System.Linq.Expressions, Version=8.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'
Load from: 'C:\Program Files\dotnet\packs\Microsoft.NETCore.App.Ref\8.0.8\ref\net8.0\System.Linq.Expressions.dll'
------------------
Resolve: 'System.Collections.NonGeneric, Version=8.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'
Found single assembly: 'System.Collections.NonGeneric, Version=8.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'
Load from: 'C:\Program Files\dotnet\packs\Microsoft.NETCore.App.Ref\8.0.8\ref\net8.0\System.Collections.NonGeneric.dll'
------------------
Resolve: 'System.Threading, Version=8.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'
Found single assembly: 'System.Threading, Version=8.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'
Load from: 'C:\Program Files\dotnet\packs\Microsoft.NETCore.App.Ref\8.0.8\ref\net8.0\System.Threading.dll'
------------------
Resolve: 'System.Linq, Version=8.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'
Found single assembly: 'System.Linq, Version=8.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'
Load from: 'C:\Program Files\dotnet\packs\Microsoft.NETCore.App.Ref\8.0.8\ref\net8.0\System.Linq.dll'
------------------
Resolve: 'System.Runtime.InteropServices, Version=8.0.0.0, Culture=neutral, PublicKeyToken=null'
Found single assembly: 'System.Runtime.InteropServices, Version=8.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'
Load from: 'C:\Program Files\dotnet\packs\Microsoft.NETCore.App.Ref\8.0.8\ref\net8.0\System.Runtime.InteropServices.dll'
------------------
Resolve: 'System.Runtime.CompilerServices.Unsafe, Version=8.0.0.0, Culture=neutral, PublicKeyToken=null'
Found single assembly: 'System.Runtime.CompilerServices.Unsafe, Version=8.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'
Load from: 'C:\Program Files\dotnet\packs\Microsoft.NETCore.App.Ref\8.0.8\ref\net8.0\System.Runtime.CompilerServices.Unsafe.dll'
#endif
