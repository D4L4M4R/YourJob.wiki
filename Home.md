
using Ald.Omega.Dispatcher.Domain.Enums;
using System;

namespace Ald.Omega.Dispatcher.Domain
{
    /// <summary>
    /// Entities evolution table. Store evolution data of all entities in Omega.
    /// </summary>	
    public class EvolutionSQL : BaseEntitySQL
    {        
        /// <summary>
        /// Id of the entity stored
        /// </summary>
        public int EntityId { get; private set; }
		
		/// <summary>
		/// Entity type Entity FK.
		/// </summary>
		public virtual EntityTypeEnum EntityType { get; private set; }
		/// <summary>
		/// Action happens to register in evolution
		/// </summary>		
		public string Action { get; private set; }
		/// <summary>
		/// Date of the action happens
		/// </summary>
        public DateTime Date{ get; private set; }
		/// <summary>
		/// Where the action happens
		/// </summary>		
		public string Source { get; private set; }
		/// <summary>
		/// Notes stored for the action
		/// </summary>
		public string Notes { get; private set; }
        /// <summary>
        /// Previous status of the entity
        /// </summary>
        public string PreviousStatus { get; private set; }
        /// <summary>
        /// New status of the entity
        /// </summary>
        public string NewStatus { get; private set; }

        public virtual CountryDelegationSQL CountryDelegation { get; private set; }

        protected internal EvolutionSQL()
        {

        }

        public EvolutionSQL(int entityId, CountryDelegationSQL countryDelegation, EntityTypeEnum entityType, string action, DateTime date, string source, string notes, string previousStatus, string newStatus) : this()
        {
            EntityId = entityId;
            CountryDelegation = countryDelegation;
            EntityType = entityType;
            Action = action;
            Date = date;
            Source = source;
            Notes = notes;
            PreviousStatus = previousStatus;
            NewStatus = newStatus;
        }

        public void SetEntityId(int entityId)
        {
            EntityId = entityId;
        }
    }
}

