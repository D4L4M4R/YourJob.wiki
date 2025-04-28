Cómo puedo en Entity Framework parsear el campo CustomAttributes que en SQL es un string a una lista de strings cuando en SQL está separado por comas?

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
                            CustomAttributes = x.CustomAttributes.Split(',').ToList() //ESTO
                        }).ToList(),
                    })).AsNoTracking().FirstOrDefault();
            if (result != null)
                result.MarketplaceId = Encrypter.Decrytp(result.MarketplaceId);
            return result;
        }


Este es el objeto destino:

    public class RestrictionView
    {
        public int Code { get; set; }
        public string Name { get; set; }
        public bool Required { get; set; }
        public List<string> CustomAttributes { get; set; }
    }