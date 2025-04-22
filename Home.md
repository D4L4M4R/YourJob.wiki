private void ValidateRequiredFields(MetadataCommand.RestrictionCommand command, ValidationContext<MetadataCommand.RestrictionCommand> context)
{
    var requiredFields = _marketplaceDelegationRepository.GetMarketplaceRestrictions(command.Marketplaces, command.Owner);

    // Obtener la MetadataCommand completa desde el contexto
    var parent = context.ParentContext?.InstanceToValidate as MetadataCommand;

    foreach (var requiredFieldsByMk in requiredFields)
    {
        var requiredFieldNames = requiredFieldsByMk.Value.Select(x => x.Name.ToString()).ToList();

        // Validar restriccionesToCheck que están a null
        var requiredButNull = command.RestrictionsToCheck.Keys
            .Where(x => requiredFieldNames.Contains(x.ToString()) && command.RestrictionsToCheck[x] == null);

        foreach (var requiredField in requiredButNull)
        {
            context.AddFailure(new FluentValidation.Results.ValidationFailure(
                $"{prefix}{requiredField}",
                $"{requiredField} is required for marketplace {requiredFieldsByMk.Key}")
            {
                ErrorCode = $"{prefix}{requiredField}"
            });
        }

        // Validar Location si está entre las requeridas
        if (requiredFieldNames.Contains("location") && string.IsNullOrWhiteSpace(parent?.Location))
        {
            context.AddFailure(new FluentValidation.Results.ValidationFailure(
                "Location",
                "The 'Location' field is required but missing according to marketplace restrictions.")
            {
                ErrorCode = "Location"
            });
        }
    }
}
