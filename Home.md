public class TestCampaignGroupCountryDelegationSQL : CampaignGroupCountryDelegationSQL
{
    public override void CancelSoldWithError()
    {
        CancelCalled = true;
    }

    public bool CancelCalled { get; private set; }
}
