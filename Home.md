using Ald.Omega.Dispatcher.Application.CampaignPIMMetadata;
using Ald.Omega.Dispatcher.Application.Commands;
using Ald.Omega.PlasmaLogger.Interfaces;
using AutoFixture;
using AutoMapper;
using CosmosDBServices.CampaignServices;
using FluentAssertions;
using FluentValidation;
using Moq;
using RepositoryCosmosDB.Models;
using RepositorySQLServer.Repositories;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Linq;
using System.Threading.Tasks;
using Xunit;

namespace Ald.Omega.Dispatcher.Application.Tests.PIM
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class DeleteMarketplaceMetadataCommandHandlerTest_L0
    {
        private Mock<IValidator<DeleteMarketplaceMetadataCommand>> _validator;
        private Mock<IPlasmaLogger> _plasmaLogger;
        private Mock<ICampaignRepository> _campaignRepository;
        private Mock<IMapper> _mapper;
        private Mock<ICampaignCosmosDBServices> _campaignCosmosDBServices;
        private Fixture _fixture;
        private readonly Dictionary<string, List<int>> _operations;

        public DeleteMarketplaceMetadataCommandHandlerTest_L0()
        {
            _operations = new Dictionary<string, List<int>> { { "key", new List<int> { 1 } } };
            _plasmaLogger = new Mock<IPlasmaLogger>();
            _mapper = new Mock<IMapper>();
            _campaignRepository = new Mock<ICampaignRepository>(MockBehavior.Strict);
            _campaignCosmosDBServices = new Mock<ICampaignCosmosDBServices>(MockBehavior.Strict);

            _fixture = new Fixture();
            _fixture.Inject("CMS");
            _fixture.Inject(1);
            _fixture.Inject(false);

            _campaignCosmosDBServices.Setup(p => p.GetCampaignByIdAsync(It.IsAny<string>())).ReturnsAsync(CurrentData("CMS"));
            _campaignCosmosDBServices.Setup(p => p.UpdatePIMCampaign(It.IsAny<Campaign>(), It.IsAny<string>())).Returns(Task.CompletedTask);

            _campaignRepository.Setup(p => p.UpdateMarketplaceMetadata(It.IsAny<UpdateMetadataInfo>())).Returns(_operations);

            _validator = new Mock<IValidator<DeleteMarketplaceMetadataCommand>>();
            _validator.Setup(x => x.Validate(It.IsAny<DeleteMarketplaceMetadataCommand>())).Returns(new FluentValidation.Results.ValidationResult());
        }

        [Fact]
        public async Task Handle_WithValidCommand_ShouldUpdateSuccessfully()
        {
            var sut = InitSut();
            var command = _fixture.Create<DeleteMarketplaceMetadataCommand>();

            var result = await sut.Object.Handle(command);

            _campaignRepository.Verify(p => p.UpdateMarketplaceMetadata(It.IsAny<UpdateMetadataInfo>()), Times.Once);
            _campaignCosmosDBServices.Verify(p => p.GetCampaignByIdAsync(command.OmegaId), Times.Once);
            _campaignCosmosDBServices.Verify(p => p.UpdatePIMCampaign(It.IsAny<Campaign>(), It.IsAny<string>()), Times.Once);

            result.IsSuccessful.Should().BeTrue();
            result.Result.OperationIds.Should().BeEquivalentTo(_operations);
        }

        [Fact]
        public async Task Handle_WithValidationErrors_ShouldReturnError()
        {
            var validationErrors = new FluentValidation.Results.ValidationResult
            {
                Errors = new List<FluentValidation.Results.ValidationFailure>
                {
                    new FluentValidation.Results.ValidationFailure("Test", "Error")
                    {
                        ErrorCode = "100"
                    }
                }
            };
            var validatorCustom = new Mock<IValidator<DeleteMarketplaceMetadataCommand>>();
            validatorCustom.Setup(x => x.Validate(It.IsAny<DeleteMarketplaceMetadataCommand>())).Returns(validationErrors);

            var sut = InitSut(validatorParam: validatorCustom);
            var command = _fixture.Create<DeleteMarketplaceMetadataCommand>();

            var result = await sut.Object.Handle(command);

            result.IsSuccessful.Should().BeFalse();
            result.Errors.Should().HaveCount(1);
            result.Errors.First().Message.Should().Be("Error");
        }

        private Campaign CurrentData(string marketplaceId)
        {
            return new Campaign
            {
                CampaignMarketplaces = new List<CampaignMarketplace>
                {
                    new CampaignMarketplace { MarketplaceId = marketplaceId, Metadata = new List<MetadataModificationProperty>() }
                }
            };
        }

        private Mock<DeleteMarketplaceMetadataCommandHandler> InitSut(Mock<IValidator<DeleteMarketplaceMetadataCommand>> validatorParam = null)
        {
            return new Mock<DeleteMarketplaceMetadataCommandHandler>(
                validatorParam?.Object ?? _validator.Object,
                _campaignRepository.Object,
                _campaignCosmosDBServices.Object,
                _plasmaLogger.Object,
                _mapper.Object)
            {
                CallBase = true
            };
        }
    }
}
