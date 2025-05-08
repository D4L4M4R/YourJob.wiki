					if (orderOmegaModel?.CustomerInfo?.StreetType != null)
					{
						orderOmegaModel.CustomerInfo.StreetType = string.IsNullOrWhiteSpace(traslatedStreetType) ? (campaign.CountrySourceParsed == "ES" ? streetTypeDefaultValueES : orderOmegaModel.CustomerInfo.StreetType) : traslatedStreetType;
					}
					if (orderOmegaModel?.CustomerInfo?.Occupation != null)
					{
						orderOmegaModel.CustomerInfo.Occupation = string.IsNullOrWhiteSpace(traslatedOcupation) ? (campaign.CountrySourceParsed == "ES" ? occupationDefaultValueES : orderOmegaModel.CustomerInfo.Occupation) : traslatedOcupation;
					}
					if (orderOmegaModel?.CustomerInfo?.Gender != null)
					{
						orderOmegaModel.CustomerInfo.Gender = string.IsNullOrWhiteSpace(traslatedGender) ? orderOmegaModel.CustomerInfo.Gender : traslatedGender;
					}
					if (orderOmegaModel?.CustomerInfo?.Nationality != null)
					{
						orderOmegaModel.CustomerInfo.Nationality = string.IsNullOrWhiteSpace(traslatedNationality) ? orderOmegaModel.CustomerInfo.Nationality : traslatedNationality;
					}