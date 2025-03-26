private readonly List<CarMarketplaceFieldTypeRestrictionSQL> _carMarketplaceFieldTypeRestriction;

public void AddFieldTypeRestriction(string restrictionName, bool required)
{
    if (string.IsNullOrWhiteSpace(restrictionName))
        throw new ArgumentException($"'{nameof(restrictionName)}' cannot be null or whitespace.", nameof(restrictionName));

}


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


using System;

namespace Ald.Omega.Dispatcher.Domain.Enums
{
    public class FieldTypeRestrictionEnum
    {
        public static FieldTypeRestrictionEnum Valor1 = new FieldTypeRestrictionEnum("Valor1", 1);
        public static FieldTypeRestrictionEnum Valor2 = new FieldTypeRestrictionEnum("Valor2", 2);
        public static FieldTypeRestrictionEnum Valor3 = new FieldTypeRestrictionEnum("Valor3", 3);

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
                case 1: return Valor1;
                case 2: return Valor2;
                case 3: return Valor3;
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
