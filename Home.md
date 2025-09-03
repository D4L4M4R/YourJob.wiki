Necesito hacer lo mismo con estos dos validadores, es decir, poner las validaciones en el base y que no rompa nada:

    public class PricingCreateCommandValidator : PricingCommandBaseValidator<PricingCreateCommand>
    {
        /// <summary>
        /// Constructor
        /// </summary>        
        public PricingCreateCommandValidator()
        {            
            // DefaultPricingId required
            RuleFor(p => p.DefaultPricingId)
                .NotEmpty()
                .WithErrorCode("DefaultPricingId")
                .WithMessage("The 'DefaultPricingId' field is required.");

            RuleFor(p => p.SalePrices)
                .Must(x => x == null || x.Select(y => y.Type).Distinct().Count() == x.Select(y => y.Type).Count())
                .WithErrorCode("SalePrices")
                .WithMessage("Sale prices type cannot be duplicated.");

            RuleForEach(p => p.SalePrices)
                .ChildRules(c =>
                {
                    c.RuleFor(p => p.Type)
                        .Must(x => x == null || Enum.TryParse(typeof(PricingTypeEnum), x, out _))
                        .WithErrorCode("SalePrices")
                        .WithMessage(x=> $"Type {x.Type} of sale price with pricingId {x.PricingId} must be b2b or b2c.");
                });
        }
    }

	public class PricingModifyCommandValidator : PricingCommandBaseValidator<PricingModifyCommand> {
        /// <summary>
        /// Constructor
        /// </summary>        
        public PricingModifyCommandValidator()
        {
            RuleFor(p => p.SalePrices)
                .Must(x => x==null || x.Select(y => y.Type).Distinct().Count() == x.Select(y => y.Type).Count())
                .WithErrorCode("SalePrices")
                .WithMessage("Sale prices Type cannot be duplicated.");

            RuleForEach(p => p.SalePrices)
                .ChildRules(c =>
                {
                    c.RuleFor(p => p.Type)
                        .Must(x => x == null || Enum.TryParse(typeof(PricingTypeEnum), x, out _))
                        .WithErrorCode("SalePrices")
                        .WithMessage(x => $"Type {x.Type} of sale price with pricingId {x.PricingId} must be b2b or b2c.");
                });

        }
    }

Ya existe un base:

	public class PricingCommandBaseValidator<T> : AbstractValidator<T> where T : PricingCommandBase
	{
		public PricingCommandBaseValidator()
		{
			When(p => p.IsAmz, () =>
			{
				RuleFor(p => p.Pricings).ValidateTermsAndConditionsAmz();
			}).Otherwise(() =>
			{
				RuleFor(p => p.Pricings).ValidateTermsAndConditions();
			});

			RuleFor(p => new { p.Pricings, p.SalePrices, p.LoanPrices })
				.Must(x => x.Pricings?.Count > 0 || x.SalePrices?.Count > 0 || x.LoanPrices?.Count > 0)
				.When(x => x.Customization == false)
				.WithErrorCode("Campaign")
				.WithMessage("The campaign must have at least one price.");

			RuleFor(p => p.PricingIds)
				.ValidateNoDuplicatePricingIds();

			RuleForEach(x => x.SalePrices)
			   .ChildRules(salePrices =>
			   {
				   salePrices.RuleFor(p => p.Price)
					   .NotNull()
					   .GreaterThan(0)
					   .WithErrorCode("SalePrices")
					   .WithMessage(p => $"Price with Pricing Id '{p.PricingId}' cannot be less than 0.");
			   });

			//** data annotations validations**
			// Pricings
			RuleForEach(x => x.Pricings)
			   .ChildRules(pricings =>
			   {
				   pricings.RuleFor(p => p.YearKms)
					   .InclusiveBetween(1, int.MaxValue)
					   .WithErrorCode("Pricings")
					   .WithMessage(p => "The 'YearKms' field must be a int32 value.");
			   });

			RuleForEach(x => x.Pricings)
			   .ChildRules(pricings =>
			   {
				   pricings.RuleFor(p => p.YearKms)
					   .NotNull()
					   .WithErrorCode("Pricings")
					   .WithMessage(p => "The 'YearKms' field is required.");
			   });

			RuleForEach(x => x.Pricings)
			   .ChildRules(pricings =>
			   {
				   pricings.RuleFor(p => p.TermInMonths)
					   .InclusiveBetween(1, int.MaxValue)
					   .WithErrorCode("Pricings")
					   .WithMessage(p => "The 'TermInMonths' field must be a int32 value.");
			   });

			RuleForEach(x => x.Pricings)
			   .ChildRules(pricings =>
			   {
				   pricings.RuleFor(p => p.TermInMonths)
					   .NotNull()
					   .WithErrorCode("Pricings")
					   .WithMessage(p => "The 'TermInMonths' field is required.");
			   });

			RuleForEach(x => x.Pricings)
			   .ChildRules(pricings =>
			   {
				   pricings.RuleFor(p => p.MonthFee)
					   .InclusiveBetween(0, double.MaxValue)
					   .WithErrorCode("Pricings")
					   .WithMessage(p => "The 'MonthFee' field must be a double value.");
			   });

			RuleForEach(x => x.Pricings)
			   .ChildRules(pricings =>
			   {
				   pricings.RuleFor(p => p.MonthFee)
					   .NotNull()
					   .WithErrorCode("Pricings")
					   .WithMessage(p => "The 'MonthFee' field is required.");
			   });

			RuleForEach(x => x.Pricings)
			  .ChildRules(pricings =>
			  {
				  pricings.RuleFor(p => p.MonthFeeExcludingTaxes)
					  .InclusiveBetween(0, double.MaxValue)
					  .WithErrorCode("Pricings")
					  .WithMessage(p => "The 'MonthFeeExcludingTaxes' field must be a double value.");
			  });

			RuleForEach(x => x.Pricings)
			   .ChildRules(pricings =>
			   {
				   pricings.RuleForEach(p => p.ServiceRates)
				   .ChildRules(serviceRates =>
				   {
					   serviceRates.RuleFor(p => p.RateGross)
						   .NotNull()
						   .WithErrorCode("ServiceRates")
						   .WithMessage(p => "The 'RateGross' field is required.");
				   });
			   });

			RuleForEach(x => x.Pricings)
			   .ChildRules(pricings =>
			   {
				   pricings.RuleForEach(p => p.ServiceRates)
				   .ChildRules(serviceRates =>
				   {
					   serviceRates.RuleFor(p => p.RateNet)
						   .NotNull()
						   .WithErrorCode("ServiceRates")
						   .WithMessage(p => "The 'RateNet' field is required.");
				   });
			   });

			RuleForEach(x => x.Pricings)
			   .ChildRules(pricings =>
			   {
				   pricings.RuleForEach(p => p.ServiceRates)
				   .ChildRules(serviceRates =>
				   {
					   serviceRates.RuleFor(p => p.ServiceName)
						   .NotEmpty()
						   .WithErrorCode("ServiceRates")
						   .WithMessage(p => "The 'ServiceName' field is required.");
				   });
			   });

			// LoanPrices
			RuleForEach(x => x.LoanPrices)
			  .ChildRules(loanPrices =>
			  {
				  loanPrices.RuleFor(p => p.TermInMonths)
					  .InclusiveBetween(1, int.MaxValue)
					  .WithErrorCode("LoanPrices")
					  .WithMessage(p => "The 'TermInMonths' field must be a int32 value.");
			  });

			RuleForEach(x => x.LoanPrices)
			   .ChildRules(loanPrices =>
			   {
				   loanPrices.RuleFor(p => p.TermInMonths)
					   .NotNull()
					   .WithErrorCode("LoanPrices")
					   .WithMessage(p => "The 'TermInMonths' field is required.");
			   });

			RuleForEach(x => x.LoanPrices)
			 .ChildRules(loanPrices =>
			 {
				 loanPrices.RuleFor(p => p.MonthFee)
					 .InclusiveBetween(0, double.MaxValue)
					 .WithErrorCode("LoanPrices")
					 .WithMessage(p => "The 'MonthFee' field must be a double value.");
			 });

			RuleForEach(x => x.LoanPrices)
			   .ChildRules(loanPrices =>
			   {
				   loanPrices.RuleFor(p => p.MonthFee)
					   .NotNull()
					   .WithErrorCode("LoanPrices")
					   .WithMessage(p => "The 'MonthFee' field is required.");
			   });

			RuleForEach(x => x.LoanPrices)
			 .ChildRules(loanPrices =>
			 {
				 loanPrices.RuleFor(p => p.MonthFeeExcludingTaxes)
					 .InclusiveBetween(0, double.MaxValue)
					 .WithErrorCode("LoanPrices")
					 .WithMessage(p => "The 'MonthFeeExcludingTaxes' field must be a double value.");
			 });

			RuleForEach(x => x.LoanPrices)
			   .ChildRules(loanPrices =>
			   {
				   loanPrices.RuleFor(p => p.DebitInterest)
					   .NotEmpty()
					   .WithErrorCode("LoanPrices")
					   .WithMessage(p => "The 'DebitInterest' field is required.");
			   });

			RuleForEach(x => x.LoanPrices)
			   .ChildRules(loanPrices =>
			   {
				   loanPrices.RuleFor(p => p.EffectiveInterest)
					   .NotEmpty()
					   .WithErrorCode("LoanPrices")
					   .WithMessage(p => "The 'EffectiveInterest' field is required.");
			   });

			RuleForEach(x => x.LoanPrices)
			   .ChildRules(loanPrices =>
			   {
				   loanPrices.RuleFor(p => p.TotalAmountToBePaid)
					   .NotEmpty()
					   .WithErrorCode("LoanPrices")
					   .WithMessage(p => "The 'TotalAmountToBePaid' field is required.");
			   });

			RuleForEach(x => x.LoanPrices)
			   .ChildRules(loanPrices =>
			   {
				   loanPrices.RuleForEach(p => p.ServiceRates)
				   .ChildRules(serviceRates =>
				   {
					   serviceRates.RuleFor(p => p.RateGross)
						   .NotNull()
						   .WithErrorCode("ServiceRates")
						   .WithMessage(p => "The 'RateGross' field is required.");
				   });
			   });

			RuleForEach(x => x.LoanPrices)
			   .ChildRules(loanPrices =>
			   {
				   loanPrices.RuleForEach(p => p.ServiceRates)
				   .ChildRules(serviceRates =>
				   {
					   serviceRates.RuleFor(p => p.RateNet)
						   .NotNull()
						   .WithErrorCode("ServiceRates")
						   .WithMessage(p => "The 'RateNet' field is required.");
				   });
			   });

			RuleForEach(x => x.LoanPrices)
			   .ChildRules(loanPrices =>
			   {
				   loanPrices.RuleForEach(p => p.ServiceRates)
				   .ChildRules(serviceRates =>
				   {
					   serviceRates.RuleFor(p => p.ServiceName)
						   .NotEmpty()
						   .WithErrorCode("ServiceRates")
						   .WithMessage(p => "The 'ServiceName' field is required.");
				   });
			   });

			// SalePrices
			RuleForEach(x => x.SalePrices)
			   .ChildRules(salePrices =>
			   {
				   salePrices.RuleFor(p => p.PricingId)
					   .NotEmpty()
					   .WithErrorCode("SalePrices")
					   .WithMessage(p => "The 'PricingId' field is required.");
			   });
		}
	}

Y estas son las entidades usadas:

    public class PricingCreateCommand : PricingCommandBase
	{
        public PricingCreateCommand(List<PricingCampaignCommand> pricings,
                                    List<SalePriceCommand> salePrices,
                                    List<LoanPriceCommand> loanPrices,
                                    string marketplaceId,
                                    List<string> secondaryMarketplaces,
                                    string defaultPricingId, bool customization = false):base(marketplaceId, secondaryMarketplaces)
        {
            Pricings = pricings;
            SalePrices = salePrices;
            LoanPrices = loanPrices;
            DefaultPricingId = defaultPricingId;
			Customization = customization;
		}
                
        /// <summary>
        /// Pricing selected
        /// </summary>        
        public string DefaultPricingId { get; internal set; }
        
    }

	public class PricingModifyCommand : PricingCommandBase
	{
        /// <summary>
        /// Const
        /// </summary>
        /// <param name="pricings"></param>
        /// <param name="salePrices"></param>
        /// <param name="loanPrices"></param>
        /// <param name="marketplaceId"></param>
        /// <param name="secondaryMarketplaces"></param>
        /// <param name="customization"></param>
        public PricingModifyCommand(List<PricingCampaignCommand> pricings,
                                    List<SalePriceCommand> salePrices,
                                    List<LoanPriceCommand> loanPrices, string marketplaceId, List<string> secondaryMarketplaces, bool customization = false):base(marketplaceId,secondaryMarketplaces)
        {
            Pricings = pricings;
            SalePrices = salePrices;
            LoanPrices = loanPrices;
			Customization = customization;
		}  	    
        
    }