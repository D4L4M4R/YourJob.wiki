Tengo esto en el service:

        public async Task UpdateMarketplaceDelegation(MarketplaceDelegationUpdateCommand updateCommand)
        {
            try
            {
                List<CarMarketplaceFieldTypeRestrictionSQL> restrictions = null;

                if (updateCommand.Restrictions != null && updateCommand.Restrictions.Any())
                    restrictions = updateCommand.Restrictions.Select(x => new CarMarketplaceFieldTypeRestrictionSQL(new Ald.Omega.Dispatcher.Domain.Enums.FieldTypeRestrictionEnum(x.Name, x.Code), x.Required)).ToList();

                await _marketplaceDelegationRepository.UpdateMarketplaceDelegation(updateCommand.CarMarketplaceId, updateCommand.MarketplaceDelegationId, new MarketplaceDelegationSQL(updateCommand.Name, updateCommand.ApiUrl, updateCommand.MarketplaceId, updateCommand.LogoUrl, updateCommand.RecomendedBrowseNodes, restrictions));
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog("", LogCodes.Error, errorDescription: $"Error Delete MarketplaceDelegation {updateCommand.MarketplaceDelegationId}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
        }

Esto en el repository:

        public async Task UpdateMarketplaceDelegation(int carMarketplaceId, int marketplaceDelegationId, MarketplaceDelegationSQL marketplaceDelegation)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                var marketplaceDelegationToUpdate = await _dbContext.MarketplaceDelegations.SingleAsync(t => t.CarMarketplace.Id == carMarketplaceId && t.Id == marketplaceDelegationId);
                marketplaceDelegationToUpdate.UpdateProperties(marketplaceDelegation.ApiUrl, marketplaceDelegation.Name, marketplaceDelegation.MarketplaceId, marketplaceDelegation.RecomendedBrowseNodes, marketplaceDelegation.LogoUrl);
                marketplaceDelegationToUpdate.SetCarMarketplaceFieldTypeRestrictions(marketplaceDelegation.CarMarketplaceFieldTypeRestrictions);

                await _dbContext.SaveChangesAsync();
            }
        }

Y esto en la entidad de dominio:

    public class MarketplaceDelegationSQL : BaseEntitySQL, IEncryptationOnlyDecrypt
    {
        internal MarketplaceDelegationSQL()
        {

        }

        public MarketplaceDelegationSQL(string name, string apiUrl, string marketplaceId, string logoUrl, string recomendedBrowseNodes = null, List<CarMarketplaceFieldTypeRestrictionSQL> carMarketplaceFieldTypeRestriction = null) : this()
        {
            Name = name;
            ApiUrl = apiUrl;
            LogoUrl = logoUrl;
            RecomendedBrowseNodes = recomendedBrowseNodes;
            MarketplaceId = marketplaceId;
            CarMarketplaceFieldTypeRestrictions = carMarketplaceFieldTypeRestriction ?? new();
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

        public virtual List<CarMarketplaceFieldTypeRestrictionSQL> CarMarketplaceFieldTypeRestrictions { get; set; }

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

        public void SetCarMarketplaceFieldTypeRestrictions(IEnumerable<CarMarketplaceFieldTypeRestrictionSQL> fieldTypeRestrictions)
        {
            //if (!(fieldTypeRestrictions?.Any() ?? false))
            //    throw new ArgumentNullException(nameof(fieldTypeRestrictions));

            if (!(fieldTypeRestrictions?.Any() ?? false))
            {
                CarMarketplaceFieldTypeRestrictions.Clear();
                return;
            }

            if (fieldTypeRestrictions.Select(r => r.FieldTypeRestriction).Distinct().Count() != fieldTypeRestrictions.Count())
                throw new InvalidOperationException($"Duplicate Restrictions found in the marketplace {MarketplaceId}.");

            // first create instances to avoid partial state update
            var instances = fieldTypeRestrictions.Select(t => new CarMarketplaceFieldTypeRestrictionSQL(t.FieldTypeRestriction, t.Required)).ToList();

            // update collection
            CarMarketplaceFieldTypeRestrictions.Clear();
            CarMarketplaceFieldTypeRestrictions.AddRange(instances);
        }

        public void AddFieldTypeRestriction(CarMarketplaceFieldTypeRestrictionSQL fieldTypeRestriction)
        {
            if (fieldTypeRestriction == null)
                throw new ArgumentNullException(nameof(fieldTypeRestriction));

            if (CarMarketplaceFieldTypeRestrictions.Any(x => x.FieldTypeRestriction == fieldTypeRestriction.FieldTypeRestriction))
                throw new InvalidOperationException($"There restriction with name '{fieldTypeRestriction.FieldTypeRestriction}' already exists for the marketplace {MarketplaceId}.");

            var restriction = new CarMarketplaceFieldTypeRestrictionSQL(fieldTypeRestriction.FieldTypeRestriction, fieldTypeRestriction.Required);
            CarMarketplaceFieldTypeRestrictions.Add(restriction);
        }
    }