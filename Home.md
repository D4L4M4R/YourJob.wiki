using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Interfaces;
using Omega.Business.Base.Enums;
using Ald.Omega.PlasmaLogger.Interfaces;
using CosmosDBServices.CampaignServices;
using FluentAssertions;
using ImageProcessor.Models;
using Infrastructure;
using MarketplaceCommunicator.Helpers;
using MarketplaceCommunicator.Test.Factories;
using Microsoft.Extensions.Options;
using Moq;
using RepositoryCosmosDB.Models;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Threading.Tasks;
using Xunit;

namespace MarketplaceCommunicator.Test
{
    [Trait("Level", "L0")]
	[ExcludeFromCodeCoverage]
	public class ProcessImagesUnitTest_L0
	{
		private readonly Mock<ICampaignCosmosDBServices> _campaignCosmosServices;
		private readonly Mock<RepositorySQLServer.Repositories.ICampaignRepository> _campaignRepository;
		private IOptions<AzureStorageConfig> _azureStorageConfig;
		private readonly Mock<IImageHelper> _imageHelper;
		private readonly Mock<IProcessResultCampaign> _processResultCampaign;
		private readonly Mock<IServiceBusMessageRepository> _serviceBusMessageRepository;
		private readonly Mock<IBatchRepository> _batchRepository;
		private readonly Mock<IOwnerRepository> _ownerRepository;
		protected Mock<ICountryDelegationRepository> _countryDelegationRepository;
		protected readonly Mock<IPlasmaLogger> _plasmaLogger;
		protected IOptions<ServiceSettings> _serviceSettings;
		private readonly Mock<IImageRepository> _imageRepository;
		private readonly Mock<ProcessImages> _processImages;
		private readonly Mock<IBatchServiceBusSender> _batchsTopicSender;
		

		private void FillSettings()
		{
			_serviceSettings = Options.Create(SettingsFactory.GetServiceSettings());
			_azureStorageConfig = Options.Create(SettingsFactory.GetAzureStorageConfig());
		}

		public ProcessImagesUnitTest_L0()
		{
			FillSettings();

			_campaignCosmosServices = new Mock<ICampaignCosmosDBServices>();
			_campaignRepository = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
			_imageRepository = new Mock<IImageRepository>();
			_imageHelper = new Mock<IImageHelper>();
			_countryDelegationRepository = new Mock<ICountryDelegationRepository>();
			_plasmaLogger = new Mock<IPlasmaLogger>();
			_processResultCampaign = new Mock<IProcessResultCampaign>();
			_batchRepository = new Mock<IBatchRepository>();
			_ownerRepository = new Mock<IOwnerRepository>();
			_serviceBusMessageRepository = new Mock<IServiceBusMessageRepository>();
			_batchsTopicSender = new Mock<IBatchServiceBusSender>();

			_imageRepository.Setup(p => p.GetImagesByIds(It.IsAny<List<string>>())).Returns(new List<ImageSQL>()
			{
				new ImageSQL("","","-")
			});
			_processImages = new Mock<ProcessImages>(_campaignCosmosServices.Object, _campaignRepository.Object, _imageRepository.Object, _azureStorageConfig, _imageHelper.Object, _countryDelegationRepository.Object, _plasmaLogger.Object, _serviceSettings, _processResultCampaign.Object, _serviceBusMessageRepository.Object, _batchRepository.Object,  _batchsTopicSender.Object)
			{
				CallBase = true
			};

			_plasmaLogger.Setup(x => x.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns(true).Verifiable("Logger not executed");
		}

		[Fact]
		public async Task ReadInformation_WithData_ShouldWork()
		{
			//ARRANGE
			_campaignRepository.Setup(x => x.GetByStatusImages(It.IsAny<string>())).Returns(new List<CampaignImagesData>() { CampaignSQLFactory.GetCorrectCampaignData("1234", 2019, "OPEL", "CORSA", "Sedan", 1, "1234") });
			_campaignCosmosServices.Setup(x => x.GetCampaignsListByIds(It.IsAny<List<string>>())).ReturnsAsync(new List<Campaign>() { CampaignCosmosFactory.GetCorrectCampaign("1234", DateTime.Now, 2019, "OPEL", "CORSA", "Sedan", "1", "1234") });

			//ACT
			await _processImages.Object.ReadInformation();

			//ASSERT			
			_campaignRepository.Verify(x => x.GetByStatusImages(It.IsAny<string>()), Times.Once);
			_campaignCosmosServices.Verify(x => x.GetCampaignsListByIds(It.IsAny<List<string>>()), Times.Once);
			_plasmaLogger.Verify(x => x.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Never);
		}

		[Fact]
		public async Task ReadInformation_WithNullData_ShouldWork()
		{
			//ARRANGE
			_campaignRepository.Setup(x => x.GetByStatusImages(It.IsAny<string>())).Returns((List<CampaignImagesData>)null);

			//ACT
			await _processImages.Object.ReadInformation();

			//ASSERT			
			_campaignRepository.Verify(x => x.GetByStatusImages(It.IsAny<string>()), Times.Once);
			_campaignCosmosServices.Verify(x => x.GetCampaignsListByIds(It.IsAny<List<string>>()), Times.Never);
		}

		[Fact]
		public void ReadInformation_WithDiferentCampaigns_ShoulThrowExc()
		{			
			//ARRANGE
			_campaignRepository.Setup(x => x.GetByStatusImages(It.IsAny<string>())).Returns(new List<CampaignImagesData>() { CampaignSQLFactory.GetCorrectCampaignData("1234", 2019, "OPEL", "CORSA", "Sedan", 1, "1234"),
			CampaignSQLFactory.GetCorrectCampaignData("1235", 2019, "OPEL", "CORSA", "Sedan", 1, "1235")});
			_campaignCosmosServices.Setup(x => x.GetCampaignsListByIds(It.IsAny<List<string>>())).ReturnsAsync(new List<Campaign>() { CampaignCosmosFactory.GetCorrectCampaign("1234", DateTime.Now, 2019, "OPEL", "CORSA", "Sedan", "1", "1234") });

			//ACT
			Func<Task> act = () => _processImages.Object.ReadInformation();

			//ASSERT	
			act.Should().ThrowAsync<Exception>();
			_campaignRepository.Verify(x => x.GetByStatusImages(It.IsAny<string>()), Times.Once);
			_campaignCosmosServices.Verify(x => x.GetCampaignsListByIds(It.IsAny<List<string>>()), Times.Once);
			_plasmaLogger.Verify(x => x.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Once);
		}

		[Fact]
		public async Task SendRequestToMarketplaceAsync_WithData_ShouldWork()
		{
			//ARRANGE
			List<int> batchUpdate = new List<int>();
			_processImages.Object.cosmosCampaigns = new List<Campaign>() { CampaignCosmosFactory.GetCorrectCampaign("1234", DateTime.Now, 2019, "OPEL", "CORSA", "Sedan", "1", "1234") };
			_processImages.Object.campaignsImagesData = new List<CampaignImagesData>() { CampaignSQLFactory.GetCorrectCampaignData("1234", 2019, "OPEL", "CORSA", "Sedan", 1, "1234"), CampaignSQLFactory.GetCorrectCampaignData("1235", 2019, "OPEL", "CORSA", "Sedan", 1, "1235") };
			_campaignRepository.Setup(x => x.UpdateCampaignProcessingImages(It.IsAny<CampaignImagesData>(), It.IsAny<string>(), out batchUpdate));

			//ACT
			await _processImages.Object.SendRequestToMarketplaceAsync();

			//ASSERT
			_campaignRepository.Verify(x => x.UpdateCampaignProcessingImages(It.IsAny<CampaignImagesData>(), It.IsAny<string>(), out batchUpdate), Times.Once);
			_plasmaLogger.Verify(x => x.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Never);
		}

		private void SetupCampaigns()
		{
			_processImages.Object.cosmosCampaigns = new List<Campaign>() { CampaignCosmosFactory.GetCorrectCampaign("1234", DateTime.Now, 2019, "OPEL", "CORSA", "Sedan", "1", "1234") };
			_processImages.Object.campaignsImagesData = new List<CampaignImagesData>() { CampaignSQLFactory.GetCorrectCampaignData("1234", 2019, "OPEL", "CORSA", "Sedan", 1, "1234"), CampaignSQLFactory.GetCorrectCampaignData("1235", 2019, "OPEL", "CORSA", "Sedan", 1, "1235") };
		}

		[Fact]
		public void SendRequestToMarketplaceAsync_UpdateCampaignValidationStatusWithEvolution_ShouldThrowException()
		{
			//ARRANGE
			List<int> batchUpdate = new List<int>();
			SetupCampaigns();
			_campaignRepository.Setup(x => x.UpdateCampaignProcessingImages(It.IsAny<CampaignImagesData>(), It.IsAny<string>(),out batchUpdate)).Throws(new Exception());

			//ACT
			Func<Task> act = () => _processImages.Object.SendRequestToMarketplaceAsync();

			//ASSERT
			act.Should().ThrowAsync<Exception>();
			_campaignRepository.Verify(x => x.UpdateCampaignProcessingImages(It.IsAny<CampaignImagesData>(), It.IsAny<string>(), out batchUpdate), Times.Once);
			_plasmaLogger.Verify(x => x.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Once);
		}

		[Fact]
		public async Task ProcessResultAsync_WithData_ShouldWork()
		{
			//ARRANGE
			SetupCampaigns();
			_processImages.Setup(x => x.ProcessCampaign(It.IsAny<Campaign>(), It.IsAny<CampaignImagesData>(), It.IsAny<List<Image>>(), It.IsAny<string>())).Returns(Task.CompletedTask);
			_imageHelper.Setup(x => x.GetCampaignImages(It.IsAny<Campaign>())).Returns(new List<Image>() { new Image() { } });

			//ACT
			var result = await _processImages.Object.ProcessResultAsync();

			//ASSERT
			result.Should().BeTrue();
			_plasmaLogger.Verify(x => x.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Never);
		}

		[Fact]
		public async Task ProcessResultAsyncProcessCampaign_ThrowsException()
		{
			//ARRANGE
			SetupCampaigns();
			_processImages.Setup(x => x.ProcessCampaign(It.IsAny<Campaign>(), It.IsAny<CampaignImagesData>(), It.IsAny<List<Image>>(), It.IsAny<string>())).Throws(new Exception());
			_imageHelper.Setup(x => x.GetCampaignImages(It.IsAny<Campaign>())).Returns(new List<Image>() { new Image() });

			//ACT
			var result = await _processImages.Object.ProcessResultAsync();

			//ASSERT
			result.Should().BeFalse();
			_plasmaLogger.Verify(x => x.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Once);
		}

		[Fact]
		public async Task ProcessCampaign_WithData_ShoudlWork()
		{
			//ARRANGE 
			var campaign = CampaignCosmosFactory.GetCorrectCampaign("1234", DateTime.Now, 2019, "OPEL", "CORSA", "Sedan", "1", "1234");
			var campaignImagesData = CampaignSQLFactory.GetCorrectCampaignData("1235", 2019, "OPEL", "CORSA", "Sedan", 1, "1235");
			var listImages = new List<Image>() { new Image() { CampaignIdOmega = "1234", Id = "1", CountrySource = "ES" } };

			_processImages.Setup(x => x.ProcessCampaignImages(It.IsAny<List<Image>>(), It.IsAny<List<ImageSQL>>(), It.IsAny<List<ProcessImageResultModel>>(), It.IsAny<Campaign>())).ReturnsAsync(true);
			_processImages.Setup(x => x.UpdateCampaignsImagesOK(It.IsAny<Campaign>(), It.IsAny<CampaignImagesData>(), It.IsAny<List<Image>>(), It.IsAny<string>())).ReturnsAsync((true, ""));

			//ACT
			await _processImages.Object.ProcessCampaign(campaign, campaignImagesData, listImages, campaign.CampaignId);

			//ASSERT
			_plasmaLogger.Verify(x => x.WriteLog(It.IsAny<string>(), LogCodes.ProcessImageOk, It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Once);
		}

		[Fact]
		public async Task ProcessCampaign_WithWrongData_ShoudlFail()
		{
			//ARRANGE 
			var campaign = CampaignCosmosFactory.GetCorrectCampaign("1234", DateTime.Now, 2019, "OPEL", "CORSA", "Sedan", "1", "1234");
			var campaignImagesData = CampaignSQLFactory.GetCorrectCampaignData("1235", 2019, "OPEL", "CORSA", "Sedan", 1, "1235");
			var listImages = new List<Image>() { new Image() { CampaignIdOmega = "1234", Id = "1", CountrySource = "ES" } };

			_processImages.Setup(x => x.ProcessCampaignImages(It.IsAny<List<Image>>(), It.IsAny<List<ImageSQL>>(), It.IsAny<List<ProcessImageResultModel>>(), It.IsAny<Campaign>())).ReturnsAsync(false);
			_processImages.Setup(x => x.ProcessErrorImageCampaign(It.IsAny<Campaign>(), It.IsAny<CampaignGroupFeeds>(), It.IsAny<string>(), It.IsAny<bool>())).Returns(Task.CompletedTask);
			_imageHelper.Setup(x => x.DeleteImagesFromBlob(It.IsAny<List<Image>>(), _azureStorageConfig.Value, It.IsAny<string>())).ReturnsAsync(true);

			//ACT
			await _processImages.Object.ProcessCampaign(campaign, campaignImagesData, listImages, campaign.CampaignId);

			//ASSERT
			_plasmaLogger.Verify(x => x.WriteLog(It.IsAny<string>(), LogCodes.ProcessImageOk, It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Never);
			_plasmaLogger.Verify(x => x.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.Exactly(3));
			_processImages.Verify(x => x.UpdateCampaignsImagesOK(It.IsAny<Campaign>(), It.IsAny<CampaignImagesData>(), It.IsAny<List<Image>>(), It.IsAny<string>()), Times.Never);
		}

		[Fact]
		public async Task ProcessTwoCampaigns_OneOk_OneWrong_ShouldReturnFalse()
		{			
			//ARRANGE
			_processImages.Object.cosmosCampaigns = new List<Campaign>() { CampaignCosmosFactory.GetCorrectCampaign("1234", DateTime.Now, 2019, "OPEL", "CORSA", "Sedan", "1", "1234") , CampaignCosmosFactory.GetCorrectCampaign("1235", DateTime.Now, 2019, "OPEL", "CORSA", "Sedan", "1", "1235") };
			_processImages.Object.campaignsImagesData = new List<CampaignImagesData>() { CampaignSQLFactory.GetCorrectCampaignData("1234", 2019, "OPEL", "CORSA", "Sedan", 1, "1234"), CampaignSQLFactory.GetCorrectCampaignData("1235", 2019, "OPEL", "CORSA", "Sedan", 1, "1235") };

			_processImages.SetupSequence(x => x.ProcessCampaign(It.IsAny<Campaign>(), It.IsAny<CampaignImagesData>(), It.IsAny<List<Image>>(), It.IsAny<string>())).Returns(Task.CompletedTask).Throws(new Exception());
			_imageHelper.Setup(x => x.GetCampaignImages(It.IsAny<Campaign>())).Returns(new List<Image>() { new Image() { CampaignIdOmega = "1234", Id = "1", CountrySource = "ES" } });

			//ACT
			var result = await _processImages.Object.ProcessResultAsync();

			//ASSERT
			result.Should().BeFalse();
			_plasmaLogger.Verify(x => x.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()), Times.AtLeastOnce);

		}
	}
}
