Ahora necesito cubrir para sonarqube esta clase:

using Ald.Omega.Dispatcher.Application.CampaignPIMMetadata;
using Ald.Omega.Dispatcher.Application.Commands;
using Ald.Omega.Dispatcher.Domain.Parameters;
using Ald.Omega.PlasmaLogger.Interfaces;
using AutoMapper;
using CosmosDBServices.CampaignServices;
using FluentValidation;
using Infrastructure;
using MediatR;
using Omega.Business.Base.Enums;
using RepositoryCosmosDB.Models;
using RepositorySQLServer.Repositories;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using static Infrastructure.InfrastructureConstants;

namespace Ald.Omega.Dispatcher.Application.CampaignPIMMetadata
{
    public class DeleteMarketplaceMetadataCommandHandler : IRequestHandler<DeleteMarketplaceMetadataCommand, CommandResult<UpdateMarketplaceMetadataResult>>
    {
        readonly Mutex mutex = new Mutex();
        private readonly IValidator<DeleteMarketplaceMetadataCommand> _validator;
        private readonly ICampaignRepository _campaignRepository;
        private readonly ICampaignCosmosDBServices _campaignCosmosDBServices;
        private readonly IPlasmaLogger _plasmaLogger;
        private readonly IMapper _mapper;

        private static readonly SemaphoreSlim _semaphore = new SemaphoreSlim(1, 1);

        public DeleteMarketplaceMetadataCommandHandler(
            IValidator<DeleteMarketplaceMetadataCommand> validator,
            ICampaignRepository campaignRepository,
            ICampaignCosmosDBServices campaignCosmosDBServices,
            IPlasmaLogger plasmaLogger,
            IMapper mapper)
        {
            _validator = validator ?? throw new ArgumentNullException(nameof(validator));
            _plasmaLogger = plasmaLogger;
            _mapper = mapper;
            _campaignRepository = campaignRepository;
            _campaignCosmosDBServices = campaignCosmosDBServices;
        }

        public async Task<CommandResult<UpdateMarketplaceMetadataResult>> Handle(DeleteMarketplaceMetadataCommand command, CancellationToken cancellationToken = default)
        {
            var result = new Dictionary<string, List<string>>();
            var resultValidation = _validator.Validate(command);
            if (!resultValidation.IsValid)
            {
                return await Task.FromResult(new CommandResult<UpdateMarketplaceMetadataResult>(resultValidation.Errors.Select(e => new CommandError(e.ErrorCode, e.PropertyName, e.ErrorMessage))));
            }

            Dictionary<string, List<int>> operationIds = null;
            try
            {
                await _semaphore.WaitAsync();

                operationIds = _campaignRepository.UpdateMarketplaceMetadata(new UpdateMetadataInfo(command.CampaignGroupId, command.CampaignId, command.MarketplaceId, command.OwnerCountryCode, command.User,draft: command.Draft));
                await UpdateInCosmos(command);
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, errorDescription: $"Error updating image: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            finally
            {
                _semaphore.Release();
            }

            return await Task.FromResult(new CommandResult<UpdateMarketplaceMetadataResult>(new UpdateMarketplaceMetadataResult(UpdateResult.Ok, operationIds)));
        }

        internal virtual protected async Task UpdateInCosmos(DeleteMarketplaceMetadataCommand command)
        {
            var campaignToUpdate = await _campaignCosmosDBServices.GetCampaignByIdAsync(command.OmegaId);
            ManageCosmosExistingData(command, campaignToUpdate);
            //update cosmos campaign
            await _campaignCosmosDBServices.UpdatePIMCampaign(campaignToUpdate, campaignToUpdate.CountryDelegationId);
        }

        internal protected void ManageCosmosExistingData(DeleteMarketplaceMetadataCommand command, Campaign campaignToUpdate)
        {
            if (campaignToUpdate.CampaignMarketplaces != null)
            {
                var campaignMarketplaceToUpdate = campaignToUpdate.CampaignMarketplaces?.SingleOrDefault(x => x.MarketplaceId == command.MarketplaceId);
                //Delete
                if (campaignMarketplaceToUpdate != null)
                {
                    campaignMarketplaceToUpdate.Metadata = null;
                }
            }
        }
    }
}

Estos son los datos que maneja:

using Ald.Omega.Dispatcher.Application.Commands;
using Ald.Omega.Dispatcher.Domain;
using MediatR;

namespace Ald.Omega.Dispatcher.Application.CampaignPIMMetadata
{
    public class DeleteMarketplaceMetadataCommand : IRequest<CommandResult<UpdateMarketplaceMetadataResult>>
    {
        public DeleteMarketplaceMetadataCommand(
            string marketplaceId,
            int campaignId,
            int campaignGroupId,
            string ownerCountryCode,
            string omegaId,
            string user,
            bool draft)
        {
            MarketplaceId = marketplaceId;
            CampaignGroupId = campaignGroupId;
            CampaignId = campaignId;
            OwnerCountryCode = ownerCountryCode;
            OmegaId = omegaId;
            User = user;
            Draft = draft;
        }
        public string MarketplaceId { get; set; }
        public bool Draft { get; set; }
        public int CampaignGroupId { get; set; }
        public int CampaignId { get; set; }
        public string OmegaId { get; set; }
        public string OwnerCountryCode { get; set; }
        public string User { get; set; }
    }
}

using Ald.Omega.Dispatcher.Application.Commands;
using Ald.Omega.Dispatcher.Domain;
using DocumentFormat.OpenXml.Bibliography;
using DocumentFormat.OpenXml.Office2016.Drawing.ChartDrawing;
using DocumentFormat.OpenXml.Presentation;
using DocumentFormat.OpenXml.Spreadsheet;
using DocumentFormat.OpenXml.VariantTypes;
using DocumentFormat.OpenXml.Wordprocessing;
using MediatR;
using RepositoryCosmosDB.Models;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Reflection;
using static Infrastructure.InfrastructureConstants;
using static System.Runtime.InteropServices.JavaScript.JSType;

namespace Ald.Omega.Dispatcher.Application.CampaignPIMMetadata
{
    public record UpdateMarketplaceMetadataResult(UpdateResult Result, Dictionary<string, List<int>> OperationIds);

    public class UpdateMarketplaceMetadataCommand : IRequest<CommandResult<UpdateMarketplaceMetadataResult>>
    {
        public UpdateMarketplaceMetadataCommand(
            string marketplaceId,
            Campaign campaignCosmos,
            int campaignId,
            int campaignGroupId,
            string ownerCountryCode,
            string omegaId,
            List<MetadataModificationProperty> metadataCustomization,
            List<MetadataModificationProperty> currentModel,
            string user=null,
            bool draft=false)
        {
            MarketplaceId = marketplaceId;
            MetadataCustomization = metadataCustomization;
            CampaignGroupId = campaignGroupId;
            CampaignId = campaignId;
            OwnerCountryCode = ownerCountryCode;
            OmegaId = omegaId;
            CampaignCosmos = campaignCosmos;
            CurrentModel = currentModel;
            User = user;
            Draft = draft;
        }
        public string MarketplaceId { get; set; }

        public List<MetadataModificationProperty> MetadataCustomization { get; set; }

        public List<MetadataModificationProperty> CurrentModel { get; set; }

        public int CampaignGroupId { get; set; }
        public int CampaignId { get; set; }
        public string OmegaId { get; set; }
        public string OwnerCountryCode { get; set; }
        public string User { get; set; }
        public Campaign CampaignCosmos { get; set; }

        public bool Draft { get; set; }
        
        public enum MetadataProperty
        {
            PartnerBrand,
            PartnerLogo,
            Currency,
            Vat,
            FirstRegistrationDate,
            Mileage,
            MileageUnitOfMeasure,
            PreviousOwnerCount,
            YearFirstRegistration,
            ConditionType,
            SubconditionType,
            Category,
            WarrantyDuration,
            WarrantyDurationUnitOfMeasure,
            Location,
            Vehicle_MarketplaceId,
            Vehicle_SecondaryMarketplaces,
            Vehicle_VehicleSKU,
            Vehicle_Acceleration,
            Vehicle_AccelerationUnitOfMeasure,
            Vehicle_BodyStyle,
            Vehicle_Brand,
            Vehicle_BulletPoints,
            Vehicle_ColorName,
            Vehicle_ColorMap,
            Vehicle_Configuration,
            Vehicle_CO2Emission,
            Vehicle_CO2EmissionUnitOfMeasure,
            Vehicle_DriveSystem,
            Vehicle_EngineDisplacement,
            Vehicle_EngineDisplacementUnitOfMeasure,
            Vehicle_EngineType,
            Vehicle_EnvironmentalDescription,
            Vehicle_FuelCapacity,
            Vehicle_FuelCapacityUnitOfMeasure,
            Vehicle_FuelEconomyCity,
            Vehicle_FuelEconomyCityUnitOfMeasure,
            Vehicle_FuelEconomyHighway,
            Vehicle_FuelEconomyHighwayUnitOfMeasure,
            Vehicle_FuelEconomyCombined,
            Vehicle_FuelEconomyCombinedUnitOfMeasure,
            Vehicle_FuelType,
            Vehicle_GenericKeywords,
            Vehicle_IncludedFeature,
            Vehicle_Indications,
            Vehicle_InsuranceGroup,
            Vehicle_InteriorColor,
            Vehicle_InteriorColorName,
            Vehicle_ItemDimensionsUnitOfMeasure,
            Vehicle_ItemWeightUnitOfMeasure,
            Vehicle_ItemHeight,
            Vehicle_ItemLength,
            Vehicle_ItemWidth,
            Vehicle_ItemWeight,
            Vehicle_MaximumCompatibleNumberSeats,
            Vehicle_MaximumHorsepower,
            Vehicle_MaximumHorsepowerUnitOfMeasure,
            Vehicle_MaximumOperatingDistance,
            Vehicle_MaximumOutputPower,
            Vehicle_MaximumSpeed,
            Vehicle_MaximumSpeedUnitOfMeasure,
            Vehicle_Model,
            Vehicle_ModelName,
            Vehicle_ModelYearRange,
            Vehicle_NumberOfDoors,
            Vehicle_PaymentSchedule,
            Vehicle_SeatMaterial,
            Vehicle_SpecialFeatures,
            Vehicle_StorageVolume,
            Vehicle_StorageVolumeUnitOfMeasure,
            Vehicle_TireType,
            Vehicle_TransmissionType,
            Vehicle_Wheels,
            Vehicle_WheelMaterial,
            Vehicle_WheelBase,
            Vehicle_WheelBaseUnitOfMeasure,
            Vehicle_Year,
            Vehicle_PartNumber,
            Vehicle_ProductTaxCode,
            Vehicle_EuEnergyLabelEfficiencyClass,
            Vehicle_CustomAttributes_Key,
            Vehicle_CustomAttributes_Value,
            Vehicle_Options,
            Vehicle_CylinderCount,
            Vehicle_TorqueValue,
            Vehicle_TorqueUnit,
            Vehicle_MaxTorqueRpm,
            Vehicle_GearCount,
            Vehicle_GrossCombinationMass,
            Vehicle_GrossVehicleMass,
            Vehicle_ServiceHistory,
            Vehicle_BatteryInformation_AreBatteriesIncluded,
            Vehicle_BatteryInformation_BatteriesRequired,
            Vehicle_BatteryInformation_BatteryCellComposition,
            Vehicle_BatteryInformation_BatteryType,
            Vehicle_BatteryInformation_BatteryWeight,
            Vehicle_BatteryInformation_BatteryWeightUnitOfMeasure,
            Vehicle_BatteryInformation_FlashPoint,
            Vehicle_BatteryInformation_GhsClassificationClass,
            Vehicle_BatteryInformation_HazmatUnitedNationsRegulatoryId,
            Vehicle_BatteryInformation_LithiumBatteryEnergyContent,
            Vehicle_BatteryInformation_LithiumBatteryEnergyContentunitOfMeasure,
            Vehicle_BatteryInformation_LithiumBatteryPackaging,
            Vehicle_BatteryInformation_LithiumBatteryWeight,
            Vehicle_BatteryInformation_LithiumBatteryWeightUnitOfMeasure,
            Vehicle_BatteryInformation_NumberOfBatteries,
            Vehicle_BatteryInformation_NumberOfLithiumIonCells,
            Vehicle_BatteryInformation_NumberOfLithiumMetalCells,
            Vehicle_BatteryInformation_SafetyDataSheetUrl,
            Vehicle_BatteryInformation_SupplierDeclaredDgHzRegulation,
            Vehicle_BatteryInformation_ItemVolume,
            Vehicle_BatteryInformation_ItemVolumeUnitOfMeasure,
            Vehicle_ConditionMaintenanceInfo_MaintenanceInfo_DateIn,
            Vehicle_ConditionMaintenanceInfo_MaintenanceInfo_DateOut,
            Vehicle_ConditionMaintenanceInfo_MaintenanceInfo_Supplier,
            Vehicle_ConditionMaintenanceInfo_MaintenanceInfo_OperationList,
            Vehicle_ConditionMaintenanceInfo_MaintenanceInfo_Mileage,
            Vehicle_ConditionMaintenanceInfo_MaintenanceInfo_MileageUnitOfMeasure,
            Vehicle_TaxHorsepower,
            Vehicle_TaxHorsepowerUnitOfMeasure,
            MultimediaFunctionality,
            Locale,
            Services,
            LegalNotice,
            Description,
            Title,
            ConditionNote,
            FinancialInfo_ExcessMileageRate,
            FinancialInfo_FinancialInstitution,
            FinancialInfo_OneTimeCharges,
            FinancialInfo_SmallPrint,
            FinancialInfo_TotalListPrice,
            FinancialInfo_TypeOfFinancing,
            FinancialInfo_UnderMileageRate,
            VehicleType,
            CountrySource,
        }
    }
    /// <summary>
    /// Key value 
    /// </summary>
    public class MetadataModificationProperty
    {
        /// <summary>
        /// 
        /// </summary>
        public string Key { get; set; }
        /// <summary>
        /// 
        /// </summary>
        public string Value { get; set; }

        public override bool Equals(object obj)
        {
            if(obj is MetadataModificationProperty other)
            {
                return Key == other.Key && Value == other.Value;
            }
            return false;
        }

        public override int GetHashCode()
        {
            return HashCode.Combine(Key, Value);
        }
    }
}


Te paso una clase de test parecida para que la tomes de ejemplo:

using Ald.Omega.Dispatcher.Application.CampaignPIMImages;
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
using static Infrastructure.InfrastructureConstants;

namespace Ald.Omega.Dispatcher.Application.Tests.PIM
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class DeleteMarketplaceImagesCommandHandlerTest_L0
    {
        Mock<IValidator<DeleteMarketplaceImagesCommand>> _validator = null;
        private Fixture _fixture;
        Mock<IPlasmaLogger> _plasmaLogger;
        Mock<ICampaignRepository> _campaignRepository;
        Mock<IMapper> _mapper;
        Mock<ICampaignCosmosDBServices> _campaignCosmosDBServices;
        private readonly Dictionary<string, List<int>> operations;

        public DeleteMarketplaceImagesCommandHandlerTest_L0()
        {
            operations = new Dictionary<string, List<int>>()
            {
                { "key",new List<int>(){1} }
            };
            _plasmaLogger = new Mock<IPlasmaLogger>();
            _mapper = new Mock<IMapper>();
            _campaignRepository = new Mock<ICampaignRepository>(MockBehavior.Strict);
            _campaignCosmosDBServices = new Mock<ICampaignCosmosDBServices>(MockBehavior.Strict);

            _fixture = new Fixture();
            _fixture.Inject(1);
            _fixture.Inject<int?>(1);
            _fixture.Inject<double>(1);
            _fixture.Inject<decimal>(1);
            _fixture.Inject<double?>(1);
            _fixture.Inject<decimal?>(1);
            _fixture.Inject("-");
            _fixture.Inject<bool?>(null);

            _campaignCosmosDBServices.Setup(p => p.GetCampaignByIdAsync(It.IsAny<string>())).ReturnsAsync(CurrentData("CMS"));
            _campaignCosmosDBServices.Setup(p => p.UpdatePIMCampaign(It.IsAny<Campaign>(), It.IsAny<string>())).ReturnsAsync(CurrentData("CMS"));

            //_campaignRepository.Setup(p => p.AddEvolutionUpdatePricingGroups(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>()));
            _campaignRepository.Setup(p => p.UpdateMarketplaceImages(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(),It.IsAny<bool>())).Returns(operations);

            _validator = new Mock<IValidator<DeleteMarketplaceImagesCommand>>();
            _validator.Setup(x => x.Validate(It.IsAny<DeleteMarketplaceImagesCommand>())).Returns(new FluentValidation.Results.ValidationResult());
        }

        [Fact]
        public async Task Handle_WithCorrectDataDifferentData_NoException()
        {
            // arrange
            var sut = InitSut();
            sut.Setup(p => p.UpdateInCosmos(It.IsAny<DeleteMarketplaceImagesCommand>()));
            var command = _fixture.Create<DeleteMarketplaceImagesCommand>();

            // act
            var result = await sut.Object.Handle(command);

            // assert
            //_campaignRepository.Verify(p => p.AddEvolutionUpdatePricingGroups(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>()), Times.Never);
            _campaignRepository.Verify(p => p.UpdateMarketplaceImages(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(),It.IsAny<bool>()), Times.Once);
            sut.Verify(p => p.UpdateInCosmos(command), Times.Once);

            result.IsSuccessful.Should().BeTrue();
            result.Result.OperationIds.Should().BeEquivalentTo(operations);
            result.Result.Result.Should().Be(UpdateResult.Ok);
        }

        [Fact]
        public async Task Handle_WithNoValidation_ErrorsInResult()
        {
            //Arrange
            var errorMessage = "Error";
            var validatorCustom = new Mock<IValidator<DeleteMarketplaceImagesCommand>>();
            var resultValidation = new FluentValidation.Results.ValidationResult()
            {
                Errors = new List<FluentValidation.Results.ValidationFailure>()
                {
                    new FluentValidation.Results.ValidationFailure()
                    {
                        ErrorMessage = errorMessage,
                        ErrorCode="100",
                        PropertyName="Test"
                    }
                }
            };

            validatorCustom.Setup(x => x.Validate(It.IsAny<DeleteMarketplaceImagesCommand>())).Returns(resultValidation);

            var sut = InitSut(_validatorParam: validatorCustom);

            var command = _fixture.Create<DeleteMarketplaceImagesCommand>();

            //Act
            var result = await sut.Object.Handle(command);

            //Assert
            //_campaignRepository.Verify(p => p.AddEvolutionUpdateImagesGroups(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>()), Times.Never);
            _campaignRepository.Verify(p => p.UpdateMarketplaceImages(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(),It.IsAny<bool>()), Times.Never);
            sut.Verify(p => p.UpdateInCosmos(command), Times.Never);

            result.IsSuccessful.Should().BeFalse();
            result.Result.Should().BeNull();
            result.Errors.Should().HaveCount(1);
            result.Errors.First().Message.Should().Be(errorMessage);
        }

        private Campaign CurrentData(string marketplaceId)
        {
            return new Campaign()
            {
                CampaignMarketplaces = new List<CampaignMarketplace>()
                {
                    new CampaignMarketplace()
                    {
                        MarketplaceId = marketplaceId
                    }
                }
            };
        }

        private Mock<DeleteMarketplaceImagesCommandHandler> InitSut(Mock<ICampaignCosmosDBServices> _campaignCosmosDBServicesParam = null, Mock<IValidator<DeleteMarketplaceImagesCommand>> _validatorParam = null)
        {
            var sut = new Mock<DeleteMarketplaceImagesCommandHandler>(
                (_validatorParam != null ? _validatorParam.Object : _validator.Object),
                _campaignRepository.Object,
                (_campaignCosmosDBServicesParam != null ? _campaignCosmosDBServicesParam.Object : _campaignCosmosDBServices.Object),
                _plasmaLogger.Object,
                _mapper.Object)
            {
                CallBase = true
            };

            return sut;
        }
    }
}
