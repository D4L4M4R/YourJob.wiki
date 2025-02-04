

	public class ImageUpdateCommandValidator : ImageBaseCommandValidator<ImageUpdateCommand>
    {
		private readonly IHttpClientFactory httpClientFactory;
		private readonly IPlasmaLogger plasmaLogger;
		private readonly IOptions<ServiceSettings> serviceSettings;

		public ImageUpdateCommandValidator(IHttpClientFactory httpClientFactory, IPlasmaLogger plasmaLogger, IOptions<ServiceSettings> serviceSettings)
		{	
			this.httpClientFactory = httpClientFactory;
			this.plasmaLogger = plasmaLogger;
			this.serviceSettings = serviceSettings;
			DoValidations();
		}
		private void DoValidations()
		{
			RuleFor(i => i.Campaign)
				.NotNull()
				.WithErrorCode("Campaign")
				.WithMessage("Campaign doesn't exists");

			RuleFor(i => i.CampaignSQL)
				.Must(p => p.IsPublished)
				.When(p => p != null)
				.WithErrorCode("CampaignSQL")
				.WithMessage("Campaign must be in a published status");

			RuleFor(i => i.CampaignSQL)
				.NotNull()
				.WithErrorCode("CampaignSQL")
				.WithMessage("Campaign doesn't exists");


			RuleFor(i => i.Images)
			   .NotNull()
			   .WithErrorCode("Images")
			   .WithMessage("Images must be included");

			RuleForEach(c => c.AllImages).SetValidator(new ImageCommandValidator(httpClientFactory, plasmaLogger, serviceSettings));			
		}	
		
	}

	public class ImageCommandValidator : AbstractValidator<ImageCommand>
	{
		private readonly IPlasmaLogger _plasmaLogger;
		private readonly IOptions<ServiceSettings> _serviceSettings;
		private readonly IHttpClientFactory _httpClientFactory;

		public ImageCommandValidator(IHttpClientFactory httpClientFactory, IPlasmaLogger plasmaLogger, IOptions<ServiceSettings> serviceSettings)
		{
			_plasmaLogger = plasmaLogger;
			_serviceSettings = serviceSettings;
			_httpClientFactory = httpClientFactory;

			RuleFor(p => p.UrlCountry)
				.MustAsync(async (url, cancellation) => await IsValidUrlAsync(url))
				.When(p=>!string.IsNullOrWhiteSpace(p.UrlCountry))
				.WithMessage(i => $"The image '{i.CountryImageId}' has an invalid URL");
		}

		private async Task<bool> IsValidUrlAsync(string url)
		{
			try
			{
				Console.WriteLine($"Validation {url}");
				if (_serviceSettings.Value.SendServiceBusMessage)
				{
					var httpClient = _httpClientFactory.CreateClient(InfrastructureConstants.ReadImagesClient);
					using HttpResponseMessage response = await httpClient.GetAsync(new Uri(url));
					return response.IsSuccessStatusCode;
				}
				return true;
			}
			catch (Exception ex)
			{
				_plasmaLogger.WriteLog("", LogCodes.Warning, string.Empty, errorDescription: $"Error processing image {url}.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				return false;
			}
		}	
	}
	
	
Pero cuando en el Handler se llama a esto:

	var imagesUpdateCommand = new ImageUpdateCommand(imagesCommand, otherImagesCommand, command.CampaignSQL, command.CampaignCosmos);
	resultValidation = await _imagesModifyValidator.ValidateAsync(imagesUpdateCommand);
	if (!resultValidation.IsValid)
	{
		return await Task.FromResult(new CommandResult<UpdateMarketplaceImagesResult>(resultValidation.Errors.Select(e => new CommandError(e.ErrorCode, e.PropertyName, e.ErrorMessage))));
	}
				
Me devuelve resultValidation.IsValid a true

imagesCommand es de tipo List<ImageCommand> y tiene una imagen con la propiedad UrlCountry="invalidUrl"

y otherImagesCommand

es de tipo List<ImageCommand> y tiene 3 imagenes con la propiedad UrlCountry="invalidUrl"

por qué no salta la regla de ImageCommandValidator con el mensaje "The image '{i.CountryImageId}' has an invalid URL"?