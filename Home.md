public void ValidateErroredRequestRetry(List<CampaignErroredRequestData> erroredRequestRetry)
{
    if (erroredRequestRetry == null || !erroredRequestRetry.Any())
        throw new ArgumentException("La lista de errores está vacía o es nula.");

    var invalidErrors = erroredRequestRetry
        .Where(x => !Enum.TryParse<RequestErrorTypeEnum>(x.Error, ignoreCase: false, out _))
        .ToList();

    if (invalidErrors.Any())
    {
        var invalidValues = string.Join(", ", invalidErrors.Select(x => x.Error));
        throw new ArgumentException($"Los siguientes errores no son válidos: {invalidValues}");
    }

    var invalidIds = erroredRequestRetry.Where(x => x.Id <= 0).ToList();
    if (invalidIds.Any())
    {
        throw new ArgumentException("Hay elementos con Id igual o menor que 0.");
    }

    var invalidMarketplaces = erroredRequestRetry.Where(x => string.IsNullOrWhiteSpace(x.marketplaceId)).ToList();
    if (invalidMarketplaces.Any())
    {
        throw new ArgumentException("Hay elementos con marketplaceId nulo o vacío.");
    }
}
