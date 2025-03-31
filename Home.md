RuleFor(x => x.Restrictions)
    .Must(list =>
    {
        if (list == null || !list.Any()) return true;

        var distinctNames = list
            .Select(r => r.Name?.Trim().ToLower())
            .Where(name => !string.IsNullOrWhiteSpace(name))
            .ToList();

        var hasDuplicates = distinctNames.Count != distinctNames.Distinct().Count();
        return !hasDuplicates;
    })
    .WithMessage("There are duplicate restriction names.")
    .WithErrorCode("DuplicateRestrictionNames");

RuleForEach(x => x.Restrictions)
    .Must(r => IsValidFieldTypeRestrictionName(r.Name))
    .WithMessage(r => $"Invalid restriction name '{r.Name}'.")
    .WithErrorCode("InvalidRestrictionName");
