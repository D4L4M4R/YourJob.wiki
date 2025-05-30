[Fact]
        public async Task UpdateSQLCampaign_Should_Call_Repository()
        {
            var command = _fixture.Create<CampaignCommand>();
            var campaign = _fixture.Create<Campaign>();

            _mapper.Setup(m => m.Map<Campaign>(command)).Returns(campaign);

            await _service.UpdateSQLCampaign(command);

            _campaignRepository.Verify(r => r.UpdateCampaign(campaign), Times.Once);
        }

        [Fact]
        public async Task UpdateCosmosCampaign_Should_Call_Repository()
        {
            var command = _fixture.Create<CampaignCommand>();
            var campaign = _fixture.Create<Campaign>();

            _mapper.Setup(m => m.Map<Campaign>(command)).Returns(campaign);

            await _service.UpdateCosmosCampaign(command);

            _campaignRepository.Verify(r => r.UpdateCosmosCampaign(campaign), Times.Once);
        }