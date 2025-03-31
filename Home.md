using System;

namespace Ald.Omega.Dispatcher.Domain.Enums
{
    public enum FieldTypeRestrictionValuesEnum
    {
        Title,
        Configuration
    }

    public class FieldTypeRestrictionEnum
    {
        public static FieldTypeRestrictionEnum Title = new FieldTypeRestrictionEnum(FieldTypeRestrictionValuesEnum.Title.ToString(), 1);
        public static FieldTypeRestrictionEnum Configuration = new FieldTypeRestrictionEnum(FieldTypeRestrictionValuesEnum.Configuration.ToString(), 2);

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
                case 2: return Configuration;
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
