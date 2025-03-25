namespace Ald.Omega.Dispatcher.Domain.Enums
{
    public class FieldTypeRestrictionEnum
    {
        public static FieldTypeRestrictionEnum Text = new FieldTypeRestrictionEnum("Text", 1);
        public static FieldTypeRestrictionEnum Number = new FieldTypeRestrictionEnum("Number", 2);
        public static FieldTypeRestrictionEnum Boolean = new FieldTypeRestrictionEnum("Boolean", 3);
        public static FieldTypeRestrictionEnum Date = new FieldTypeRestrictionEnum("Date", 4);

        public string Description { get; internal set; }
        public int Code { get; internal set; }

        protected FieldTypeRestrictionEnum() { }

        public FieldTypeRestrictionEnum(string description, int code)
        {
            Description = description;
            Code = code;
        }

        public static FieldTypeRestrictionEnum New(int code)
        {
            return code switch
            {
                1 => Text,
                2 => Number,
                3 => Boolean,
                4 => Date,
                _ => throw new NotImplementedException(),
            };
        }

        public override bool Equals(object obj)
        {
            return obj is FieldTypeRestrictionEnum other && Code == other.Code;
        }

        public override int GetHashCode()
        {
            return Code.GetHashCode();
        }

        public static bool operator ==(FieldTypeRestrictionEnum a, FieldTypeRestrictionEnum b)
        {
            return a?.Equals(b) ?? b is null;
        }

        public static bool operator !=(FieldTypeRestrictionEnum a, FieldTypeRestrictionEnum b)
        {
            return !(a == b);
        }

        public override string ToString() => Description;
    }
}
