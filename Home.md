var campaignSQL = _fixture.Build<SimplyCampaignSQL>()
    .With(c => c.ValidationStatus, CampaignStatus.Created.ToString()) // Paso 1: ValidationStatus debe ser "Created"
    .With(c => c.SimplyCampaignGroupCountryDelegations, new List<SimplyCampaignSQL.SimplyCampaignGroupCountryDelegation>
    {
        new SimplyCampaignSQL.SimplyCampaignGroupCountryDelegation
        {
            PublicationStatus = CampaignMarketplaceStatus.Published.ToString() // Paso 2: Agregar un Published
        }
    })
    .Create();
