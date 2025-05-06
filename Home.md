private BookingService GetSut()
{
    return new BookingService(
        mockServiceSettings.Object,
        mockPartnerSettings.Object,
        mockLogger.Object,
        mockMapper.Object,
        mockOrdersRepository.Object,
        mockCampaignRepository.Object,
        mockOmegaServiceCommunicator.Object,
        mockMasterDataService.Object,
        mockPartnerService.Object
    );
}
