// Valida que cada nombre en Restrictions sea válido (o vacío/nulo)
RuleForEach(x => x.Restrictions)
    .Must(r => string.IsNullOrWhiteSpace(r.Name) || Enum.TryParse<FieldTypeRestrictionValuesEnum>(r.Name, ignoreCase: true, out _))
    .WithMessage(r =>
    {
        var validNames = string.Join(", ", Enum.GetNames(typeof(FieldTypeRestrictionValuesEnum)));
        return $"Invalid restriction name '{r.Name}'. Valid values are: {validNames}.";
    })
    .WithErrorCode("InvalidRestrictionName");

// Valida que no haya nombres duplicados en la lista de restricciones
RuleFor(x => x.Restrictions)
    .Must(restrictions =>
    {
        if (restrictions == null || !restrictions.Any()) return true;

        var names = restrictions
            .Where(r => !string.IsNullOrWhiteSpace(r.Name))
            .Select(r => r.Name.Trim().ToLower());

        return names.Distinct().Count() == names.Count();
    })
    .WithMessage("There are duplicate restriction names.")
    .WithErrorCode("DuplicateRestrictionNames");
