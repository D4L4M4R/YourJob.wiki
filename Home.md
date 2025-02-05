        [Theory]
        [MemberData(GetImageModelModificationDTO(1,3),"",false, _fixture.Create<SimplyCampaignSQL>()), _fixture.Create<string>(), Guid.NewGuid().ToString()]
        public async Task ProcessImages(List<ImageModelCreationDTO> images, string fileNameParam, bool updateUrl, SimplyCampaignSQL campaignSQL, string campaignCosmosId, string marketplaceId)
        {
            //Arrange
            
            //Act

            //Assert

        }