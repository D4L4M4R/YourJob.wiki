[Fact]
        public async Task UpdateSQLCampaign_ShouldUpdateSuccessfully()
        {
            var command = new CampaignCommand
            {
                CampaignGroupId = 1,
                PlateNumber = "1234ABC",
                Category = "TestCat",
                UsedCar = true,
                Sold = false
            };

            var campaignGroup = new CampaignGroupSQL(Mock.Of<CarSQL>(), "", true, false, "", "");

            _campaignRepository.Setup(r => r.GetCampaignGroupById(command.CampaignGroupId.Value))
                .ReturnsAsync(campaignGroup);

            await _service.UpdateSQLCampaign(command);

            campaignGroup.PlateNumber.Should().Be(command.PlateNumber);
            campaignGroup.Category.Should().Be(command.Category);
            campaignGroup.UsedCar.Should().Be(command.UsedCar);
        }

        [Fact]
        public async Task UpdateCosmosCampaign_ShouldUpdateSuccessfully()
        {
            var command = new CampaignCommand { CampaignOmegaId = "OMEGA123" };
            var campaign = new Campaign { CampaignOmegaId = "OMEGA123" };

            _campaignRepository.Setup(r => r.GetSimplyCampaignByOmegaId(command.CampaignOmegaId))
                .ReturnsAsync(campaign);

            await _service.UpdateCosmosCampaign(command);

            _campaignRepository.Verify(r => r.UpdateCosmosCampaign(It.Is<Campaign>(c => c.CampaignOmegaId == command.CampaignOmegaId)), Times.Once);
        }