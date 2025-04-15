![image](https://github.com/user-attachments/assets/ad934da1-ac4b-4dac-800d-bcc76e1441c1)

            switch (errorType)
            {
                case "PublishingError":
                    data = data.Where(s => s.CampaignGroupCountryDelegation.PublicationStatus == errorType
                                            && s.Request.RequestType == RequestTypeEnum.SubmitCampaign);

                    break;
                case "CancelError":
                    data = data.Where(s => s.CampaignGroupCountryDelegation.PublicationStatus == errorType
                                            && s.Request.RequestType == RequestTypeEnum.CancelCampaign);

                    break;
                case "SoldWithError":
                    data = data.Where(s => s.CampaignGroupCountryDelegation.SoldWithError);
                    break;
            }

    public enum RequestErrorTypeEnum
    {
        PublishingError,
        CancelError,
        SoldWithError
    }

Severity	Code	Description	Project	File	Line	Suppression State
Error (active)	CS0426	The type name 'PublishingError' does not exist in the type 'RequestErrorTypeEnum'	RepositorySQLServer	C:\Projects\Omega-API\Plasma2API\RepositorySQLServer\Repositories\RequestRepository.cs	72	
