internal protected virtual List<CampaignGroupSubmission> GetCampaignGroupsReal(int submissionId, int countryDelegationId)
{
    List<CampaignGroupSubmission> campaignsGroupsSQL;

    try
    {
        campaignsGroupsSQL = _campaignGroupRepository.GetCampaignGroupSubmissionBySubmissionId(submissionId, countryDelegationId).ToList();
    }
    catch (Exception ex)
    {
        _plasmaLogger.WriteLog(submissionId.ToString(), LogCodes.Error, "", $"Error GetCampaignGroupSubmissionBySubmissionId", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
        throw;
    }

    return campaignsGroupsSQL;
}