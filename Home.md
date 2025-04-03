En SQL tengo las tablas MarketplaceDelegation, CarMarketplaceFieldTypeRestriction y FieldTypeRestriction

tal y como se muestra en la primera imagen

![image](https://github.com/user-attachments/assets/18b4f776-2558-439f-8e8c-0bdee2bcf8a1)

En el OnModelCreating tengo esto:

modelBuilder.ApplyConfiguration(new CarMarketplaceEntityTypeConfiguration());
modelBuilder.ApplyConfiguration(new CarMarketplaceFieldTypeRestrictionConfiguration());

modelBuilder.Entity<FieldTypeRestrictionEnum>().HasData(
   FieldTypeRestrictionEnum.Title,
   FieldTypeRestrictionEnum.NumberOfDoors
   );

modelBuilder.Entity<FieldTypeRestrictionEnum>(x =>
{
    x.ToTable("FieldTypeRestriction").HasKey(p => p.Code);
    x.Property(p => p.Code).HasColumnName("Code");
    x.Property(r => r.Description)
        .HasColumnName("Description");
});

MarketplaceDelegationEntityTypeConfiguration tiene esto:

		class MarketplaceDelegationEntityTypeConfiguration : IEntityTypeConfiguration<MarketplaceDelegationSQL>
		{
			public void Configure(EntityTypeBuilder<MarketplaceDelegationSQL> builder)
			{
				builder.ToTable("MarketplaceDelegation");
				builder.HasKey(o => o.Id);

				builder.Property(b => b.Name).IsRequired();
				builder.Property(b => b.ApiUrl).IsRequired();					
                builder.Property(b => b.LogoUrl).IsRequired()
					.HasDefaultValue("https://www.aldautomotive.es/Portals/spain/ald_automotive_logo.png");
                builder.Property("CarMarketplaceId")
					.IsRequired()
					.HasDefaultValue(1);

				builder.Property(b => b.RecomendedBrowseNodes)
					.IsRequired()
					.HasDefaultValue("15143778031");

				builder.HasMany(b => b.CarMarketplaceFieldTypeRestrictions)
					.WithOne()
					.IsRequired()
					.HasPrincipalKey(p => p.Id)
					.OnDelete(DeleteBehavior.Cascade);

				builder.HasIndex("CarMarketplaceId")
					.HasDatabaseName("IX_MarketplaceDelegation_CarMarketplaceId");				

			}
		}

CarMarketplaceFieldTypeRestrictionConfiguration tiene esto:

        class CarMarketplaceFieldTypeRestrictionConfiguration : IEntityTypeConfiguration<CarMarketplaceFieldTypeRestrictionSQL>
        {
            public void Configure(EntityTypeBuilder<CarMarketplaceFieldTypeRestrictionSQL> builder)
            {
                builder.ToTable("CarMarketplaceFieldTypeRestriction");

                builder.Ignore(x => x.Id);

                builder.Property(b => b.Required)
                       .HasDefaultValue(true)
                       .IsRequired(true);

                builder.HasKey(x => new { x.MarketplaceDelegationId, x.FieldTypeRestrictionCode });

                builder.HasOne(x => x.FieldTypeRestriction)
                       .WithMany()
                       .HasForeignKey(c => c.FieldTypeRestrictionCode)
                       .HasPrincipalKey(p => p.Code)
                       .OnDelete(DeleteBehavior.Cascade);

                builder.HasOne<MarketplaceDelegationSQL>()
                    .WithMany(x => x.CarMarketplaceFieldTypeRestrictions)
                    .HasForeignKey(x => x.MarketplaceDelegationId)
                    .HasPrincipalKey(x => x.Id)
                    .OnDelete(DeleteBehavior.Cascade);
            }
        }

MarketplaceDelegationSQL tiene esto:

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

CarMarketplaceFieldTypeRestrictionSQL tiene esto:

    public class CarMarketplaceFieldTypeRestrictionSQL : BaseEntitySQL
    {
        public bool Required { get; internal set; }

        /// <summary>
		/// Email Type Restriction Entity FK
		/// </summary>		
		public virtual FieldTypeRestrictionEnum FieldTypeRestriction { get; set; }

        public int MarketplaceDelegationId { get; set; }

        public int FieldTypeRestrictionCode { get; set; }

        internal CarMarketplaceFieldTypeRestrictionSQL()
        {

        }
        public CarMarketplaceFieldTypeRestrictionSQL(FieldTypeRestrictionEnum fieldTypeRestriction, bool required)
        {
            FieldTypeRestriction = fieldTypeRestriction;
            Required = required;
        }
    }

FieldTypeRestrictionEnum tiene esto:

namespace Ald.Omega.Dispatcher.Domain.Enums
{
    public enum FieldTypeRestrictionValuesEnum
    {
        Title,
        NumberOfDoors
    }

    public class FieldTypeRestrictionEnum
    {
        public static FieldTypeRestrictionEnum Title = new FieldTypeRestrictionEnum(FieldTypeRestrictionValuesEnum.Title.ToString(), 1);
        public static FieldTypeRestrictionEnum NumberOfDoors = new FieldTypeRestrictionEnum(FieldTypeRestrictionValuesEnum.NumberOfDoors.ToString(), 2);

        /// <summary>
        /// Description of the entity
        /// </summary>
        public string Description { get; internal set; }
        /// <summary>
        /// Code of the entity
        /// </summary>
        public int Code { get; internal set; }

        protected FieldTypeRestrictionEnum()
        {
        }

        public FieldTypeRestrictionEnum(string description, int code) : this()
        {
            Description = description;
            Code = code;
        }

        /// <summary>
		/// To create new FieldTypeRestrictionEnum
		/// </summary>
		/// <param name="code"></param>
		/// <returns></returns>
		public static FieldTypeRestrictionEnum New(int code)
        {
            switch (code)
            {
                case 1: return Title;
                case 2: return NumberOfDoors;
                default: throw new NotImplementedException();
            }
        }

        public override string ToString()
        {
            return Description;
        }
        public override bool Equals(object obj)
        {
            if (!(obj is FieldTypeRestrictionEnum other))
                return false;

            if (ReferenceEquals(this, other))
                return true;

            if (GetRealType() != other.GetRealType())
                return false;

            if (Code == 0 || other.Code == 0)
                return false;

            return Code == other.Code;
        }

        public static bool operator ==(FieldTypeRestrictionEnum a, FieldTypeRestrictionEnum b)
        {
            if (a is null && b is null)
                return true;

            if (a is null || b is null)
                return false;

            return a.Equals(b);
        }

        public static bool operator !=(FieldTypeRestrictionEnum a, FieldTypeRestrictionEnum b)
        {
            return !(a == b);
        }

        public override int GetHashCode()
        {
            return (GetRealType().ToString() + Code).GetHashCode();
        }

        private Type GetRealType()
        {
            Type type = GetType();

            if (type.ToString().Contains("Castle.Proxies."))
                return type.BaseType;

            return type;
        }
    }
}

El método PUT del controlador tiene esto:

 /// <summary>
	/// Update a MarketplaceDelegation
	/// </summary>
	/// <param name="id"></param>		
	/// <param name="marketplaceDelegation"></param>		
	/// <returns></returns>
	[HttpPut("CarMarketplace/{id}/MarketplaceDelegations/{mkId}")]
 [Produces("application/json")]
 [ProducesResponseType(500)]
 [ProducesResponseType(400)]
 [ProducesResponseType(404)]
 [ProducesResponseType(204)]
	[Authorize(Policy = "Console")]
	public async Task<IActionResult> Put([FromRoute][Required] int? id, [FromRoute][Required] int? mkId, [FromBody] MarketplaceDelegationDetail marketplaceDelegation)
	{
		MarketplaceDelegationSQL marketplaceDelegationSQL;
		if (!ModelState.IsValid)
		{
			return BadRequest(ModelState);
		}

		try
		{
			marketplaceDelegationSQL = await _marketplaceDelegationRepository.GetMarketplaceDelegationById(id ?? 0, mkId ?? 0);
		}
		catch (Exception ex)
		{
			_plasmaLogger.WriteLog("", LogCodes.Error, errorDescription: "Error Delete MarketplaceDelegation " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
			return new StatusCodeResult(StatusCodes.Status500InternalServerError);
		}

		if (marketplaceDelegationSQL == null)
		{
			return NotFound();
		}

		var updateCommand = new MarketplaceDelegationUpdateCommand(marketplaceDelegationSQL.CarMarketplace.Id, marketplaceDelegationSQL.Id, marketplaceDelegation.Name, marketplaceDelegation.ApiUrl, marketplaceDelegation.MarketplaceId, marketplaceDelegation.RecomendedBrowseNodes, marketplaceDelegation.LogoUrl, marketplaceDelegation.Restrictions);

		AddErrorsToModelState(_validator.Validate(updateCommand));
		if (!ModelState.IsValid)
		{
			return BadRequest(ModelState);
		}

		try
		{
			await _marketplaceDelegationService.UpdateMarketplaceDelegation(updateCommand);
		}
		catch (ArgumentException ex)
		{
			_plasmaLogger.WriteLog("", LogCodes.Error, errorDescription: "Error Post MarketplaceDelegation " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
			return BadRequest("CountryId not valid");
		}
		catch (Exception ex)
		{
			_plasmaLogger.WriteLog("", LogCodes.Error, errorDescription: "Error Post MarketplaceDelegation " + ex.Message + " " + ex.InnerException?.Message);
			return new StatusCodeResult(StatusCodes.Status500InternalServerError);
		}

		return NoContent();
	}

MarketplaceDelegationDetail tiene esto:

namespace Ald.Omega.Dispatcher.Domain.Views
{
    public class MarketplaceDelegationDetail : MarketplaceDelegation
    {
        public List<RestrictionView> Restrictions { get; set; }
    }
}

MarketplaceDelegation tiene esto:

namespace Ald.OmegaAdmin.Business.Model;

[ExcludeFromCodeCoverage]
public class MarketplaceDelegation
{
    [DataMember(Name = "Id", EmitDefaultValue = false)]
    [JsonProperty(PropertyName = "Id")]
    public int? Id { get; set; }

    [DataMember(Name = "Name", EmitDefaultValue = false)]
    [JsonProperty(PropertyName = "Name")]
    public string Name { get; set; }

    [DataMember(Name = "ApiUrl", EmitDefaultValue = false)]
    [JsonProperty(PropertyName = "ApiUrl")]
    public string ApiUrl { get; set; }

    [DataMember(Name = "RecomendedBrowseNodes", EmitDefaultValue = false)]
    [JsonProperty(PropertyName = "RecomendedBrowseNodes")]
    public string RecomendedBrowseNodes { get; set; }

    [DataMember(Name = "MarketplaceId", EmitDefaultValue = false)]
    [JsonProperty(PropertyName = "MarketplaceId")]
    public string MarketplaceId { get; set; }

    [DataMember(Name = "CarMarketplaceId", EmitDefaultValue = false)]
    [JsonProperty(PropertyName = "CarMarketplaceId")]
    public int? CarMarketplaceId { get; set; }

    [DataMember(Name = "MarketplaceType", EmitDefaultValue = false)]
    [JsonProperty(PropertyName = "MarketplaceType")]
    public string MarketplaceType { get; set; }

    [DataMember(Name = "CarMarketplaceName", EmitDefaultValue = false)]
    [JsonProperty(PropertyName = "CarMarketplaceName")]
    public string CarMarketplaceName { get; set; }

    [DataMember(Name = "LogoUrl", EmitDefaultValue = false)]
    [JsonProperty(PropertyName = "LogoUrl")]
    public string LogoUrl { get; set; }

    public override string ToString()
    {
        StringBuilder stringBuilder = new StringBuilder();
        stringBuilder.Append("class MarketplaceDelegation {\n");
        stringBuilder.Append("  Id: ").Append(Id).Append("\n");
        stringBuilder.Append("  Name: ").Append(Name).Append("\n");
        stringBuilder.Append("  ApiUrl: ").Append(ApiUrl).Append("\n");
        stringBuilder.Append("  RecomendedBrowseNodes: ").Append(RecomendedBrowseNodes).Append("\n");
        stringBuilder.Append("  MarketplaceId: ").Append(MarketplaceId).Append("\n");
        stringBuilder.Append("  CarMarketplaceId: ").Append(CarMarketplaceId).Append("\n");
        stringBuilder.Append("  MarketplaceType: ").Append(MarketplaceType).Append("\n");
        stringBuilder.Append("  CarMarketplaceName: ").Append(CarMarketplaceName).Append("\n");
        stringBuilder.Append("  LogoUrl: ").Append(LogoUrl).Append("\n");
        stringBuilder.Append("}\n");
        return stringBuilder.ToString();
    }

    public string ToJson()
    {
        return JsonConvert.SerializeObject(this, Formatting.Indented);
    }
}

El repository MarketplaceDelegationRepository tiene esto:

        /// <summary>
        /// Get Marketplace Delegation by id
        /// </summary>
        /// <param name="id">CarmarketplaceId</param>
        /// <param name="mkId">MarketplaceDelegationId</param>
        /// <returns></returns>
        public async Task<MarketplaceDelegationSQL> GetMarketplaceDelegationById(int id, int mkId)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return await GetMarketplaceDelegationById_WithContext(id, mkId, _dbContext);
            }
        }

        /// <summary>
        /// Get Marketplace Delegation by id
        /// </summary>
        /// <param name="id">CarmarketplaceId</param>
        /// <param name="mkId">MarketplaceDelegationId</param>
        /// <param name="_dbContext">Context</param>
        /// <returns></returns>
        public async Task<MarketplaceDelegationSQL> GetMarketplaceDelegationById_WithContext(int id, int mkId, SQLContext _dbContext)
        {
            return await _dbContext.MarketplaceDelegations
                                        .Include(p => p.CarMarketplace)
                                        .FirstOrDefaultAsync(m => m.CarMarketplace.Id == id && m.Id == mkId);
        }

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

MarketplaceDelegationRepository tiene esto:

        /// <summary>
        /// Get Marketplace Delegation by id
        /// </summary>
        /// <param name="id">CarmarketplaceId</param>
        /// <param name="mkId">MarketplaceDelegationId</param>
        /// <param name="_dbContext">Context</param>
        /// <returns></returns>
        public MarketplaceDelegationDetail GetMarketplaceDelegationByIdQuery_WithContext(int id, int mkId, SQLContext _dbContext)
        {
            var result = (_dbContext.MarketplaceDelegations
                    .Where(m => m.CarMarketplace.Id == id && m.Id == mkId)
                    .Select(m => new MarketplaceDelegationDetail()
                    {
                        ApiUrl = m.ApiUrl,
                        CarMarketplaceId = m.CarMarketplace.Id,
                        CarMarketplaceName = m.CarMarketplace.Name,
                        MarketplaceId = m.MarketplaceId,
                        MarketplaceType = m.CarMarketplace.MarketplaceType,
                        Name = m.Name,
                        RecomendedBrowseNodes = m.RecomendedBrowseNodes,
                        Id = m.Id,
                        LogoUrl = m.LogoUrl,
                        Restrictions = m.CarMarketplaceFieldTypeRestrictions.Select(x => new RestrictionView
                        {
                            Code = x.FieldTypeRestriction.Code,
                            Name = x.FieldTypeRestriction.Description,
                            Required = x.Required,
                        }).ToList(),
                    })).AsNoTracking().FirstOrDefault();
            if (result != null)
                result.MarketplaceId = Encrypter.Decrytp(result.MarketplaceId);
            return result;
        }

        /// <summary>
        /// Get Marketplace Delegation by internal id
        /// </summary>
        /// <param name="mkId"></param>
        /// <returns></returns>
        public MarketplaceDelegationSQL GetMarketplaceDelegationByInternalId(int mkId)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return _dbContext.MarketplaceDelegations.Include(p => p.CarMarketplace).Single(m => m.Id == mkId);
            }
        }

        /// <summary>
        /// Update marketplace delegation
        /// </summary>
        /// <param name="carMarketplaceId"></param>
        /// <param name="marketplaceDelegationId"></param>
        /// <param name="marketplaceDelegation"></param>
        public async Task UpdateMarketplaceDelegation(int carMarketplaceId, int marketplaceDelegationId, MarketplaceDelegationSQL marketplaceDelegation)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                var marketplaceDelegationToUpdate = await _dbContext.MarketplaceDelegations
                    .Include(x=> x.CarMarketplaceFieldTypeRestrictions)
                    .SingleAsync(t => t.CarMarketplace.Id == carMarketplaceId && t.Id == marketplaceDelegationId);

                marketplaceDelegationToUpdate.UpdateProperties(marketplaceDelegation.ApiUrl, marketplaceDelegation.Name, marketplaceDelegation.MarketplaceId, marketplaceDelegation.RecomendedBrowseNodes, marketplaceDelegation.LogoUrl);
                marketplaceDelegationToUpdate.SetCarMarketplaceFieldTypeRestrictions(marketplaceDelegation.CarMarketplaceFieldTypeRestrictions);

                await _dbContext.SaveChangesAsync();
            }
        }

Cuando recupero los datos de BD se rellenan como en la figura de la imagen 2:

![image](https://github.com/user-attachments/assets/31349021-0c99-4064-bffd-eeb8128b0fec)

Sin embargo, cuando envío los datos van rellenos como en la figura de la imagen 1:

![image](https://github.com/user-attachments/assets/56465c66-2f6f-4710-9891-fd56da85f472)


Con esto deberías tener toda la foto de cómo están creadas las entidades, cómo están mapeadas en BD y de todo el flujo del método PUT.

Ahora necesito saber por qué no se actualizan las restricciones cuando ya hay restricciones en el marketplaceDelegation