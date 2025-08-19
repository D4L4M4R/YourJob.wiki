using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Services;
using FluentAssertions;
using Moq;
using PartnerCommunicator.Abstractions.Enums;
using PartnerCommunicator.Abstractions.Models;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Linq;
using System.Net.Http;
using System.Threading.Tasks;
using Xunit;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Tests
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class AutoscoutSubmitImagesTests_L0 : BaseTest
    {
        [Fact]
        public async Task SendRequestToMarketplaceAsync_WhenServiceReturnsNonEmptyDictionary_ShouldSucceedAndHaveNoErrors()
        {
            // arrange — SUCCESS path: non-empty dictionary returned by IImagesService.SendImages
            var op = TestHelper.ConfigureAndCreateOperation<AutoscoutSubmitImages>(OperationTypeEnum.SubmitImages, _httpClient);
            var campaign = TestHelper.FillCampaign("myCampaign");
            var mockService = new Mock<IImagesService>();

            mockService
                .Setup(p => p.SendImages(
                    It.IsAny<HttpClient>(),
                    It.IsAny<string>(),
                    It.IsAny<string>(),
                    It.IsAny<string>(),
                    It.IsAny<string>(),
                    It.IsAny<IEnumerable<Uri>>()))
                .ReturnsAsync(new Dictionary<string, Guid>
                {
                    { "front.jpg", Guid.NewGuid() }
                });

            op._imagesService = mockService.Object;
            op._campaign = campaign;

            // act
            var result = await op.SendRequestToMarketplaceAsync();

            // assert
            result.Should().BeTrue("a non-empty dictionary means images were uploaded and IDs were returned");
            op.Errors.Should().BeEmpty("no errors should be registered on success");

            // arrange — FAILURE path: empty dictionary (treat as failure)
            op = TestHelper.ConfigureAndCreateOperation<AutoscoutSubmitImages>(OperationTypeEnum.SubmitImages, _httpClient);
            mockService = new Mock<IImagesService>();

            mockService
                .Setup(p => p.SendImages(
                    It.IsAny<HttpClient>(),
                    It.IsAny<string>(),
                    It.IsAny<string>(),
                    It.IsAny<string>(),
                    It.IsAny<string>(),
                    It.IsAny<IEnumerable<Uri>>()))
                .ReturnsAsync(new Dictionary<string, Guid>());

            op._imagesService = mockService.Object;
            op._campaign = campaign;

            // act
            result = await op.SendRequestToMarketplaceAsync();

            // assert
            result.Should().BeFalse("an empty dictionary means no image IDs were returned");
            op.Errors.Should().HaveCount(1, "a single error should be registered on failure");
            op.Errors.First().ErrorType.Should().Be(Error.Type.Error);
        }

        [Fact]
        public async Task ReadInformation_WhenCampaignHasNoImages_ShouldReturnFalseAndAddOneError()
        {
            // arrange — campaign WITH images (happy path)
            var op = TestHelper.ConfigureAndCreateOperation<AutoscoutSubmitImages>(OperationTypeEnum.SubmitImages, _httpClient);
            var campaign = TestHelper.FillCampaign("myCampaign");
            var mockService = new Mock<IImagesService>();

            mockService
                .Setup(p => p.SendImages(
                    It.IsAny<HttpClient>(),
                    It.IsAny<string>(),
                    It.IsAny<string>(),
                    It.IsAny<string>(),
                    It.IsAny<string>(),
                    It.IsAny<IEnumerable<Uri>>()))
                .ReturnsAsync(new Dictionary<string, Guid>
                {
                    { "front.jpg", Guid.NewGuid() }
                });

            op._imagesService = mockService.Object;
            op._campaign = campaign;

            // act
            var result = await op.ReadInformation();

            // assert
            result.Should().BeTrue("campaign contains images to process");
            op.Errors.Should().HaveCount(0);

            // arrange — campaign WITHOUT images (both Images and OtherImages are null)
            op = TestHelper.ConfigureAndCreateOperation<AutoscoutSubmitImages>(OperationTypeEnum.SubmitImages, _httpClient);
            campaign = TestHelper.FillCampaign("myCampaign");
            campaign.I18NItems.First().Car.Images = null;
            campaign.I18NItems.First().Car.OtherImages = null;

            op._imagesService = mockService.Object;
            op._campaign = campaign;

            // act
            result = await op.ReadInformation();

            // assert
            result.Should().BeFalse("no images were provided in the campaign");
            op.Errors.Should().HaveCount(1, "one error should be added when no images are present");
            op.Errors.First().ErrorType.Should().Be(Error.Type.Error);
        }
    }
}
