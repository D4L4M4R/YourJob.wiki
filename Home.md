public class TestCampaignGroupCountryDelegationSQL : CampaignGroupCountryDelegationSQL
{
    public bool CancelCalled { get; private set; }

    public override void CancelSoldWithError()
    {
        CancelCalled = true;
    }
}

public class TestRequestSQL : RequestSQL
{
    public bool OpenCalled { get; private set; }

    public override void Open()
    {
        OpenCalled = true;
    }
}
