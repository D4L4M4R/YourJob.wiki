En este test:

        [Fact]
        public void UpdateOtherImages_WithBike_ShouldUpdateSuccessfully()
        {
            // Arrange
            var campaign = CampaignImagesFactory.GetCampaignWithBikeImageList();
            var images = CampaignImagesFactory.GetValidImageCommandList();

            // Act
            var result = _campaignImagesService.Object.UpdateOtherImages(campaign, images);

            // Assert
            result.Should().BeTrue();
            campaign.BikeOtherImages.Should().HaveCount(images.Count);
        }

Me da este error:

Message: 
  System.InvalidOperationException : Sequence contains no matching element

Stack Trace: 
  ThrowHelper.ThrowNoMatchException()
  Enumerable.First[TSource](IEnumerable`1 source, Func`2 predicate)
  CampaignImagesService.UpdateOtherImages(SimplyCosmosCampaign campaign, List`1 otherImages) line 664
  CampaignImagesServiceTest_L0.UpdateOtherImages_WithBike_ShouldUpdateSuccessfully() line 1018
  RuntimeMethodHandle.InvokeMethod(Object target, Void** arguments, Signature sig, Boolean isConstructor)
  MethodBaseInvoker.InvokeWithNoArgs(Object obj, BindingFlags invokeAttr)

Pasa en lalínea:

var imageCosmos = listOfImages.First(x => x.UrlCountry == image.UrlCountry && x.CountryImageId == image.CountryImageId);