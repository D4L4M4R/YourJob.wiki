    public class CountryDelegationUpdateCommandValidator : AbstractValidator<CountryDelegationUpdateCommand>
    {
        public CountryDelegationUpdateCommandValidator()
        {
			
            RuleFor(c => c.AwsAccessKeyId)
                .NotEmpty()
				.When(p=>p.IsAmz)
                .WithErrorCode("AwsAccessKeyId")
                .WithMessage("AwsAccessKeyId mandatory with amz type");

			RuleFor(c => c.MWSAuthToken)
				.NotEmpty()
				.When(p => p.IsAmz)
				.WithErrorCode("MWSAuthToken")
				.WithMessage("MWSAuthToken mandatory with amz type");

			RuleFor(c => c.SellerId)
				.NotEmpty()
				.When(p => p.IsAmz)
				.WithErrorCode("SellerId")
				.WithMessage("SellerId mandatory with amz type");

			RuleFor(c => c.SecretKey)
				.NotEmpty()
				.When(p => p.IsAmz)
				.WithErrorCode("SecretKey")
				.WithMessage("SecretKey mandatory with amz type");

			RuleFor(c => c.AmzPayAwsAccessKeyId)
				.NotEmpty()
				.When(p => p.IsAmz)
				.WithErrorCode("AmzPayAwsAccessKeyId")
				.WithMessage("AmzPayAwsAccessKeyId mandatory with amz type");

			RuleFor(c => c.AmzPayClientId)
				.NotEmpty()
				.When(p => p.IsAmz)
				.WithErrorCode("AmzPayClientId")
				.WithMessage("AmzPayClientId mandatory with amz type");

			RuleFor(c => c.AmzPaySellerId)
				.NotEmpty()
				.When(p => p.IsAmz)
				.WithErrorCode("AmzPaySellerId")
				.WithMessage("AmzPaySellerId mandatory with amz type");

			RuleFor(c => c.AmzPaySecretKey)
				.NotEmpty()
				.When(p => p.IsAmz)
				.WithErrorCode("AmzPaySecretKey")
				.WithMessage("AmzPaySecretKey mandatory with amz type");
		}
    }


    public class CountryDelegationInsertCommandValidator : AbstractValidator<CountryDelegationInsertCommand>
	{
		public CountryDelegationInsertCommandValidator()
		{

			RuleFor(c => c.MarketplaceDelegationId)
				.NotEmpty()
				.WithErrorCode("MarketplaceDelegationId")
				.WithMessage("MarketplaceDelegationId mandatory");

			RuleFor(c => c.MarketplaceDelegationId)
				.Must(x => int.TryParse(x, out var val) && val > 0)
				.WithErrorCode("MarketplaceDelegationId")
				.WithMessage("MarketplaceDelegationId invalid value");

			RuleFor(c => c.AwsAccessKeyId)
				.NotEmpty()
				.When(p => p.IsAmz)
				.WithErrorCode("AwsAccessKeyId")
				.WithMessage("AwsAccessKeyId mandatory with amz type");

			RuleFor(c => c.MWSAuthToken)
				.NotEmpty()
				.When(p => p.IsAmz)
				.WithErrorCode("MWSAuthToken")
				.WithMessage("MWSAuthToken mandatory with amz type");

			RuleFor(c => c.SellerId)
				.NotEmpty()
				.When(p => p.IsAmz)
				.WithErrorCode("SellerId")
				.WithMessage("SellerId mandatory with amz type");

			RuleFor(c => c.SecretKey)
				.NotEmpty()
				.When(p => p.IsAmz)
				.WithErrorCode("SecretKey")
				.WithMessage("SecretKey mandatory with amz type");

			RuleFor(c => c.AmzPayAwsAccessKeyId)
				.NotEmpty()
				.When(p => p.IsAmz)
				.WithErrorCode("AmzPayAwsAccessKeyId")
				.WithMessage("AmzPayAwsAccessKeyId mandatory with amz type");

			RuleFor(c => c.AmzPayClientId)
				.NotEmpty()
				.When(p => p.IsAmz)
				.WithErrorCode("AmzPayClientId")
				.WithMessage("AmzPayClientId mandatory with amz type");

			RuleFor(c => c.AmzPaySellerId)
				.NotEmpty()
				.When(p => p.IsAmz)
				.WithErrorCode("AmzPaySellerId")
				.WithMessage("AmzPaySellerId mandatory with amz type");

			RuleFor(c => c.AmzPaySecretKey)
				.NotEmpty()
				.When(p => p.IsAmz)
				.WithErrorCode("AmzPaySecretKey")
				.WithMessage("AmzPaySecretKey mandatory with amz type");
		}
	}