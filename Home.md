public void AddFieldTypeRestriction(string restrictionName, bool required)
{
    if (string.IsNullOrWhiteSpace(restrictionName))
        throw new ArgumentException($"'{nameof(restrictionName)}' cannot be null or whitespace.", nameof(restrictionName));

    var fieldType = FieldTypeRestrictionEnum.GetValues()
                     .FirstOrDefault(x => x.Description.Equals(restrictionName, StringComparison.OrdinalIgnoreCase));

    if (fieldType == null)
        throw new InvalidOperationException($"No existe ninguna restricción con nombre '{restrictionName}'.");

    var restriction = new CarMarketplaceFieldTypeRestrictionSQL(fieldType, required);
    _carMarketplaceFieldTypeRestriction.Add(restriction);
}
