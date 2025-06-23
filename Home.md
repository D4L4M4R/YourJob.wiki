internal virtual async Task<List<AmzPaySettlementsReportViewModel>> GetViewAmzPaySettlementsReportWithContext(
    SQLContext _dbContext,
    int countryDelegationId,
    DateTime fromDate,
    DateTime toDate)
{
    return (await _dbContext.AmzPaySettlemetsReportView
        .Where(x => x.CountryDelegationId == countryDelegationId && x.TransactionPostedDate != null)
        .ToListAsync())
        .Where(x =>
            DateTime.TryParse(x.TransactionPostedDate, out var parsedDate) &&
            parsedDate >= fromDate && parsedDate <= toDate)
        .Select(x => new AmzPaySettlementsReportViewModel
        {
            CountryDelegationId = x.CountryDelegationId,
            SettlementId = x.SettlementId,
            SettlementStartDate = x.SettlementStartDate,
            SettlementEndDate = x.SettlementEndDate,
            TransactionType = x.TransactionType
        })
        .ToList();
}
