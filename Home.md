Vale, por si acaso te paso esta que tenemos:

using Ald.Omega.Dispatcher.Domain;
using System.Diagnostics.CodeAnalysis;

namespace RepositorySQLServerTest.Factory
{
    [ExcludeFromCodeCoverage]
	public static class OwnerFactory
	{
		public static OwnerSQL NewOwner(int id)
		{
			return new OwnerSQL() { Id = id, CountryCode = "ES", Locale = "es-ES", Name = "SPAIN", Tenant = "ES", Subscription = "ES" };
		}
	}
}

Y como el objeto que voy a necesitar crear es CarMarketplaceSQL, te lo paso también:

using Omega.Business.Extensions;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Linq;

namespace Ald.Omega.Dispatcher.Domain
{
	/// <summary>
	/// Car marketplace table
	/// </summary>
	[ExcludeFromCodeCoverage]
	public class CarMarketplaceSQL : BaseEntitySQL
	{
		private CarMarketplaceSQL()
		{
			_marketplaceDelegations = new List<MarketplaceDelegationSQL>();
		}

		public CarMarketplaceSQL(string name, string marketplaceType):this()
		{
			Name = name;
			MarketplaceType = marketplaceType;
		}
		/// <summary>
		/// Only for the HasData use
		/// </summary>
		/// <param name="name"></param>
		/// <param name="marketplaceType"></param>
		/// <param name="id"></param>
		public CarMarketplaceSQL(string name, string marketplaceType, int id) : this()
		{
			Name = name;
			MarketplaceType = marketplaceType;
			Id = id;
		}

		public void SetMarketplaceType(string marketplaceType)
		{
			MarketplaceType = marketplaceType;
		}

		public void SetMarketplaceDelegations(IEnumerable<MarketplaceDelegationSQL> marketplaceDelegationSQL)
		{
			if (!(marketplaceDelegationSQL?.Any() ?? false))
			{
				throw new ArgumentNullException(nameof(marketplaceDelegationSQL));
			}
			// first create instances to avoid partial state update
			var instances = marketplaceDelegationSQL.Select(t => new MarketplaceDelegationSQL(t.Name, t.ApiUrl, t.MarketplaceId, t.LogoUrl, t.RecomendedBrowseNodes));

			// update collection
			_marketplaceDelegations.Clear();
			_marketplaceDelegations.AddRange(instances);
		}
		/// <summary>
		/// Add a new marketplace delegation
		/// </summary>
		/// <param name="name"></param>
		/// <param name="apiUrl"></param>
		/// <param name="marketplaceId">Encrypted value, marketplaceDelegation encrypted too</param>
		/// <param name="recomendedBrowseNodes"></param>
		/// <param name="restrictions"></param>
		/// <exception cref="InvalidOperationException">When the marketplace id already exists</exception>
		public void AddDelegation(string name, string apiUrl, string marketplaceId, string recomendedBrowseNodes, string logoUrl, List<CarMarketplaceFieldTypeRestrictionData> restrictions)
		{
            if (string.IsNullOrWhiteSpace(name))
            {
                throw new ArgumentException($"'{nameof(name)}' cannot be null or whitespace.", nameof(name));
            }

            if (string.IsNullOrWhiteSpace(apiUrl))
            {
                throw new ArgumentException($"'{nameof(apiUrl)}' cannot be null or whitespace.", nameof(apiUrl));
            }

            if (string.IsNullOrWhiteSpace(logoUrl))
            {
                throw new ArgumentException($"'{nameof(logoUrl)}' cannot be null or whitespace.", nameof(logoUrl));
            }

            if (_marketplaceDelegations.Any(p => p.MarketplaceId == marketplaceId))
            {
                throw new InvalidOperationException($"There is an existing marketplace delegation with that id {Encrypter.Decrytp(marketplaceId)}");
            }
            // first create instances to avoid partial state update
            var instance = new MarketplaceDelegationSQL(name, apiUrl, marketplaceId, logoUrl, recomendedBrowseNodes);

			instance.SetCarMarketplaceFieldTypeRestrictions(restrictions);

			// update collection
			_marketplaceDelegations.Add(instance);
		}
		public void DeleteDelegation(MarketplaceDelegationSQL marketplaceDelegationSQL)
		{
			if (marketplaceDelegationSQL is null)
			{
				throw new ArgumentNullException(nameof(marketplaceDelegationSQL));
			}

			// first create instances to avoid partial state update
			var instance = _marketplaceDelegations.Single(p => p.Id == marketplaceDelegationSQL.Id);

			// update collection
			_marketplaceDelegations.Remove(instance);
		}

        public object Decrypt()
        {
			if (MarketplaceDelegations?.Any() ?? false)
			{
				foreach (var md in MarketplaceDelegations)
					md.Decrypt();
			}
			return this;
		}

        /// <summary>
        /// Name of the marketplace
        /// </summary>		
        public string Name { get; private set; }

		private readonly List<MarketplaceDelegationSQL> _marketplaceDelegations;

		/// <summary>
		/// List of Marketplace Delegations FK
		/// </summary>
		public virtual IReadOnlyCollection<MarketplaceDelegationSQL> MarketplaceDelegations => _marketplaceDelegations;


		/// <summary>
		/// Marketplace Type
		/// </summary>        
		public string MarketplaceType { get; private set; }
    }
}


public class MarketplaceDelegationSQL : BaseEntitySQL, IEncryptationOnlyDecrypt
{
    internal MarketplaceDelegationSQL()
    {

    }

    public MarketplaceDelegationSQL(string name, string apiUrl, string marketplaceId, string logoUrl, string recomendedBrowseNodes = null) : this()
    {
        Name = name;
        ApiUrl = apiUrl;
        LogoUrl = logoUrl;
        RecomendedBrowseNodes = recomendedBrowseNodes;
        MarketplaceId = marketplaceId;
        CarMarketplaceFieldTypeRestrictions = new List<CarMarketplaceFieldTypeRestrictionSQL>();
    }

    /// <summary>
    /// Name of the delegation
    /// </summary>		
    public string Name { get; private set; }
    /// <summary>
    /// Api URL used to connect to the delegation
    /// </summary>		
    public string ApiUrl { get; private set; }
    /// <summary>
    /// Logo URL used to show the image
    /// </summary>		
    public string LogoUrl { get; private set; }
    /// <summary>
    /// Used to connect to AMZ
    /// </summary>        
    public string RecomendedBrowseNodes { get; private set; }
    /// <summary>
    /// List of country delegations asociated to Marketplace delegations FK
    /// </summary>
    public virtual List<CountryDelegationSQL> CountryDelegation { get; set; }

    public virtual ICollection<CarMarketplaceFieldTypeRestrictionSQL> CarMarketplaceFieldTypeRestrictions { get; private set; }

    /// <summary>
    /// Marketplace type
    /// </summary>
    [NotMapped]
    public string MarketplaceTypeComputed
    {
        get
        {
            return CarMarketplace?.MarketplaceType;
        }
    }

    /// <summary>
	/// MarketplaceId. Unique value for each marketplace delegation
	/// </summary>		
    public string MarketplaceId { get; internal set; }



    /// <summary>
    /// CarMarketplaceSQL FK
    /// </summary>
    public virtual CarMarketplaceSQL CarMarketplace { get; set; }

    public void UpdateProperties(string apiUrl, string name, string marketplaceId, string recomendedBrowseNodes, string logoUrl)
    {
        Name = name;
        ApiUrl = apiUrl;
        LogoUrl = logoUrl;
        RecomendedBrowseNodes = recomendedBrowseNodes;
        MarketplaceId = marketplaceId;
    }
    private bool _decrypted;
    public bool Decrypted => _decrypted;
    public object Decrypt()
    {
        if (!_decrypted)
        {
            MarketplaceId = Encrypter.Decrytp(MarketplaceId);
            _decrypted = true;
        }
        return this;
    }

    public void SetCarMarketplaceFieldTypeRestrictions(IEnumerable<CarMarketplaceFieldTypeRestrictionData> fieldTypeRestrictions)
    {
        ////first create instances to avoid partial state update
        //var instances = fieldTypeRestrictions?
        //    .Select(t => new CarMarketplaceFieldTypeRestrictionSQL(this, t.FieldTypeRestriction, t.Required)).ToList();

        ////update collection
        //CarMarketplaceFieldTypeRestrictions.Clear();

        //instances?.ForEach(i => AddFieldTypeRestriction(i.FieldTypeRestriction, i.Required));

        //Current data
        if (CarMarketplaceFieldTypeRestrictions.Count > 0)
        {
            foreach (var item in fieldTypeRestrictions)
            {
                var found = CarMarketplaceFieldTypeRestrictions.SingleOrDefault(x => x.FieldTypeRestriction.Code == item.FieldTypeRestriction.Code);
                //Update
                if (found != null)
                {
                    found.Required = item.Required;
                    found.CustomAttributes = item.CustomAttributes;
                }
                //Add
                else
                    AddFieldTypeRestriction(item.FieldTypeRestriction, item.Required, item.CustomAttributes);
            }

            var notFound = CarMarketplaceFieldTypeRestrictions.Where(x => !fieldTypeRestrictions.Any(f => x.FieldTypeRestriction.Code == f.FieldTypeRestriction.Code)).ToList();

            if (notFound?.Count > 0)
            {
                //Remove
                notFound.ForEach(r => CarMarketplaceFieldTypeRestrictions.Remove(r));
            }
        }
        else
        {
            fieldTypeRestrictions?.ToList()?.ForEach(i => AddFieldTypeRestriction(i.FieldTypeRestriction, i.Required, i.CustomAttributes));
        }

    }

    internal void AddFieldTypeRestriction(FieldTypeRestrictionEnum restrictionEnumValue, bool required, string customAttributes = "")
    {
        ArgumentNullException.ThrowIfNull(restrictionEnumValue);

        if (CarMarketplaceFieldTypeRestrictions != null && CarMarketplaceFieldTypeRestrictions.Any(x => x.FieldTypeRestriction == restrictionEnumValue))
            throw new InvalidOperationException($"There restriction with name '{restrictionEnumValue}' already exists for the marketplace {MarketplaceId}.");

        var restriction = new CarMarketplaceFieldTypeRestrictionSQL(this, restrictionEnumValue, required, customAttributes);
        CarMarketplaceFieldTypeRestrictions.Add(restriction);
    }
}