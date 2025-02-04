        private Mock<UpdateMarketplaceImagesCommandHandler> InitSut(
            Mock<ICampaignCosmosDBServices> _campaignCosmosDBServicesParam = null,
            Mock<IValidator<UpdateMarketplaceImagesCommand>> _genericValidatorParam = null,
            Mock<IValidator<ImageCreateCommand>> _imagesCreateValidatorParam = null,
            Mock<ICampaignImagesService> _campaignImagesServiceParam = null,
            Mock<IValidator<ImageUpdateCommand>> _imagesModifyValidatorParam = null,
            Mock<IImageHelper> _imageHelperParam = null,
            Mock<IOptions<AzureStorageConfig>> _azureStorageConfigParam = null)
        {
            var sut = new Mock<UpdateMarketplaceImagesCommandHandler>(
                (_genericValidatorParam != null ? _genericValidatorParam.Object : _genericValidator.Object),
                (_imagesCreateValidatorParam != null ? _imagesCreateValidatorParam.Object : _imagesCreateValidator.Object),
                (_imagesModifyValidatorParam != null ? _imagesModifyValidatorParam.Object : _imagesModifyValidator.Object),
                _campaignRepository.Object,
                (_campaignCosmosDBServicesParam != null ? _campaignCosmosDBServicesParam.Object : _campaignCosmosDBServices.Object),
                _plasmaLogger.Object,
                _mapper.Object,
                (_campaignImagesServiceParam != null ? _campaignImagesServiceParam.Object : _campaignImagesService.Object),
                (_imageHelperParam != null ? _imageHelperParam.Object : _imageHelper.Object),
                (_azureStorageConfigParam != null ? _azureStorageConfigParam.Object : _azureStorageConfig.Object))
            {
                CallBase = true
            };

            return sut;
        }