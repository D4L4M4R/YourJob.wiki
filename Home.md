public async Task<PartnerOrderResponseModel> CallProcessOrderPartnerAsync(OrderDocument order, CampaignDocument campaign, string tenant, bool useMapping = true)
    {
        return await base.ProcessOrderPartnerAsync(order, campaign, tenant, useMapping);
    }