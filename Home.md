var originalRestrictions = new List<RestrictionView>(marketplaceDelegationDetail.Restrictions);

    public class RestrictionView
    {
        public int Code { get; set; }
        public string Name { get; set; }
        public bool Required { get; set; }
    }