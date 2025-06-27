Mentira. Esto es lo que le estoy enviando a la api:

{
    "availableFinanceModes": [
        "sale"
    ],
    "salePrices": [
        [
            {
                "pricingId": "77778",
                "price": 99998,
                "priceExcludingTaxes": 8887,
                "type": "b2b"
            }
        ]
    ]
}

y esta es la clase donde lo tiene que mapear:

using Ald.OmegaAdmin.Business.Model;
using DocumentFormat.OpenXml.Office2010.ExcelAc;
using Omega.Business.Models.Campaign;
using System.Collections.Generic;

namespace Plasma2API.Models
{
    /// <summary>
    /// Campaign PIM prices model
    /// </summary>
    public class MarketplacePricesModel
    {
        /// <summary>
        /// loan, sale, lease
        /// </summary>
        public List<string> AvailableFinanceModes { get; set; }
        /// <summary>
        /// Loan prices list
        /// </summary>
        public List<LoanPriceModel> LoanPrices { get; set; }
        /// <summary>
        /// Sale prices list
        /// </summary>
        public List<SalePriceModel> SalePrices { get; set; }
        /// <summary>
        /// Lease prices list
        /// </summary>
        public List<PricingCampaignModel> Pricings { get; set; }
    }
}



public class SalePriceModel : IEquatable<SalePriceModel>
{
    public string PricingId { get; set; }

    public double? Price { get; set; }

    public double? PriceExcludingTaxes { get; set; }

    public string Type { get; set; }

    public override bool Equals(object obj)
    {
        SalePriceModel salePriceModel = obj as SalePriceModel;
        if (salePriceModel == null)
        {
            return false;
        }

        if (PricingId == salePriceModel.PricingId && Price == salePriceModel.Price && PriceExcludingTaxes == salePriceModel.PriceExcludingTaxes)
        {
            return Type == salePriceModel.Type;
        }

        return false;
    }

    public bool Equals([AllowNull] SalePriceModel other)
    {
        if ((object)other == null)
        {
            return false;
        }

        if ((object)this == other)
        {
            return true;
        }

        return EqualProperties(this, other);
    }

    private static bool EqualProperties(SalePriceModel x, SalePriceModel y)
    {
        if (x.PricingId != y.PricingId || x.Price != y.Price || x.PriceExcludingTaxes != y.PriceExcludingTaxes || x.Type != y.Type)
        {
            return false;
        }

        return true;
    }

    public override int GetHashCode()
    {
        return HashCode.Combine(PricingId, Price, Type);
    }

    public static bool operator ==(SalePriceModel left, SalePriceModel right)
    {
        return EqualityComparer<SalePriceModel>.Default.Equals(left, right);
    }

    public static bool operator !=(SalePriceModel left, SalePriceModel right)
    {
        return !(left == right);
    }
}