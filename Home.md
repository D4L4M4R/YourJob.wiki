[Fact]
        public async Task GetSimplyCampaignById_ShouldReturnCampaign()
        {
            var campaign = _fixture.Create<Campaign>();
            _campaignRepository.Setup(r => r.GetSimplyCampaignByIdAsync("123")).ReturnsAsync(campaign);

            var result = await _service.GetSimplyCampaignById("123");

            result.Should().Be(campaign);
        }

        [Fact]
        public async Task GetCampaignDetailById_ShouldMapCampaignDetail()
        {
            var campaign = _fixture.Create<Campaign>();
            var campaignDetail = _fixture.Create<CampaignDetail>();
            _campaignRepository.Setup(r => r.GetSimplyCampaignByIdAsync("123")).ReturnsAsync(campaign);
            _mapper.Setup(m => m.Map<CampaignDetail>(campaign)).Returns(campaignDetail);

            var result = await _service.GetCampaignDetailById("123");

            result.Should().Be(campaignDetail);
        }

        [Fact]
        public async Task CreateCampaignAsync_ShouldReturnCampaignId()
        {
            var command = _fixture.Create<CampaignCommand>();
            var campaign = _fixture.Create<Campaign>();
            _mapper.Setup(m => m.Map<Campaign>(command)).Returns(campaign);
            _campaignRepository.Setup(r => r.CreateCampaignAsync(campaign)).ReturnsAsync("new-campaign-id");

            var result = await _service.CreateCampaignAsync(command);

            result.Should().Be("new-campaign-id");
        }