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

        [Fact]
        public void ValidateCampaignCommands_ShouldReturnValidationResult()
        {
            var command = _fixture.Create<CampaignCommand>();
            var validationResult = new ValidationResult();
            _campaignCommandValidator.Setup(v => v.Validate(command)).Returns(validationResult);

            var result = _service.ValidateCampaignCommands(command);

            result.Should().Be(validationResult);
        }

        [Fact]
        public void ValidateMetadataCommand_ShouldReturnValidationResult()
        {
            var command = _fixture.Create<MetadataCommand>();
            var validationResult = new ValidationResult();
            _campaignMetadataCommandValidator.Setup(v => v.Validate(command)).Returns(validationResult);

            var result = _service.ValidateMetadataCommand(command);

            result.Should().Be(validationResult);
        }

        [Fact]
        public async Task GetMasterData_ShouldReturnMasterDataModel()
        {
            var country = "ES";
            var language = "es";
            var expectedData = _fixture.Create<MasterDataModel>();
            _masterDataService.Setup(m => m.GetMasterData(country, language)).ReturnsAsync(expectedData);

            var result = await _service.GetMasterData(country, language);

            result.Should().Be(expectedData);
        }

        [Fact]
        public void GetLaunchDate_ShouldReturnValidDate()
        {
            var command = _fixture.Create<CampaignCommand>();
            command.SaleStartDate = new DateTime(2024, 1, 1);
            command.LaunchDate = new DateTime(2023, 1, 1);

            var result = _service.GetLaunchDate(command);

            result.Should().Be(command.SaleStartDate);
        }

        [Fact]
        public void SetDates_ShouldAssignDatesToCampaign()
        {
            var command = _fixture.Create<CampaignCommand>();
            command.LaunchDate = new DateTime(2023, 1, 1);
            command.SaleStartDate = new DateTime(2023, 2, 1);
            command.SaleEndDate = new DateTime(2023, 3, 1);
            var campaign = new Campaign();

            _service.SetDates(command, campaign);

            campaign.LaunchDate.Should().Be(command.LaunchDate);
            campaign.SaleStartDate.Should().Be(command.SaleStartDate);
            campaign.SaleEndDate.Should().Be(command.SaleEndDate);
        }