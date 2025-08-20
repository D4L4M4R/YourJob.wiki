using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout;
using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Services;
using FluentAssertions;
using System;
using System.Diagnostics.CodeAnalysis;
using System.Linq;
using System.Net.Http;
using System.Threading.Tasks;
using PartnerCommunicator.Abstractions.Models;
using PartnerCommunicator.Abstractions.Enums;
using Xunit;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Tests
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class AutoscoutSubmitImagesTests : BaseTest
    {
        [Fact]
        public async Task ReadInformation_WhenCampaignHasImages_ShouldReturnTrueAndHaveNoErrors()
        {
            // arrange
            var sut = new Mock<AutoscoutSubmitImages>("-", new HttpClient(), new AutoscoutSettings(), new UrlSettings(), TestHelper.GetMappingDictionary())
            {
                CallBase = true
            };
            var campaign = TestHelper.FillCampaign("myCampaign"); // assumes it includes images

            // autoscoutSubmitImages works with internal _campaign; in this solution internals are visible to tests
            sut.Object._campaign = campaign;

            // act
            var result = await sut.Object.ReadInformation();

            // assert
            result.Should().BeTrue("campaign contains at least one image (Images or OtherImages)");
            sut.Object.Errors.Should().BeEmpty("no errors should be registered when images exist");
        }

        [Fact]
        public async Task ReadInformation_WhenCampaignHasNoImages_ShouldReturnFalseAndAddOneError()
        {
            // arrange
            var sut = new Mock<AutoscoutSubmitImages>("-", new HttpClient(), new AutoscoutSettings(), new UrlSettings(), TestHelper.GetMappingDictionary())
            {
                CallBase = true
            };
            var campaign = TestHelper.FillCampaign("myCampaign");

            // remove images explicitly to simulate 'no images' scenario
            var car = campaign.I18NItems.First().Car;
            car.Images = null;
            car.OtherImages = null;

            sut.Object._campaign = campaign;

            // act
            var result = await sut.Object.ReadInformation();

            // assert
            result.Should().BeFalse("no images were provided in the campaign (both Images and OtherImages are null)");
            sut.Object.Errors.Should().HaveCount(1, "one error should be added when no images exist");
            sut.Object.Errors.First().ErrorType.Should().Be(Error.Type.Error);
        }
    }
}
