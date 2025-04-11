public async Task<Omega.Business.PagedResult<CampaignErroredData>> GetCampaignsErrored(CampaignsErroredQueryCommand command)
{
    Omega.Business.PagedResult<CampaignErroredData> result = null;

    if (command != null && command.PageNumber.HasValue && command.PageSize.HasValue)
    {
        ValidateCampaignsErroredQuery(command);

        try
        {
            result = await _campaignRepository.GetCampaignsErrored(command.PageSize.Value, command.PageNumber.Value, command.CountryCode, command.CampaignStatus);
        }
        catch (Exception ex)
        {
            _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, errorDescription: $"Getting from SQL campaigns errored {ex.Message} {ex.InnerException?.Message}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
            throw;
        }
    }

    return result;
}

private void ValidateCampaignsErroredQuery(CampaignsErroredQueryCommand command)
{
    var result = _campaignsErroredQueryValidator.Validate(command);
    if (!result.IsValid)
    {
        throw new Infrastructure.Exceptions.ValidationException(result);
    }

}