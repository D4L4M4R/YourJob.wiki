He ajustado el test que me has pasado porque no estaba bien:

        [Fact]
        public void UpdateCosmosCampaign_ShouldUpdateSuccessfully()
        {
            //Arrange
            var command = GetCampaignModelModification();
            var campaign = GetCampaign();

            var cServiceCustom = GetDefaultCampaignService();

			//Act            
            cServiceCustom.Object.UpdateCosmosCampaign(command, campaign);

            //Assert
            campaign.Category.Should().Be(command.Category);
            campaign.ConditionType.Should().Be(command.ConditionType);
            campaign.Currency.Should().Be(command.Currency);
            campaign.FirstRegistrationDate.Should().Be(string.IsNullOrEmpty(command.FirstRegistrationDate) ? new Nullable<DateTime>() : DateTime.Parse(command.FirstRegistrationDate));
            campaign.Location.Should().Be(command.Location);
            campaign.Mileage.Should().Be(command.Mileage);
            campaign.MileageUnitOfMeasure.Should().Be(command.MileageUnitOfMeasure);
            campaign.PartnerBrand.Should().Be(command.PartnerBrand);
            campaign.PartnerLogo.Should().Be(command.PartnerLogo);
            campaign.PreviousOwnerCount.Should().Be(command.PreviousOwnerCount);
            campaign.SubconditionType.Should().Be(command.SubconditionType);
            campaign.Vat.Should().Be(command.Vat);
            campaign.YearFirstRegistration.Should().Be(command.YearFirstRegistration);
            campaign.WarrantyDuration.Should().Be(command.WarrantyDuration);
            campaign.WarrantyDurationUnitOfMeasure.Should().Be(command.WarrantyDurationUnitOfMeasure);
        }

Este es el método que está testeando:

		internal protected virtual void UpdateCosmosCampaign(CampaignModelModificationDTO campaignModel, Campaign campaignCosmos)
		{
			campaignCosmos.Category = campaignModel.Category;
			campaignCosmos.ConditionType = campaignModel.ConditionType;
			campaignCosmos.Currency = campaignModel.Currency;
			campaignCosmos.FirstRegistrationDate = string.IsNullOrEmpty(campaignModel.FirstRegistrationDate) ? new Nullable<DateTime>() : DateTime.Parse(campaignModel.FirstRegistrationDate);
			campaignCosmos.Location = campaignModel.Location;
			campaignCosmos.Mileage = campaignModel.Mileage;
			campaignCosmos.MileageUnitOfMeasure = campaignModel.MileageUnitOfMeasure;
			campaignCosmos.PartnerBrand = campaignModel.PartnerBrand;
			campaignCosmos.PartnerLogo = campaignModel.PartnerLogo;
			campaignCosmos.PreviousOwnerCount = campaignModel.PreviousOwnerCount;
			campaignCosmos.SubconditionType = campaignModel.SubconditionType;
			campaignCosmos.Vat = campaignModel.Vat;
			campaignCosmos.YearFirstRegistration = campaignModel.YearFirstRegistration;
			campaignCosmos.WarrantyDuration = campaignModel.WarrantyDuration;
			campaignCosmos.WarrantyDurationUnitOfMeasure = campaignModel.WarrantyDurationUnitOfMeasure;
			//I18Items
			foreach (var i18nItemsMoodel in campaignModel.I18NItems)
			{
				var i18nItems = campaignCosmos.I18NItems.SingleOrDefault(x => x.Locale == i18nItemsMoodel.Locale);
				if (i18nItems == null)
				{
					continue;
				}
				_mapper.Map(i18nItemsMoodel, i18nItems);
			}
		}

Necesito añadir al final de mi test, los assert necesarios para cubrir el foreach del método