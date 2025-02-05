try
{
    mutex.WaitOne();
    operationIds = _campaignRepository.UpdateMarketplaceImages(command.CampaignSQL.CampaignGroupId, command.CampaignSQL.Id, command.MarketplaceId, command.CampaignSQL.OwnerCountryCode);
    await UpdateInCosmos(command);
}
catch (Exception ex)
{
    _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, errorDescription: $"Error updating image: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
    throw;
}
finally
{
    mutex.ReleaseMutex();
}