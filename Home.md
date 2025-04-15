![image](https://github.com/user-attachments/assets/ad934da1-ac4b-4dac-800d-bcc76e1441c1)

var groupedByMarketplace = erroredRequestRetry
    .GroupBy(x => x.marketplaceId);

foreach (var group in groupedByMarketplace)
{
    var marketplaceId = group.Key;
    var campaignsId = group.Select(x => x.Id).ToList();
    var errorType = group.First().Error; // Asumiendo que todos tienen el mismo errorType en el grupo

    var result = GetErroredRequests(campaignsId, marketplaceId, errorType);

    // Puedes hacer algo con el resultado aquí
}
