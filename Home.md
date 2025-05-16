Estoy implementando la lógica de negocio en el Repository para obtener, actualizar y eliminar notas de una campaña.
Tengo estos requisitos para obtener las notas:
- Si soy admin no importa si son personales o no para mirar o no el usuario, es decir veo todas.
- Si no soy admin, puedo ver las que no son personales y y las mias (sean personales o no).

Obviamente hay que filtrar por campaña, ya que las notas pertenecen a una campaña.

Esta es la lógica que estoy metiendo en el repositorio:

public async Task<List<CampaignNoteSQL>> GetCampaignNotes(string campaignId, string user, bool isAdmin)
{
    using (var _dbContext = new SQLContext(connectionString))
    {
        return await GetCampaignNotesWithContext(_dbContext, campaignId, user, isAdmin);
    }
}

internal async Task<List<CampaignNoteSQL>> GetCampaignNotesWithContext(SQLContext _dbContext, string campaignId, string user, bool isAdmin)
{
    var query = _dbContext.CampaignNotes.Where(x => x.Campaign.OmegaId == campaignId);

    if (!isAdmin)
    {
        query = query.Where(x => x.IsPersonal == false);

        if (!string.IsNullOrEmpty(user))
            query = query.Where(x => x.User == user);
    }

    return await query.ToListAsync();
}

public async Task<CampaignNoteSQL> GetCampaignNote(string campaignId, int id, string user, bool isAdmin)
{
    using (var _dbContext = new SQLContext(connectionString))
    {
        return await GetCampaignNoteWithContext(_dbContext, campaignId, id, user, isAdmin);
    }
}

internal async Task<CampaignNoteSQL> GetCampaignNoteWithContext(SQLContext _dbContext, string campaignId, int id, string user, bool isAdmin)
{
    if (string.IsNullOrEmpty(campaignId))
        throw new ArgumentNullException(nameof(campaignId));

    if (id <= 0)
        throw new ArgumentNullException(nameof(campaignId));

    var query = _dbContext.CampaignNotes.Where(x => x.Campaign.OmegaId == campaignId && x.Id == id);

    if (!isAdmin)
    {
        query = query.Where(x=> x.User == user);
    }

    return await query.SingleOrDefaultAsync();
}

public async Task UpdateCampaignNote(CampaignNoteSQL campaignNote, string user, bool isAdmin)
{
    using (var _dbContext = new SQLContext(connectionString))
    {
        await UpdateCampaignNoteWithContext(_dbContext, campaignNote, user, isAdmin);
    }
}

internal async Task UpdateCampaignNoteWithContext(SQLContext _dbContext, CampaignNoteSQL campaignNote, string user, bool isAdmin)
{
    if (campaignNote == null)
        throw new ArgumentNullException(nameof(campaignNote));

    var query = _dbContext.CampaignNotes.Include(x => x.Campaign).Where(x => x.Id == campaignNote.Id);

    if (!isAdmin)
    {
        query = query.Where(x => x.User == user);
    }

    var note = await query.SingleOrDefaultAsync();

    if (note is not null)
    {
        note.UpdateNoteInfo(note.Campaign, note.User, note.Content, note.IsPersonal);

        _dbContext.SaveChanges();
    }
}

public async Task DeleteCampaignNote(int id, string user, bool isAdmin)
{
    using (var _dbContext = new SQLContext(connectionString))
    {
        await DeleteCampaignNoteWithContext(_dbContext, id, user, isAdmin);
    }
}

internal async Task DeleteCampaignNoteWithContext(SQLContext _dbContext, int id, string user, bool isAdmin)
{
    var query=  _dbContext.CampaignNotes.Include(x => x.Campaign).Where(x => x.Id == id);

    if (!isAdmin)
    {
        query = query.Where(x => x.User == user);
    }

    var note = await query.SingleOrDefaultAsync();

    if (note is not null)
    {
        note.Campaign.DeleteNote(note);

        _dbContext.SaveChanges();
    }
}





Estas son las entidades involucradas:

using System;

namespace Ald.Omega.Dispatcher.Domain
{
    public class CampaignNoteSQL : BaseEntitySQL
    {
        /// <summary>
        /// Notes owner
        /// </summary>
        public string User { get; private set; }

        /// <summary>
        /// Creation Date
        /// </summary>
        public DateTime Date { get; private set; }

        /// <summary>
        /// Is personal content
        /// </summary>
        public bool IsPersonal { get; private set; }

        /// <summary>
        /// Content of the notes
        /// </summary>
        public string Content { get; private set; }

        /// <summary>
		/// Campaign Entity FK
		/// </summary>
		public virtual CampaignSQL Campaign { get; set; }

        private CampaignNoteSQL()
        {
        }

        public CampaignNoteSQL(CampaignSQL campaign, string user, string content, bool isPersonal)
        {
            StablishNoteData(campaign, user, content, isPersonal);
        }

        public void UpdateNoteInfo(CampaignSQL campaign, string user, string content, bool isPersonal)
        {
            StablishNoteData(campaign, user, content, isPersonal);
        }

        public void DeleteNote()
        {
            Campaign.DeleteNote(this);
        }

        private void StablishNoteData(CampaignSQL campaign, string user, string content, bool isPersonal)
        {
            if (campaign is null)
                throw new ArgumentException($"'{nameof(campaign)}' cannot be null.", nameof(campaign));

            if (string.IsNullOrEmpty(user))
                throw new ArgumentException($"'{nameof(user)}' cannot be null or empty.", nameof(user));

            if (string.IsNullOrEmpty(content))
                throw new ArgumentException($"'{nameof(content)}' cannot be null or empty.", nameof(content));

            Campaign = campaign;
            User = user;
            IsPersonal = isPersonal;
            Content = content;
            Date = DateTime.UtcNow;
        }
    }
}

using Ald.Omega.Dispatcher.Domain.Enums;
using Infrastructure;
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations.Schema;
using System.Linq;
using System.Runtime.CompilerServices;
using static Infrastructure.InfrastructureConstants;

[assembly: InternalsVisibleTo("Ald.Omega.Distpatcher.Plasma2API.IntegrationsTests")]
namespace Ald.Omega.Dispatcher.Domain
{
    /// <summary>
    /// Campaign SQL Table
    /// </summary>

    public partial class CampaignSQL : BaseEntitySQL, IEquatable<CampaignSQL>
	{
		internal CampaignSQL()
		{
            
        }

        public CampaignSQL(string omegaId, int stock, string campaignCountryId, CountrySQL country, CampaignGroupSQL campaignGroup,string currency,string campaignName = "", bool active = false, string validationStatus = "PendingProcessImages", string errorDetail = "", bool draft = false, DateTime? cancelDate = null,
            DateTime? launchDate = null, DateTime? dueDate = null) : this()
        {
            if (string.IsNullOrWhiteSpace(currency))
            {
                throw new ArgumentException($"'{nameof(currency)}' cannot be null or whitespace.", nameof(currency));
            }

            OmegaId = string.IsNullOrEmpty(omegaId) ? throw new ArgumentNullException(nameof(omegaId)) : omegaId;
            CampaignCountryId = campaignCountryId;
            CampaignName = campaignName;
            Active = active;
            LaunchDate = launchDate?.Date;
            DueDate = dueDate?.Date;
            ErrorDetail = errorDetail;
            ValidationStatus = validationStatus;
            Stock = stock;
            Draft = draft;
            CancelDate = cancelDate;
            Country = country ?? throw new ArgumentNullException(nameof(country)); ;
            CampaignGroup = campaignGroup ?? throw new ArgumentNullException(nameof(campaignGroup));
            Currency = currency;
        }

		/// <summary>
		/// Id from Omega - CampaignId into the cosmos repository
		/// </summary>
		public string OmegaId { get; private set; }

        /// <summary>
        /// CampaignGroup
        /// </summary>
        public virtual CampaignGroupSQL CampaignGroup { get; set; }

        /// <summary>
        /// Name of campaign
        /// </summary>                      
        public string CampaignName { get; private set; }

        /// <summary>
        /// Stock available
        /// </summary>
        public int Stock { get; private set; }

        /// <summary>
        /// Status of campaign
        /// </summary>        
        public string ValidationStatus { get; private set; }

        /// <summary>
        /// True if campaign is alive, 0 if campaign was deleted
        /// </summary>        
        public bool Active { get; private set; }

        /// <summary>
        /// Launch date of campaign
        /// </summary>
        public DateTime? LaunchDate { get; private set; }

        /// <summary>
        /// Error description when campaign is published with errors
        /// </summary>
        public string ErrorDetail { get; private set; }

        /// <summary>
        /// End of campaign
        /// </summary>
        public DateTime? DueDate { get; private set; }
        /// <summary>
        /// Original CampaignId from Country 
        /// </summary>
        public string CampaignCountryId { get; private set; }

		/// <summary>
		/// Get the country locale -> Country Owner 
		/// </summary>
		[NotMapped]
        public string OwnerComputed
        {
            get
            {
                if (string.IsNullOrWhiteSpace(this.Country?.Owner?.CountryCode))
                {
                    return this.CampaignGroup?.Car?.CampaignParent?.Owner?.CountryCode;
                }
                return this.Country?.Owner?.CountryCode;
            }
        }
        [NotMapped]
        public string AmazonExternalId
        {
            get
            {
                var amazonCGCd = CampaignGroup?.CampaignGroupCountryDelegation?.Where(z => z.CountryDelegation.MarketplaceDelegation.CarMarketplace.MarketplaceType == MarketplaceTypeEnum.Amz.Code).FirstOrDefault();
                if(amazonCGCd != null)
                {
                    return amazonCGCd.ExternalId;

                }
                return null;
            }
        }


        /// <summary>
        /// Currency of the price
        /// </summary>
        public string Currency { get; internal set; }

        /// <summary>
        /// Campaign creation date
        /// </summary>        
        public DateTime CreationDate { get; set; }

        /// <summary>
        /// Sets if a campaign is a draft or not.      
        /// </summary>        
        public bool Draft { get; private set; }

        /// <summary>
        /// Date when the campaign was removed
        /// </summary>
        public DateTime? CancelDate { get; private set; }

        /// <summary>
        /// Campaign modification date
        /// </summary>
        public DateTime ModificationDate { get; set; }

        public void InactiveCampaign()
        {
            Active = false;
            CancelDate = DateTime.Now.ToUniversalTime();
            SetValidationStatus(CampaignStatus.Cancelled.ToString());
        }       
        public void SetOmegaId(string omegaId)
        {
            OmegaId = omegaId;
        }
        public bool SetDates(DateTime? launchDate, DateTime? dueDate)
        {
            if (LaunchDate?.Date == launchDate?.Date && DueDate?.Date == dueDate?.Date)
            {
                return false;
            }

            if (launchDate?.Date != LaunchDate?.Date && (LaunchDate?.Date < DateTime.Now.Date || launchDate?.Date < LaunchDate?.Date))
            {
                throw new InvalidOperationException($"Launch date should be greater or equal than today and greater than existing launch date.");
            }
            else
            {                
                LaunchDate = launchDate?.Date;
            }

            if (dueDate?.Date != DueDate?.Date && (dueDate?.Date < DateTime.Now || dueDate?.Date < launchDate?.Date))
            {
                throw new InvalidOperationException($"Due date should be greater than today and greater than launch date.");
            }
            else
            {
                DueDate = dueDate?.Date;
            }
            return true;
        }

        /// <summary>
        /// BatchCampaign
        /// </summary>
        public IReadOnlyCollection<BatchCampaignSQL> BatchCampaigns { get; internal set; }
                
        public void SetCampaignGroup(CampaignGroupSQL campaignGroup)
        {
            CampaignGroup = campaignGroup;
        }
        public void SetValidationStatus(string validationStatus, string errorDetail = "")
        {
            ValidationStatus = validationStatus;
            ErrorDetail = errorDetail;
        }
		public void StartProcessingImages()
		{
            if (ValidationStatus == CampaignStatus.PendingProcessImages.Description)
            {
                ValidationStatus = CampaignStatus.ProcessingImages.Description;
            }
		}
		public IEnumerable<EvolutionSQL> FinishProcessingImages(string source,string notes)
		{
			var newCampaignStatus = CampaignStatus.Created;
			if (ValidationStatus == CampaignStatus.ProcessingImages.Description)
            {
                ValidationStatus = newCampaignStatus.Description;

				yield return new EvolutionSQL(Id,
						null,
						EntityTypeEnum.Campaign,
						ActionEvolution.FinishUpdateImages.Description,
						DateTime.UtcNow,
						source,
						notes,
						CampaignStatus.ProcessingImages.Description,
						newCampaignStatus.Description);

				if (!Draft)
                {
                    var newMarketplaceStatus = CampaignMarketplaceStatus.Created;
                    //If draft don't update main campaignGroupCountryDelegation.
                    //Here we arrive with Processing images and Created -> So it's working and we need to wait until the publication is done to process the batch
                    foreach (var entityCampaignGroupCountryDelegation in CampaignGroup.CampaignGroupCountryDelegation)
                    {
                        var previousStatus = entityCampaignGroupCountryDelegation.PublicationStatus;
						entityCampaignGroupCountryDelegation.FinishProcessingImages();

						yield return new EvolutionSQL(CampaignGroup.Id,
						entityCampaignGroupCountryDelegation.CountryDelegation,
					    EntityTypeEnum.CampaignGroup,
						ActionEvolution.FinishUpdateImages.Description,
					    DateTime.UtcNow,
					    source,
					    notes + (entityCampaignGroupCountryDelegation.CountryDelegation != null ? $" Country delegation id {entityCampaignGroupCountryDelegation.CountryDelegation.Id}" : null),
						previousStatus,
						newMarketplaceStatus.Description);
                    }
                }
			}   
            else
			    throw new InvalidOperationException($"The status {newCampaignStatus} can't be set from the status {ValidationStatus}");
		}

		//public void SetStock(int stock)
  //      {
  //          Stock = stock;
  //      }

        /// <summary>
        /// Country
        /// </summary>
        public virtual CountrySQL Country { get; set; }

        /// <summary>
        /// Offers
        /// </summary>
        public virtual List<CampaignOfferSQL> CampaignOffers { get; set; }

        /// <summary>
        /// Campaign notes
        /// </summary>
        public virtual IReadOnlyCollection<CampaignNoteSQL> CampaignNotes => _campaignNotes;

        /// <summary>
        /// Stock
        /// </summary>
        public virtual StockCampaignSQL StockCampaign { get; internal set; }

        /// <summary>
        /// StockCampaingLogs
        /// </summary>
        public IReadOnlyCollection<StockCampaingLog> StockCampaignLogs { get; internal set; }

        private List<ImageSQL> _images;
        private List<CampaignNoteSQL> _campaignNotes;


        /// <summary>
        /// Images
        /// </summary>
        public virtual IReadOnlyCollection<ImageSQL> Images => _images;


        /// <summary>
        /// Orders
        /// </summary>
        public virtual IEnumerable<OrderSQL> Orders { get; set; }

        public void SetStockCampaign(int stockQuantity, DateTime lastUpdate, int? stockCountryQuantity)
        {
            StockCampaign = new StockCampaignSQL(this, stockQuantity, lastUpdate, stockCountryQuantity);
        }

        public void SetImages(List<ImageSQL> images)
        {
            if (!(images?.Any() ?? false))
            {
                throw new ArgumentNullException(nameof(images));
            }
            // first create instances to avoid partial state update
            var instances = images.Select(t => new ImageSQL(t.ImageOmegaId, t.CountryImageId, t.UrlCountry, t.StatusImage, t.ViewId, t.UrlStorage));

            // update collection
            RemoveImages();
            _images.AddRange(instances);
        }

        public void RemoveImages()
        {           
            if(_images==null)
            {
                _images = new List<ImageSQL>();
            }
            _images.Clear();
        }



        public void SetErrorDetail(string errorDetail)
        {
            ErrorDetail = errorDetail;
        }


        
        public void PublishDraft()
        {
            Draft = false;
        }
        public void SetCountry(CountrySQL country)
        {
            Country = country;
        }

        public void Create()
        {
            ValidationStatus = CampaignStatus.Created.ToString();
        }

        public void RemoveNotes()
        {
            if (_campaignNotes == null)
            {
                _campaignNotes = new List<CampaignNoteSQL>();
            }
            _campaignNotes.Clear();
        }

        public void SetNotes(List<CampaignNoteSQL> notes)
        {
            if (!(notes?.Any() ?? false))
            {
                throw new ArgumentNullException(nameof(notes));
            }
            // first create instances to avoid partial state update
            var instances = notes.Select(t => new CampaignNoteSQL(this, t.User, t.Content, t.IsPersonal));

            // update collection
            RemoveNotes();
            _campaignNotes.AddRange(instances);
        }

        public void DeleteNote(CampaignNoteSQL campaignNote)
        {
            if (campaignNote is null)
                throw new ArgumentException($"'{nameof(campaignNote)}' cannot be null.", nameof(campaignNote));

            var noteToDelete = CampaignNotes.SingleOrDefault(x=> x.Id == campaignNote.Id);

            if (noteToDelete != null)
                _campaignNotes.Remove(noteToDelete);
        }

        #region Equals
        /// <summary>
        /// See if 2 campaigns are equals
        /// </summary>
        /// <param name="other"></param>
        /// <returns></returns>
        public bool Equals(CampaignSQL other)
		{
			if (ReferenceEquals(null, other))
			{
				return false;
			}
			if (ReferenceEquals(this, other))
			{
				return true;
			}			
			
			if (other.OwnerComputed != OwnerComputed)
				return false;				

			return true;
		}

		/// <summary>
		/// See if 2 campaigns are equals
		/// </summary>
		/// <param name="obj"></param>
		/// <returns></returns>
		public override bool Equals(object obj)
		{
			if (ReferenceEquals(null, obj))
			{
				return false;
			}
			if (ReferenceEquals(this, obj))
			{
				return true;
			}

			return obj.GetType() == GetType() && Equals((CampaignSQL)obj);
		}

		/// <summary>
		/// Method to create a hash code for a campaign
		/// </summary>
		/// <returns></returns>
        public override int GetHashCode()
        {
            var hashCode = -1288955212;
            hashCode = hashCode * -1521134295 + EqualityComparer<string>.Default.GetHashCode(OmegaId);          
            hashCode = hashCode * -1521134295 + EqualityComparer<string>.Default.GetHashCode(CampaignName);
            hashCode = hashCode * -1521134295 + Stock.GetHashCode();
            hashCode = hashCode * -1521134295 + EqualityComparer<string>.Default.GetHashCode(ValidationStatus);
            hashCode = hashCode * -1521134295 + Active.GetHashCode();            
            hashCode = hashCode * -1521134295 + EqualityComparer<string>.Default.GetHashCode(CampaignCountryId);
            hashCode = hashCode * -1521134295 + EqualityComparer<string>.Default.GetHashCode(OwnerComputed);
            hashCode = hashCode * -1521134295 + EqualityComparer<CampaignGroupSQL>.Default.GetHashCode(CampaignGroup);                  
            hashCode = hashCode * -1521134295 + EqualityComparer<IEnumerable<OrderSQL>>.Default.GetHashCode(Orders);
            hashCode = hashCode * -1521134295 + EqualityComparer<IEnumerable<ImageSQL>>.Default.GetHashCode(Images);            
            return hashCode;
        }

		/// <summary>
		/// Override of == operator
		/// </summary>
		/// <param name="x"></param>
		/// <param name="y"></param>
		/// <returns></returns>
        public static bool operator ==(CampaignSQL x, CampaignSQL y)
		{

			if (ReferenceEquals(x, y))
			{
				return true;
			}

			if (ReferenceEquals(x, null))
			{
				return false;
			}
			if (ReferenceEquals(y, null))
			{
				return false;
			}

			if (y.OwnerComputed != x.OwnerComputed)
				return false;		
			

			return true;
		}

		/// <summary>
		/// Override of !=
		/// </summary>
		/// <param name="x"></param>
		/// <param name="y"></param>
		/// <returns></returns>
		public static bool operator !=(CampaignSQL x, CampaignSQL y)
		{							
			return !(x == y);
		}
        #endregion
    }
}

Necesito que me revises la lógica de los métodos del repositorio con sufijo WithContext por si alguno no está bien. Después te pediré tests L0 para probarlo.