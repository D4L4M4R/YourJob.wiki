var rawData = await _dbContext.AmzPaySettlemetsReportView
    .Where(a => a.CountryDelegationId == countryDelegationId && a.TransactionPostedDate != null)
    .ToListAsync();

return rawData
    .Where(a =>
        DateTime.TryParse(a.TransactionPostedDate, out var postedDate) &&
        postedDate >= fromDate && postedDate <= toDate
    )
    .ToList();
