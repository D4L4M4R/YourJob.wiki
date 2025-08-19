public override async Task<bool> SendRequestToMarketplaceAsync()
{
    // build sellerId, adId, baseUrl, imageUris, etc. as you already do...

    var result = await _imagesService.SendImages(
        _httpClient,
        _campaign?.Id,        // use whatever you pass as campaignId
        sellerId,
        adId,
        baseUrl,
        imageUris);

    var ok = result != null && result.Count > 0;   // <-- CRITERIA CHANGE

    if (!ok)
    {
        Errors.Add(new Error
        {
            ErrorType = Error.Type.Error,
            Message = "No image IDs were returned by the marketplace."
        });
    }

    return ok;
}


public override async Task<bool> ReadInformation()
{
    var i18n = _campaign?.I18NItems?.FirstOrDefault();
    var car  = i18n?.Car;

    var hasMain  = car?.Images != null && car.Images.Any();
    var hasOther = car?.OtherImages != null && car.OtherImages.Any();

    if (!hasMain && !hasOther)                // <-- CRITERIA CHANGE
    {
        Errors.Add(new Error
        {
            ErrorType = Error.Type.Error,
            Message = "Campaign contains no images."
        });
        return false;                          // <-- IMPORTANT for your test
    }

    // ...your existing logic to prepare URIs, etc.
    return true;
}
