RuleFor(x => x.Restrictions)
    .Must(list => list == null || list.Select(r => r.Name?.Trim().ToLower()).Distinct().Count() == list.Count)
    .WithMessage("There are duplicate restriction names")
    .WithErrorCode("DuplicateRestrictionNames");
