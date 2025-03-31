Tengo estos command y validators:

    public class MarketplaceDelegationUpdateCommandValidator : MarketplaceDelegationBaseCommandValidator<MarketplaceDelegationUpdateCommand>, IValidator<MarketplaceDelegationUpdateCommand>
	{
		public MarketplaceDelegationUpdateCommandValidator()
		{
			RuleFor(c => c.MarketplaceDelegationId)
				.NotEmpty()
				.NotNull()
				.WithErrorCode("MarketplaceDelegationId")
				.WithMessage("MarketplaceDelegationId mandatory");

        }
	}




    public class MarketplaceDelegationBaseCommandValidator <T> : AbstractValidator<T> where T : MarketplaceDelegationBaseCommand
	{
        public MarketplaceDelegationBaseCommandValidator()
		{
			RuleFor(c => c.Name)
				//.NotNull() NotEmpty => checks that the input is not null or an empty string.
				.NotEmpty()
                .WithErrorCode("Name")
				.WithMessage("Name mandatory");

			RuleFor(c => c.RecomendedBrowseNodes)
				.NotEmpty()
				.WithErrorCode("RecomendedBrowseNodes")
				.WithMessage("RecomendedBrowseNodes mandatory");

			RuleFor(c => c.ApiUrl)
				.NotEmpty()
				.WithErrorCode("ApiUrl")
				.WithMessage("ApiUrl mandatory");

			RuleFor(c => c.CarMarketplaceId)
				.NotEmpty()
				.WithErrorCode("CarMarketplaceId")
				.WithMessage("CarMarketplaceId mandatory");

			RuleFor(c => c.LogoUrl)
				.NotEmpty()
				.WithErrorCode("LogoUrl")
				.WithMessage("LogoUrl mandatory");

		}	

	}



    public class MarketplaceDelegationUpdateCommand : MarketplaceDelegationBaseCommand
	{
        public int MarketplaceDelegationId { get; }

        public MarketplaceDelegationUpdateCommand(int carMarketplaceId, int marketplaceDelegationId, string name, string apiUrl, string marketplaceId, string recomendedBrowseNodes, string logoUrl, List<RestrictionView> restrictions) : base(carMarketplaceId, name, apiUrl, marketplaceId, recomendedBrowseNodes, logoUrl, restrictions)
        {
            MarketplaceDelegationId = marketplaceDelegationId;
		}      
    }  




    public abstract class MarketplaceDelegationBaseCommand : CommandEncryptedBase
	{
		public int CarMarketplaceId { get; }
        public string Name { get; }
        public string ApiUrl { get; }
        public string LogoUrl { get; }
        public string MarketplaceId { get; internal set; }
        public string RecomendedBrowseNodes { get; }
        public List<RestrictionView> Restrictions { get; set; }

        /// <summary>
        /// Const
        /// </summary>
        /// <param name="carMarketplaceId"></param>
        /// <param name="marketplaceDelegationId">Update Parameter</param>
        /// <param name="name"></param>
        /// <param name="apiUrl"></param>
        /// <param name="marketplaceId"></param>
        /// <param name="recomendedBrowseNodes"></param>
        public MarketplaceDelegationBaseCommand(int carMarketplaceId, string name, string apiUrl, string marketplaceId, string recomendedBrowseNodes, string logoUrl, List<RestrictionView> restrictions)
		{
            CarMarketplaceId = carMarketplaceId;
            Name = name;
            ApiUrl = apiUrl;
            LogoUrl = logoUrl;
            RecomendedBrowseNodes = recomendedBrowseNodes;
            MarketplaceId = marketplaceId;
            Restrictions = restrictions;

            Encrypt();
		}

		public void Encrypt()
        {
            EncryptValues(nameof(MarketplaceId));

		}
	}


namespace Ald.Omega.Dispatcher.Domain.Views
{
    public class RestrictionView
    {
        public int Code { get; set; }
        public string Name { get; set; }
    }
}


Cómo puedo añadir en el MarketplaceDelegationBaseCommandValidator que compruebe si Restrictions tiene valores duplicados?