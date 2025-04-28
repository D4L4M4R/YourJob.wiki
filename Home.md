
Devuelve esto:

public class MarketplaceDelegationDetail : MarketplaceDelegation
{
    public List<RestrictionView> Restrictions { get; set; }
}

Cuyo RestrictionView es así:

    public class RestrictionView
    {
        public int Code { get; set; }
        public string Name { get; set; }
        public bool Required { get; set; }
        public List<string> CustomAttributes { get; set; }

        [JsonIgnore]
        [NotMapped]
        public string CustomAttributesRaw
        {
            set
            {
                CustomAttributes = value?.Split(',', System.StringSplitOptions.RemoveEmptyEntries)
                    .Select(x=> x.Trim())
                    .ToList();
            }
        }
    }