if (result != null)
    {
        result.MarketplaceId = Encrypter.Decrytp(result.MarketplaceId);

        // Aquí haces el Split en memoria
        foreach (var restriction in result.Restrictions)
        {
            if (restriction.CustomAttributes?.Count == 1)
            {
                restriction.CustomAttributes = restriction.CustomAttributes[0]?
                    .Split(',', System.StringSplitOptions.RemoveEmptyEntries)
                    .Select(attr => attr.Trim())
                    .ToList();
            }
        }
    }
