Pero no tiene sentido porque tiene esta comprobación antes de las demás:

            RuleFor(p => p.PartnerOrder)
                .NotNull()
                .WithErrorCode("PartnerOrder")
                .WithMessage("Value can't be null");

Revisa la clase por favor, que te la he pasado al principio