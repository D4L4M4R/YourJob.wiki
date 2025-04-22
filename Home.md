// Location (no puede ser "0")
RuleFor(p => p.ServiceHistory)
    .NotEmpty()
    .WithErrorCode($"{prefix}ServiceHistory")
    .WithMessage("The 'ServiceHistory' field is required.");

// ItemDimensionsUnitOfMeasure requerido si hay Height, Length o Width
RuleFor(p => p.ItemDimensionsUnitOfMeasure)
    .NotEmpty()
    .When(p => p.ItemHeight.HasValue || p.ItemLength.HasValue || p.ItemWidth.HasValue)
    .WithErrorCode($"{prefix}ItemDimensionsUnitOfMeasure")
    .WithMessage("The 'ItemDimensionsUnitOfMeasure' field is required when ItemHeight, ItemLength or ItemWidth are defined.");

// ItemWeightUnitOfMeasure requerido si hay peso
RuleFor(p => p.ItemWeightUnitOfMeasure)
    .NotEmpty()
    .When(p => p.ItemWeight.HasValue)
    .WithErrorCode($"{prefix}ItemWeightUnitOfMeasure")
    .WithMessage("The 'ItemWeightUnitOfMeasure' field is required when ItemWeight is defined.");

// CO2EmissionUnitOfMeasure requerido si hay CO2
RuleFor(p => p.CO2EmissionUnitOfMeasure)
    .NotEmpty()
    .When(p => p.CO2Emission.HasValue)
    .WithErrorCode($"{prefix}CO2EmissionUnitOfMeasure")
    .WithMessage("The 'CO2EmissionUnitOfMeasure' field is required when CO2Emission is defined.");

// FuelEconomyCityUnitOfMeasure requerido si hay consumo en ciudad
RuleFor(p => p.FuelEconomyCityUnitOfMeasure)
    .NotEmpty()
    .When(p => p.FuelEconomyCity.HasValue)
    .WithErrorCode($"{prefix}FuelEconomyCityUnitOfMeasure")
    .WithMessage("The 'FuelEconomyCityUnitOfMeasure' field is required when FuelEconomyCity is defined.");

// FuelEconomyCombinedUnitOfMeasure requerido si hay consumo combinado
RuleFor(p => p.FuelEconomyCombinedUnitOfMeasure)
    .NotEmpty()
    .When(p => p.FuelEconomyCombined.HasValue)
    .WithErrorCode($"{prefix}FuelEconomyCombinedUnitOfMeasure")
    .WithMessage("The 'FuelEconomyCombinedUnitOfMeasure' field is required when FuelEconomyCombined is defined.");

// FuelEconomyHighwayUnitOfMeasure requerido si hay consumo en carretera
RuleFor(p => p.FuelEconomyHighwayUnitOfMeasure)
    .NotEmpty()
    .When(p => p.FuelEconomyHighway.HasValue)
    .WithErrorCode($"{prefix}FuelEconomyHighwayUnitOfMeasure")
    .WithMessage("The 'FuelEconomyHighwayUnitOfMeasure' field is required when FuelEconomyHighway is defined.");
