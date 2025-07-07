  it('should return false for leaseDisabled when global info is false', () => {
    const cfg = new CampaignMarketplaceDetailConfig(mockDetail, false, true, true);
    cfg.leaseAvailableChecked = true;
    expect(cfg.leaseDisabled).toBeFalse();
  });

  it('should return false for leaseDisabled when global info is true but not checked', () => {
    const cfg = new CampaignMarketplaceDetailConfig(mockDetail, true, true, true);
    cfg.leaseAvailableChecked = true;
    cfg.leaseGlobalInfoChecked = false;
    expect(cfg.leaseDisabled).toBeFalse();
  });

  it('should return true for leaseDisabled when global info is true and checked', () => {
    const cfg = new CampaignMarketplaceDetailConfig(mockDetail, true, true, true);
    cfg.leaseAvailableChecked = true;
    cfg.leaseGlobalInfoChecked = true;
    expect(cfg.leaseDisabled).toBeTrue();
  });

  it('should return false for saleDisabled when global info is false', () => {
    const cfg = new CampaignMarketplaceDetailConfig(mockDetail, true, true, false);
    cfg.saleAvailableChecked = true;
    expect(cfg.saleDisabled).toBeFalse();
  });

  it('should return false for saleDisabled when global info is true but not checked', () => {
    const cfg = new CampaignMarketplaceDetailConfig(mockDetail, true, true, true);
    cfg.saleAvailableChecked = true;
    cfg.saleGlobalInfoChecked = false;
    expect(cfg.saleDisabled).toBeFalse();
  });

  it('should return true for saleDisabled when global info is true and checked', () => {
    const cfg = new CampaignMarketplaceDetailConfig(mockDetail, true, true, true);
    cfg.saleAvailableChecked = true;
    cfg.saleGlobalInfoChecked = true;
    expect(cfg.saleDisabled).toBeTrue();
  });

  it('should return false for loanDisabled when global info is false', () => {
    const cfg = new CampaignMarketplaceDetailConfig(mockDetail, true, false, true);
    cfg.loanAvailableChecked = true;
    expect(cfg.loanDisabled).toBeFalse();
  });

  it('should return false for loanDisabled when global info is true but not checked', () => {
    const cfg = new CampaignMarketplaceDetailConfig(mockDetail, true, true, true);
    cfg.loanAvailableChecked = true;
    cfg.loanGlobalInfoChecked = false;
    expect(cfg.loanDisabled).toBeFalse();
  });

  it('should return true for loanDisabled when global info is true and checked', () => {
    const cfg = new CampaignMarketplaceDetailConfig(mockDetail, true, true, true);
    cfg.loanAvailableChecked = true;
    cfg.loanGlobalInfoChecked = true;
    expect(cfg.loanDisabled).toBeTrue();
  });
});
