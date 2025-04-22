RuleFor(p => p.Location)
    .NotEmpty()
    .WithErrorCode("Location")
    .WithMessage("The 'Location' field is required.")
    .When(p =>
    {
        // Consulta las restricciones desde el repositorio
        var restrictions = marketplaceDelegationRepository
            .GetMarketplaceRestrictions(p.Vehicle.AllMarketplaces, p.Owner);

        // Comprobamos si alguna incluye la restricción "location" como Required
        return restrictions
            .Any(mk => mk.Value.Any(r => r.Name == FieldTypeRestrictionValuesEnum.location && r.Required));
    });
