Según SonasQube:

En el método 
public async Task<PartnerOrderResponseModel> CreateOrder(OrderCreateCommand orderCreateCommand)
no está cubierto lo siguiente:
- throw new OmegaValidationException("Wrong campaign", nameof(campaign), "Campaign not found");
- orderCreateCommand.SetCampaignMarketplaceId(campaign.MarketplaceId);
- orderCreateCommand.SetCountrySource(campaign.CountrySourceParsed);
- throw new InvalidOperationException($"Partner {orderCreateCommand.MarketplaceId} doesn't exist");
-
  CreateOrderInternally(orderCosmos);
  return null;

En el método
protected internal virtual MappingDictionary GetMasterData(string originTenant, string destinationTenant)
no está cubierto lo siguiente:
- throw new ArgumentException("Wrong data parameter", nameof(originTenant));
-
			catch (TenantNotConfiguratedException ex)
			{
				_logService.WriteLog("", LogCodes.Error, errorDescription: $"Error 'TenantNotConfiguratedException' when getting master data with origin tenanat: {originTenant} and destination tennat: {destinationTenant}. ", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
			catch (Exception ex)
			{
				_logService.WriteLog("", LogCodes.Error, errorDescription: $"Error getting master data with origin tenanat: {originTenant} and destination tennat: {destinationTenant}. ", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}

En el método
public async Task<PartnerOrderResponseModel> CreateOrder(BookingCreateCommand bookingCreateCommand)
no está cubierto lo siguiente:
- throw new OmegaValidationException("Wrong campaign", nameof(campaign), "Campaign not found");
- throw new InvalidOperationException($"Partner {bookingCreateCommand.MarketplaceId} doesn't exist");
- 
  CreateOrderInternally(orderCosmos);
  return null;

El método 
public OrderDocument GetOrderByIdMarketplaceId(string marketplaceOrderId, string marketplaceId)
no está cubierto

El método
public OrderDocument GetOrderById(bool omegaId, string id, string countrySource)
no está cubierto

El método
public OrderDocument GetOrderByInternalIdCountrySource(string operationId, string countrySource)
no está cubierto

El método
public List<OrderDocument> GetOrdersByLastUpdate(DateTime aux, string countrySource)
no está cubierto

El método
public async Task ChangeMarketplaceId(string omegaId, string mkId)
no está cubierto


¿Esto te vale?