using Ald.Omega.Dispatcher.MarketplaceConnectors.Mobile.Services;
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

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Mobile.Tests
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class MobileSubmitImagesTests_L0 : BaseTest
    {
        [Fact]
        public void CheckParameters_WithExistingAdv_ShouldWork()
        {
            // arrange
            var op = TestHelper.ConfigureAndCreateOperation<MobileSubmitImages>(OperationTypeEnum.SubmitImages, _httpClient);
            var campaign = TestHelper.FillCampaign("myCampaign");

            // act
            Action act = () => op.CheckParameters(campaign.I18NItems[0].Car.CustomAttributes);

            // assert
            act.Should().NotThrow<ArgumentNullException>();

            // arrange
            var customAttributes = new List<CustomAttribute>()
            {
                new()
                {
                    Key = Constants.AdvId,
                    Value = null
                }
            };

            // act
            act = () => op.CheckParameters(customAttributes);

            // assert
            act.Should().Throw<ArgumentNullException>("Value cannot be null");

            // arrange
            customAttributes =
            [
                new()
                {
                    Key = "OTHER",
                    Value = null
                }
            ];

            // act
            act = () => op.CheckParameters(customAttributes);

            // assert
            act.Should().Throw<ArgumentNullException>("No AdvID key was found");
        }

        [Fact]
        public async Task SendRequestToMarketplaceAsync_WithCorrectServiceResult_ShouldNotHaveErrorsAndReturnTrue()
        {
            // arrange — ÉXITO: diccionario NO vacío
            var op = TestHelper.ConfigureAndCreateOperation<MobileSubmitImages>(OperationTypeEnum.SubmitImages, _httpClient);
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
            result.Should().BeTrue();
            op.Errors.Should().BeEmpty();

            // arrange — FALLO: diccionario vacío (o null si así lo tratáis)
            op = TestHelper.ConfigureAndCreateOperation<MobileSubmitImages>(OperationTypeEnum.SubmitImages, _httpClient);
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
            result.Should().BeFalse();
            op.Errors.Should().HaveCount(1);
            op.Errors.FirstOrDefault().ErrorType.Should().Be(Error.Type.Error);
        }

        [Fact]
        public async Task ReadInformation_WithNoImages_ShouldReturnFalse()
        {
            // arrange — hay imágenes en campaña
            var op = TestHelper.ConfigureAndCreateOperation<MobileSubmitImages>(OperationTypeEnum.SubmitImages, _httpClient);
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
            result.Should().BeTrue();
            op.Errors.Should().HaveCount(0);

            // arrange — campaña SIN imágenes
            op = TestHelper.ConfigureAndCreateOperation<MobileSubmitImages>(OperationTypeEnum.SubmitImages, _httpClient);
            campaign = TestHelper.FillCampaign("myCampaign");
            campaign.I18NItems.FirstOrDefault().Car.Images = null;
            campaign.I18NItems.FirstOrDefault().Car.OtherImages = null;

            op._imagesService = mockService.Object;
            op._campaign = campaign;

            // act
            result = await op.ReadInformation();

            // assert
            result.Should().BeFalse();
            op.Errors.Should().HaveCount(1);
            op.Errors.FirstOrDefault().ErrorType.Should().Be(Error.Type.Error);
        }

        [Fact]
        public async Task SendImages_WithEverythingOk_ShouldReturnTrue()
        {
            // arrange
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

            var mobileSubmitImagesMocked = new Mock<MobileSubmitImages>("-", new HttpClient(), new MobileSettings(), TestHelper.GetMappingDictionary())
            {
                CallBase = true
            };
            mobileSubmitImagesMocked.Object._imagesService = mockService.Object;

            var campaign = TestHelper.FillCampaign("myCampaign");

            // act
            var result = await mobileSubmitImagesMocked.Object.SendImages(campaign);

            // assert
            mobileSubmitImagesMocked.Verify(p => p.ReadInformation(), Times.Once);
            mobileSubmitImagesMocked.Verify(p => p.SendRequestToMarketplaceAsync(), Times.Once);
            mobileSubmitImagesMocked.Verify(p => p.ProcessResult(), Times.Once);
            result.Should().BeTrue();
        }
    }
}
