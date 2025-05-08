private (Dictionary<string, IEnumerable<RestrictionView>> CachedRestrictions, List<string> NotCachedMkIds) 
    GetCachedMarketplaceRestrictions(List<string> mkIds, string owner)
{
    var restrictions = new Dictionary<string, IEnumerable<RestrictionView>>();
    var notCachedMks = new List<string>();
    var mksDistinct = mkIds.Distinct();

    foreach (var mkId in mksDistinct)
    {
        string cacheKey = $"MARKETPLACERESTRICTIONS_{mkId}_{owner}";
        if (_memoryCache.TryGetValue(cacheKey, out KeyValuePair<string, IEnumerable<RestrictionView>> cacheEntry))
        {
            if (!string.IsNullOrEmpty(cacheEntry.Key))
                restrictions[cacheEntry.Key] = cacheEntry.Value;
        }
        else
        {
            notCachedMks.Add(mkId);
        }
    }

    return (restrictions, notCachedMks);
}


public Dictionary<string, IEnumerable<RestrictionView>> GetMarketplaceRestrictions_WithContext(List<string> mkIds, string owner, SQLContext _dbContext)
{
    var (cachedRestrictions, notCachedMks) = GetCachedMarketplaceRestrictions(mkIds, owner);

    if (notCachedMks.Any())
    {
        List<string> encrypted = notCachedMks.Select(Encrypter.Encrypt).ToList();

        var carMkRestrictions = _dbContext.CarMarketplaceFieldTypeRestriction
           .Where(x => encrypted.Contains(x.MarketplaceDelegationSQL.MarketplaceId)
               && x.MarketplaceDelegationSQL.CountryDelegation.Any(y => y.Owner.CountryCode == owner)
               && x.Required)
           .Select(p => new
           {
               p.FieldTypeRestriction.Code,
               Name = p.FieldTypeRestriction.Description,
               p.MarketplaceDelegationSQL.MarketplaceId,
               p.CustomAttributes
           })
           .GroupBy(p => p.MarketplaceId)
           .ToDictionary(
               g => Encrypter.Decrytp(g.Key),
               g => g.Select(i => new RestrictionView
               {
                   Code = i.Code,
                   Name = i.Name,
                   Required = true,
                   CustomAttributes = i.CustomAttributes.Split(',').Select(x => x.Trim()).ToList()
               })
           );

        foreach (var entry in carMkRestrictions)
        {
            string cacheKey = $"MARKETPLACERESTRICTIONS_{entry.Key}_{owner}";
            var cacheValue = new KeyValuePair<string, IEnumerable<RestrictionView>>(entry.Key, entry.Value);
            _memoryCache.Set(cacheKey, cacheValue, new MemoryCacheEntryOptions().SetAbsoluteExpiration(TimeSpan.FromDays(1)));

            cachedRestrictions[entry.Key] = entry.Value;
        }
    }

    return cachedRestrictions;
}

public Dictionary<string, IEnumerable<RestrictionView>> GetMarketplaceRestrictions(List<string> mkIds, string owner)
{
    using (var _dbContext = new SQLContext(connectionString))
    {
        return GetMarketplaceRestrictions_WithContext(mkIds, owner, _dbContext);
    }
}
