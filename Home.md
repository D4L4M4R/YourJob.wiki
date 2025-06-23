        internal virtual async Task<List<AmzPaySettlementsReportViewModel>> GetViewAmzPaySettlementsReportWithContext(SQLContext _dbContext, int countryDelegationId, DateTime fromDate, DateTime toDate)
        {
            List<AmzPaySettlementsReportViewModel> results;

            results = await _dbContext.AmzPaySettlemetsReportView
                .Where(x => x.CountryDelegationId == countryDelegationId
                && x.TransactionPostedDate != null
                && DateTime.Parse(x.TransactionPostedDate) >= fromDate
                && DateTime.Parse(x.TransactionPostedDate) <= toDate).
                Select(x => new AmzPaySettlementsReportViewModel()
                {
                    CountryDelegationId = x.CountryDelegationId,
                    SettlementId = x.SettlementId,
                    SettlementStartDate = x.SettlementStartDate,
                    SettlementEndDate = x.SettlementEndDate,
                    TransactionType = x.TransactionType
                })
                .ToListAsync();

            return results;
        }