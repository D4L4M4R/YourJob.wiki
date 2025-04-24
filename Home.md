var customAttrRestrictions = requiredDBFieldsByMk.Value
            .Where(x => x.Code == FieldTypeRestrictionValuesEnum.CustomAttributesRestriction.GetHashCode())
            .SelectMany(x => x.CustomAttributes ?? new List<string>())
            .Distinct();

        var providedAttrs = command.CustomAttributes ?? new List<CustomAttributeCommand>();

        foreach (var attrKey in customAttrRestrictions)
        {
            var exists = providedAttrs.Any(a => a.Key == attrKey && !string.IsNullOrWhiteSpace(a.Value));
            if (!exists)
            {
                context.AddFailure(new FluentValidation.Results.ValidationFailure(
                    $"I18NItems[0].Car.CustomAttributes.{attrKey}",
                    $"CustomAttribute '{attrKey}' is required for marketplace {requiredDBFieldsByMk.Key}")
                {
                    ErrorCode = $"I18NItems[0].Car.CustomAttributes.{attrKey}"
                });
            }
        }