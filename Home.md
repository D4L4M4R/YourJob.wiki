using FluentAssertions;
using Moq;
using Moq.Protected;
using PartnerCommunicator.Abstractions.Models;
using PartnerCommunicator.Abstractions.Settings;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Linq;
using System.Net;
using System.Net.Http;
using System.Threading;
using System.Threading.Tasks;
using Xunit;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Tests
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class AutoscoutSubmitImagesTests : BaseTest
    {
        private static HttpClient CreateHttpClient(Mock<HttpMessageHandler> handlerMock) => new HttpClient(handlerMock.Object) { BaseAddress = new Uri("http://localhost/") };
        
        public AutoscoutSubmitImagesTests() : base()
        {

        }

        [Fact]
        public async Task ReadInformation_WhenCampaignHasImages_ShouldReturnTrueAndHaveNoErrors()
        {
            //arrange
            var autoscoutSubmitImages = new Mock<AutoscoutSubmitImages>("-", new HttpClient(), new AutoscoutSettings(), new UrlSettings(), TestHelper.GetMappingDictionary())
            {
                CallBase = true
            };
            var campaign = TestHelper.FillCampaign("myCampaign");

            autoscoutSubmitImages.Object._campaign = campaign;

            //act
            var result = await autoscoutSubmitImages.Object.ReadInformation();

            // assert
            result.Should().BeTrue("campaign contains at least one image (Images or OtherImages)");
            autoscoutSubmitImages.Object.Errors.Should().BeEmpty("no errors should be registered when images exist");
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

        [Fact]
        public async Task DoPatchCall_WhenSuccessResponse_ShouldReturnTrue()
        {
            //arrange
            var baseUrl = "https://api.example.com/listings";
            List<Guid> images = [Guid.NewGuid(), Guid.NewGuid()];
            var autoscoutSubmitImages = new Mock<AutoscoutSubmitImages>("-", new HttpClient(), new AutoscoutSettings(), new UrlSettings(), TestHelper.GetMappingDictionary())
            {
                CallBase = true
            };

            var handlerMock = new Mock<HttpMessageHandler>(MockBehavior.Strict);
            handlerMock
                .Protected()
                .Setup<Task<HttpResponseMessage>>(
                    "SendAsync",
                    ItExpr.Is<HttpRequestMessage>(req =>
                        req.Method == HttpMethod.Get &&
                        req.RequestUri!.ToString() == $"{baseUrl}"),
                    ItExpr.IsAny<CancellationToken>())
                .ReturnsAsync(new HttpResponseMessage(HttpStatusCode.OK))
                .Verifiable();

            var client = CreateHttpClient(handlerMock);

            //act
            var result = await autoscoutSubmitImages.Object.DoPatchCall(images, "listingId");

            //assert
            Assert.True(result);
        }

        [Fact]
        public async Task ManageImages()
        {

        }

        [Fact]
        public async Task ModifyListing()
        {

        }
    }
}



Me da este error:

 Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Tests.AutoscoutSubmitImagesTests.DoPatchCall_WhenSuccessResponse_ShouldReturnTrue
   Source: AutoscoutSubmitImagesTests.cs line 76
   Duration: 136 ms

  Message: 
    PartnerCommunicator.Abstractions.Exceptions.CommunicationException : Error sending put  An invalid request URI was provided. Either the request URI must be an absolute URI or BaseAddress must be set.

  Stack Trace: 
    AutoscoutSubmitImages.DoPatchCall(List`1 images, String listingId) line 113
    AutoscoutSubmitImagesTests.DoPatchCall_WhenSuccessResponse_ShouldReturnTrue() line 103
    --- End of stack trace from previous location ---
