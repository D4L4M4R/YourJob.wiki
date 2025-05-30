        [Fact]
        public async Task UpdateSQLCampaign_ShouldCallRepositoryWithMappedCampaign()
        {
            var command = new CampaignCommand();
            var campaign = new Campaign();

            _mapper.Setup(m => m.Map<Campaign>(command)).Returns(campaign);
            _campaignRepository.Setup(r => r.UpdateCampaign(campaign)).Returns(Task.CompletedTask);

            await _service.UpdateSQLCampaign(command);

            _campaignRepository.Verify(r => r.UpdateCampaign(campaign), Times.Once);
        }

        [Fact]
        public async Task UpdateCosmosCampaign_ShouldCallRepositoryWithMappedCampaign()
        {
            var command = new CampaignCommand();
            var campaign = new Campaign();

            _mapper.Setup(m => m.Map<Campaign>(command)).Returns(campaign);
            _campaignRepository.Setup(r => r.UpdateCosmosCampaign(campaign)).Returns(Task.CompletedTask);

            await _service.UpdateCosmosCampaign(command);

            _campaignRepository.Verify(r => r.UpdateCosmosCampaign(campaign), Times.Once);
        }