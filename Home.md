using System;
using System.Diagnostics.CodeAnalysis;

namespace Ald.Omega.Dispatcher.Domain
{
    /// <summary>
    /// View of Reporting
    /// </summary>
    [ExcludeFromCodeCoverage]
    public class ViewReporting
	{
		/// <summary>
		/// Name of campaign
		/// </summary>
		public string CampaignName { get; set; }
		/// <summary>
		/// Omega Campaign Id
		/// </summary>
		public string OmegaCampaignId { get; set; }
		/// <summary>
		/// Status of the campaign
		/// </summary>
		public string Status { get; set; }
		/// <summary>
		/// Country Id 
		/// </summary>
		public string CampaignCountryId { get; set; }
		/// <summary>
		/// Campaign Launch date
		/// </summary>
		public DateTime LaunchDate { get; set; }
		/// <summary>
		/// Campaign Due date
		/// </summary>
		public DateTime DueDate { get; set; }
		/// <summary>
		/// Engine Type
		/// </summary>
		public string EngineType { get; set; }
		/// <summary>
		/// Configuration
		/// </summary>
		public string Configuration { get; set; }
		/// <summary>
		/// ColorName
		/// </summary>
		public string ColorName { get; set; }
		/// <summary>
		/// InteriorColorName
		/// </summary>
		public string InteriorColorName { get; set; }
		/// <summary>
		/// ModelYear
		/// </summary>
		public int ModelYear { get; set; }
		/// <summary>
		/// BrandName
		/// </summary>
		public string BrandName { get; set; }
		/// <summary>
		/// ModelName
		/// </summary>
		public string ModelName { get; set; }
		/// <summary>
		/// BodyStyle
		/// </summary>
		public string BodyStyle { get; set; }
		/// <summary>
		/// SKU of the Parent
		/// </summary>
		public string SKUParent { get; set; }
		/// <summary>
		/// DriveSystem
		/// </summary>
		public string DriveSystem { get; set; }
		/// <summary>
		/// EngineDisplacement
		/// </summary>
		public decimal EngineDisplacement { get; set; }
		/// <summary>
		/// FuelType
		/// </summary>
		public string FuelType { get; set; }
		/// <summary>
		/// MaximumHorsepower
		/// </summary>
		public decimal MaximumHorsepower { get; set; }
		/// <summary>
		/// MaximumOutputPower
		/// </summary>
		public string MaximumOutputPower { get; set; }
		/// <summary>
		/// ModelYearRange
		/// </summary>
		public string ModelYearRange { get; set; }
		/// <summary>
		/// TransmissionType
		/// </summary>
		public string TransmissionType { get; set; }
		/// <summary>
		/// AmazonItemOrderId
		/// </summary>
		public string AmazonItemOrderId { get; set; }
		/// <summary>
		/// Country URI for the order
		/// </summary>
		public string CountryURI { get; set; }
		/// <summary>
		/// OrderStatus
		/// </summary>
		public string OrderStatus { get; set; }
		/// <summary>
		/// Locale
		/// </summary>
		public string Locale { get; set; }
		/// <summary>
		/// DownPayment
		/// </summary>
		public double? DownPayment { get; set; }
		/// <summary>
		/// MonthFee
		/// </summary>
		public double? MonthFee { get; set; }
		/// <summary>
		/// PricingId
		/// </summary>
		public string PricingId { get; set; }
		/// <summary>
		/// TermInMonths
		/// </summary>
		public int TermInMonths { get; set; }
		/// <summary>
		/// YearKms
		/// </summary>
		public int YearKms { get; set; }
		/// <summary>
		/// Quantity
		/// </summary>
		public int Quantity { get; set; }
		/// <summary>
		/// GuidIdentification
		/// </summary>
		public string GuidIdentification { get; set; }
		/// <summary>
		/// OmegaOrderId
		/// </summary>
		public string OmegaOrderId { get; set; }
		/// <summary>
		/// ContractId
		/// </summary>
		public string ContractId { get; set; }
		/// <summary>
		/// Title
		/// </summary>
		public string Title { get; set; }
		/// <summary>
		/// OptionValue
		/// </summary>
		public string OptionValue { get; set; }
		/// <summary>
		/// PriceDeltaValue
		/// </summary>
		public double? PriceDeltaValue { get; set; }
		/// <summary>
		/// AmazonBillingAgreementId
		/// </summary>
		public string AmazonBillingAgreementId { get; set; }
		/// <summary>
		/// CancelationReason
		/// </summary>
		public string CancelationReason { get; set; }
		/// <summary>
		/// EstimatedDeliveryDate
		/// </summary>
		public DateTime? EstimatedDeliveryDate { get; set; }
		/// <summary>
		/// ReturnReason
		/// </summary>
		public string ReturnReason { get; set; }
		/// <summary>
		/// ContractEarlyTerminationDate
		/// </summary>
		public DateTime? ContractEarlyTerminationDate { get; set; }
		/// <summary>
		/// ContractAgreedEndDate
		/// </summary>
		public string ContractAgreedEndDate { get; set; }
		/// <summary>
		/// AmazonBillingAgreementRetries
		/// </summary>
		public int AmazonBillingAgreementRetries { get; set; }
		/// <summary>
		/// AmazonBillingAgreementReasonCode
		/// </summary>
		public string AmazonBillingAgreementReasonCode { get; set; }
		/// <summary>
		/// AmazonBillingAgreementState
		/// </summary>
		public string AmazonBillingAgreementState { get; set; }
		/// <summary>
		/// ContractStatus
		/// </summary>
		public string ContractStatus { get; set; }
		/// <summary>
		/// DamageConditions
		/// </summary>
		public string DamageConditions { get; set; }
		/// <summary>
		/// KMRunatReturnRequestDay
		/// </summary>
		public string KMRunatReturnRequestDay { get; set; }
		/// <summary>
		/// KMatDelivery
		/// </summary>
		public string KMatDelivery { get; set; }
		/// <summary>
		/// ReturnOutcome
		/// </summary>
		public string ReturnOutcome { get; set; }
		/// <summary>
		/// ReturnOutcomeDay
		/// </summary>
		public DateTime? ReturnOutcomeDay { get; set; }
		/// <summary>
		/// AmazonOrderId
		/// </summary>
		public string AmazonOrderId { get; set; }
		/// <summary>
		/// OrderHeaderStatus
		/// </summary>
		public string OrderHeaderStatus { get; set; }
		/// <summary>
		/// LastUpdateDate
		/// </summary>
		public DateTime LastUpdateDate { get; set; }
		/// <summary>
		/// PurchaseDate
		/// </summary>
		public DateTime PurchaseDate { get; set; }
		/// <summary>
		/// IsPrime
		/// </summary>
		public bool IsPrime { get; set; }
		/// <summary>
		/// NumberOfOrderItems
		/// </summary>
		public int NumberOfOrderItems { get; set; }
		/// <summary>
		/// OrderTotal
		/// </summary>
		public double? OrderTotal { get; set; }
		/// <summary>
		/// LastUpdateOmega
		/// </summary>
		public DateTime? LastUpdateOmega { get; set; }
		/// <summary>
		/// PreviousOrderStatus
		/// </summary>
		public string PreviousOrderStatus { get; set; }
    }
}
