restrictions = updateCommand.Restrictions.Select(x =>
    new CarMarketplaceFieldTypeRestrictionSQL(
        FieldTypeRestrictionEnum.New(x.Code), x.Required)
).ToList();
