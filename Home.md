var instances = fieldTypeRestrictions
    .Select(t => new CarMarketplaceFieldTypeRestrictionSQL(t.FieldTypeRestriction, t.Required)
    {
        MarketplaceDelegationId = this.Id,
        FieldTypeRestrictionCode = t.FieldTypeRestriction.Code
    }).ToList();
