
  Message: 
System.NullReferenceException : Object reference not set to an instance of an object.

  Stack Trace: 
CacheEntryExtensions.SetOptions(ICacheEntry entry, MemoryCacheEntryOptions options)
CacheExtensions.Set[TItem](IMemoryCache cache, Object key, TItem value, MemoryCacheEntryOptions options)
CampaignValidationService.GetTenantsForValidateValuesAsync(String owner, String countrySource, String marketplaceId, String originTenant, String destinationTenant) line 388
CampaignValidationService.ValidateMarketplaceIdsAsync(String marketplaceId, String countrySource, String owner, List`1 secondaryMarketplaces, List`1 secondaryErrors, List`1 primaryError) line 98
CampaignValidationServiceTest_L0.ValidateMarketplaceIdsAsync_WhenMainDelegationNotFound_ShouldLogErrorAndAddToPrimaryError() line 63
--- End of stack trace from previous location ---