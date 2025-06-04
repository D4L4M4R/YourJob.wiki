_processFeedCampaign = new ProcessFeedCampaign(
    _campaignRepository.Object,
    _plasmaLogger.Object,
    _countryDelegationRepository.Object,
    _campaignCosmosDBServices.Object,
    _campaignGroupRepository.Object,
    _campaignParentRepository.Object,
    _campaignOfferRepository.Object,
    _flatFileCosmosDBServices.Object,
    _serviceSettings.Object,
    _mailsService.Object,
    _configuration.Object,
    _serviceBusMessageRepository.Object,
    _batchRepository.Object,
    _httpClientFactory.Object,
    _serviceBusGeneric.Object,
    _batchServiceBusSender.Object
);
