using System;
using System.Diagnostics.CodeAnalysis;

namespace Ald.Omega.Dispatcher.Domain
{
    /// <summary>
    /// Amazon Marketplace Settlemets Report View SQL
    /// </summary>
    [ExcludeFromCodeCoverage]
    public class AmzMKSettlemetsReportViewSQL
    {
        /// <summary>
        /// Id of the country delegation
        /// </summary>
        public int CountryDelegationId { get; set; }

        /// <summary>
        /// Id of the settlement in Amazon
        /// </summary>
        public string SettlementId { get; set; }

        /// <summary>
        /// First date in the report
        /// </summary>
        public DateTime SettlementStartDate { get; set; }

        /// <summary>
        /// Last day in the report
        /// </summary>
        public DateTime SettlementEndDate { get; set; }

        /// <summary>
        /// Date of deposit
        /// </summary>
        public DateTime DepositDate { get; set; }

        /// <summary>
        /// Total amount deposited
        /// </summary>
        public float? TotalAmount { get; set; }

        /// <summary>
        /// Type of the transaction
        /// </summary>
        public string TransactionType { get; set; }

        /// <summary>
        /// Id of the order in Amazon
        /// </summary>
        public string OrderId { get; set; }

        /// <summary>
        /// Day when the transaction was posted
        /// </summary>
        public DateTime PostedDate { get; set; }

        /// <summary>
        /// Quantity that has been purchased
        /// </summary>
        public int QuantityPurchased { get; set; }

        /// <summary>
        /// Type of the price
        /// </summary>
        public string PriceType { get; set; }

        /// <summary>
        /// Amount of the price type
        /// </summary>
        public float? PriceAmount { get; set; }

        /// <summary>
        /// Type of the related fee
        /// </summary>
        public string ItemRelatedFeeType { get; set; }

        /// <summary>
        /// Amount of the related fee
        /// </summary>
        public float? ItemRelatedFeeAmount { get; set; }

        /// <summary>
        /// Amount of other types
        /// </summary>
        public float? OtherAmount { get; set; }
    }
}