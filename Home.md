RuleForEach(x => x.Restrictions)
    .Must(r => Enum.TryParse<FieldTypeRestrictionValuesEnum>(r.Name, ignoreCase: true, out _))
    .WithMessage(r => $"Invalid restriction name '{r.Name}'.")
    .WithErrorCode("InvalidRestrictionName");


RuleFor(x => x.Restrictions)
    .Must(list =>
    {
        if (list == null || !list.Any()) return true;

        var distinctNames = list
            .Select(r => r.Name?.Trim().ToLower())
            .Where(name => !string.IsNullOrWhiteSpace(name))
            .ToList();

        return distinctNames.Count == distinctNames.Distinct().Count();
    })
    .WithMessage("There are duplicate restriction names.")
    .WithErrorCode("DuplicateRestrictionNames");
