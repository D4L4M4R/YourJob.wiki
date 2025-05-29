Ahora me dicen que revise la cobertura de código para sonarqube de esta clase:

using Ald.Omega.Dispatcher.Application.Campaigns;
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
using System.Reflection;
using System.Threading;
using System.Threading.Tasks;
using static Infrastructure.InfrastructureConstants;
using CampaignMarketplace = RepositoryCosmosDB.Models.CampaignMarketplace;

namespace Ald.Omega.Dispatcher.Application.CampaignPIMMetadata
{
    public class UpdateMarketplaceMetadataCommandHandler : IRequestHandler<UpdateMarketplaceMetadataCommand, CommandResult<UpdateMarketplaceMetadataResult>>
    {
        private readonly IValidator<UpdateMarketplaceMetadataCommand> _validator;       
        private readonly IValidator<MetadataCommand> _campaignMetadataValidator;
        private readonly ICampaignRepository _campaignRepository;
        private readonly ICampaignCosmosDBServices _campaignCosmosDBServices;
        private readonly IPlasmaLogger _plasmaLogger;
        private readonly IMapper _mapper;

        private static readonly SemaphoreSlim _semaphore = new SemaphoreSlim(1, 1);

        public UpdateMarketplaceMetadataCommandHandler(
            IValidator<UpdateMarketplaceMetadataCommand> validator,
            IValidator<MetadataCommand> campaignMetadataValidator,
            ICampaignRepository campaignRepository,
            ICampaignCosmosDBServices campaignCosmosDBServices,
            IPlasmaLogger plasmaLogger,
            IMapper mapper)
        {
            _validator = validator ?? throw new ArgumentNullException(nameof(validator));
            _campaignMetadataValidator = campaignMetadataValidator ?? throw new ArgumentNullException(nameof(campaignMetadataValidator));
            _plasmaLogger = plasmaLogger;
            _mapper = mapper;
            _campaignRepository = campaignRepository;
            _campaignCosmosDBServices = campaignCosmosDBServices;
        }

        public async Task<CommandResult<UpdateMarketplaceMetadataResult>> Handle(UpdateMarketplaceMetadataCommand command, CancellationToken cancellationToken = default)
        {
            var result = new Dictionary<string, List<string>>();
            Dictionary<string, List<int>> operationIds = null;
            var resultValidation = _validator.Validate(command);
            var metadataCommand = CreateMetadataCommand(command.CampaignCosmos, command.OwnerCountryCode);

            if (!resultValidation.IsValid)
            {
                return await Task.FromResult(new CommandResult<UpdateMarketplaceMetadataResult>(resultValidation.Errors.Select(e => new CommandError(e.ErrorCode, e.PropertyName, e.ErrorMessage))));
            }
            try
            {
                SetMetadataModificationProperties(metadataCommand, command.MetadataCustomization);
                await _semaphore.WaitAsync();

                if (command.CurrentModel!=null && command.CurrentModel.Count>0 && CheckEqual(command.CurrentModel, command.MetadataCustomization))
                {
                    var userNote = string.IsNullOrEmpty(command.User) ? "" : $"User: {command.User}. ";
                    _campaignRepository.AddEvolutionUpdateMetadataGroups(command.CampaignId, source: "Update Marketplace metadata", notes: $"{userNote}Metadata for the marketplace {command.MarketplaceId} are not being modified");
                    return await Task.FromResult(new CommandResult<UpdateMarketplaceMetadataResult>(new UpdateMarketplaceMetadataResult(UpdateResult.ModificationNotMade, OperationIds: null)));
                }
                resultValidation = _campaignMetadataValidator.Validate(metadataCommand);
                if (!resultValidation.IsValid)
                {
                    return await Task.FromResult(new CommandResult<UpdateMarketplaceMetadataResult>(resultValidation.Errors.Select(e => new CommandError(e.ErrorCode, e.PropertyName, e.ErrorMessage))));
                }
                operationIds = _campaignRepository.UpdateMarketplaceMetadata(new UpdateMetadataInfo(command.CampaignGroupId, command.CampaignId, command.MarketplaceId, command.OwnerCountryCode, command.User, draft: command.Draft));
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, errorDescription: $"Error updating pricing groups in SQL: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            finally
            {
                _semaphore.Release();
            }

            await UpdateInCosmos(command.CampaignCosmos.CosmosId, command.MarketplaceId, command.MetadataCustomization);
            return await Task.FromResult(new CommandResult<UpdateMarketplaceMetadataResult>(new UpdateMarketplaceMetadataResult(UpdateResult.Ok, operationIds)));
        }
        
        internal protected virtual bool CheckEqual(List<MetadataModificationProperty> currentModel, List<MetadataModificationProperty> newModel)
        {
            return currentModel.OrderBy(x => x.Key).ThenBy(x => x.Value).SequenceEqual(newModel.OrderBy(x => x.Key).ThenBy(x => x.Value));
        }


        internal virtual protected async Task UpdateInCosmos(string omegaId, string marketplaceId, List<MetadataModificationProperty> command)
        {
            //Update in Cosmos				
            try
            {
                var campaignToUpdate = await _campaignCosmosDBServices.GetCampaignByIdAsync(omegaId);
                ManageCosmosExistingData(marketplaceId, campaignToUpdate, command);
                await _campaignCosmosDBServices.UpdatePIMCampaign(campaignToUpdate, campaignToUpdate.CountryDelegationId);
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(omegaId, LogCodes.Error, errorDescription: "Error updating images in Cosmos.", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
        }

        internal protected void ManageCosmosExistingData(string marketplaceId, Campaign campaignToUpdate, List<MetadataModificationProperty> dictionary)
        {
            var upsertingCampaignMarketplace = new CampaignMarketplace()
            {
                MarketplaceId = marketplaceId,
                Metadata = _mapper.Map<List<RepositoryCosmosDB.Models.MetadataProperty>>(dictionary)
            };
            if (campaignToUpdate.CampaignMarketplaces == null)
            {
                campaignToUpdate.CampaignMarketplaces = [upsertingCampaignMarketplace];
            }
            else
            {
                var campaignMarketplaceToUpdate = campaignToUpdate.CampaignMarketplaces?.SingleOrDefault(x => x.MarketplaceId == marketplaceId);
                //Already exist
                if (campaignMarketplaceToUpdate == null)
                {
					campaignToUpdate.CampaignMarketplaces.Add(upsertingCampaignMarketplace);
				}
                else
                {
					campaignMarketplaceToUpdate.Metadata = _mapper.Map<List<RepositoryCosmosDB.Models.MetadataProperty>>(dictionary);
				}
            }
        }
        internal protected virtual void SetMetadataModificationProperties(MetadataCommand model, List<MetadataModificationProperty> campaignModelModification)
        {
            foreach (var entry in campaignModelModification)
            {
                string key = entry.Key;
                if (!Enum.IsDefined(typeof(UpdateMarketplaceMetadataCommand.MetadataProperty), key))
                {
                    throw new Exception("Key not exits in MetadataProperty enum");
                }

                var propertyPath = key.Replace("_", ".");
                var value = entry.Value;

                SetNestedProperty(model, propertyPath.Split('.'), 0, value);
            }
        }

        private void SetNestedProperty(object model, string[] properties, int index, string value)
        {
            if (model == null || index >= properties.Length) return;

            PropertyInfo propInfo = model.GetType().GetProperty(properties[index]);

            if (propInfo == null)
                throw new Exception($"Metadata property info not found for {properties[index]}");

            if (index == properties.Length - 1)
                propInfo.SetValue(model, Convert.ChangeType(value, propInfo.PropertyType));
            else
            {
                var nextModel = propInfo.GetValue(model);
                if (nextModel == null)
                {
                    nextModel = Activator.CreateInstance(propInfo.PropertyType);
                    propInfo.SetValue(model, nextModel);
                }

                SetNestedProperty(nextModel, properties, index + 1, value);
            }
        }

        /// <summary>
        /// Create Metadata command
        /// </summary>
        /// <param name="campaignModel"></param>
        /// <returns></returns>
        internal protected virtual MetadataCommand CreateMetadataCommand(Campaign campaignModel, string owner = null)
        {
            if (campaignModel is null)
            {
                throw new ArgumentNullException(nameof(campaignModel));
            }

            if (!(campaignModel?.I18NItems?.Any() ?? false))
            {
                throw new ArgumentNullException("I18NItems cannot be null.");
            }

            var i18NItem = campaignModel?.I18NItems[0];
            var vehicle = i18NItem?.Car;
            var vehicleType = i18NItem?.Type;

            var vehicleSKUCommand = (vehicle?.VehicleSKU != null) ? new VehicleSKUCommand(vehicle?.VehicleSKU?.VehicleId, vehicle?.VehicleSKU?.Vin, vehicle?.VehicleSKU?.PlateNumber) : null;
            var customAttributesCommand = (vehicle?.CustomAttributes != null) ? CreateCustomAttributeCommand(vehicle?.CustomAttributes) : null;
            var batteryInformationCommand = (vehicle?.BatteryInformation != null) ? new BatteryInformationCommand(vehicle?.BatteryInformation?.AreBatteriesIncluded, vehicle?.BatteryInformation?.BatteriesRequired, vehicle?.BatteryInformation?.BatteryCellComposition, vehicle?.BatteryInformation?.BatteryType, vehicle?.BatteryInformation?.BatteryWeight, vehicle?.BatteryInformation?.BatteryWeightUnitOfMeasure, vehicle?.BatteryInformation?.FlashPoint, vehicle?.BatteryInformation?.GhsClassificationClass, vehicle?.BatteryInformation?.HazmatUnitedNationsRegulatoryId, vehicle?.BatteryInformation?.LithiumBatteryEnergyContent, vehicle?.BatteryInformation?.LithiumBatteryEnergyContentunitOfMeasure, vehicle?.BatteryInformation?.LithiumBatteryPackaging, vehicle?.BatteryInformation?.LithiumBatteryWeight, vehicle?.BatteryInformation?.LithiumBatteryWeightUnitOfMeasure, vehicle?.BatteryInformation?.NumberOfBatteries, vehicle?.BatteryInformation?.NumberOfLithiumIonCells, vehicle?.BatteryInformation?.NumberOfLithiumMetalCells, vehicle?.BatteryInformation?.SafetyDataSheetUrl, vehicle?.BatteryInformation?.SupplierDeclaredDgHzRegulation, vehicle?.BatteryInformation?.ItemVolume, vehicle?.BatteryInformation?.ItemVolumeUnitOfMeasure) : null;
            var financialInfoCommand = (i18NItem?.FinancialInfo != null) ? new FinancialInfoCommand(i18NItem?.FinancialInfo?.ExcessMileageRate, i18NItem?.FinancialInfo?.FinancialInstitution, i18NItem?.FinancialInfo?.OneTimeCharges, i18NItem?.FinancialInfo?.SmallPrint, i18NItem?.FinancialInfo?.TotalListPrice, i18NItem?.FinancialInfo?.TypeOfFinancing, i18NItem?.FinancialInfo?.UnderMileageRate) : null;
            var conditionMaintenanceInfoCommand = (vehicle?.ConditionMaintenanceInfo != null) ? CreateConditionMaintenanceInfoCommand(vehicle.ConditionMaintenanceInfo.MaintenanceInfo.ToList()) : null;

            var vehicleCommand = new VehicleCommand(vehicleSKU: vehicleSKUCommand,
                                                         acceleration: vehicle.Acceleration,
                                                         accelerationUnitOfMeasure: vehicle.AccelerationUnitOfMeasure,
                                                         bodyStyle: vehicle.BodyStyle,
                                                         brand: vehicle.Brand,
                                                         bulletPoints: vehicle.BulletPoints,
                                                         colorName: vehicle.ColorName,
                                                         colorMap: vehicle.ColorMap,
                                                         configuration: vehicle.Configuration,
                                                         cO2Emission: vehicle.CO2Emission,
                                                         cO2EmissionUnitOfMeasure: vehicle.CO2EmissionUnitOfMeasure,
                                                         driveSystem: vehicle.DriveSystem,
                                                         engineDisplacement: vehicle.EngineDisplacement,
                                                         engineDisplacementUnitOfMeasure: vehicle.EngineDisplacementUnitOfMeasure,
                                                         engineType: vehicle.EngineType,
                                                         environmentalDescription: vehicle.EnvironmentalDescription,
                                                         fuelCapacity: vehicle.FuelCapacity,
                                                         fuelCapacityUnitOfMeasure: vehicle.FuelCapacityUnitOfMeasure,
                                                         fuelEconomyCity: vehicle.FuelEconomyCity,
                                                         fuelEconomyCityUnitOfMeasure: vehicle.FuelEconomyCityUnitOfMeasure,
                                                         fuelEconomyHighway: vehicle.FuelEconomyHighway,
                                                         fuelEconomyHighwayUnitOfMeasure: vehicle.FuelEconomyHighwayUnitOfMeasure,
                                                         fuelEconomyCombined: vehicle.FuelEconomyCombined,
                                                         fuelEconomyCombinedUnitOfMeasure: vehicle.FuelEconomyHighwayUnitOfMeasure,
                                                         fuelType: vehicle.FuelType,
                                                         genericKeywords: vehicle.GenericKeywords,
                                                         includedFeature: vehicle.IncludedFeature,
                                                         indications: vehicle.Indications,
                                                         insuranceGroup: vehicle.InsuranceGroup,
                                                         interiorColor: vehicle.InteriorColor,
                                                         interiorColorName: vehicle.InteriorColorName,
                                                         itemDimensionsUnitOfMeasure: vehicle.ItemDimensionsUnitOfMeasure,
                                                         itemWeightUnitOfMeasure: vehicle.ItemWeightUnitOfMeasure,
                                                         itemHeight: vehicle.ItemHeight,
                                                         itemLength: vehicle.ItemLength,
                                                         itemWidth: vehicle.ItemWidth,
                                                         itemWeight: vehicle.ItemWeight,
                                                         maximumCompatibleNumberSeats: vehicle.MaximumCompatibleNumberSeats,
                                                         maximumHorsepower: vehicle.MaximumHorsepower,
                                                         maximumHorsepowerUnitOfMeasure: vehicle.MaximumHorsepowerUnitOfMeasure,
                                                         maximumOperatingDistance: vehicle.MaximumOperatingDistance,
                                                         maximumOutputPower: vehicle.MaximumOutputPower,
                                                         maximumSpeed: vehicle.MaximumSpeed,
                                                         maximumSpeedUnitOfMeasure: vehicle.MaximumSpeedUnitOfMeasure,
                                                         model: vehicle.Model,
                                                         modelName: vehicle.ModelName,
                                                         modelYearRange: vehicle.ModelYearRange,
                                                         numberOfDoors: vehicle.NumberOfDoors,
                                                         paymentSchedule: vehicle.PaymentSchedule,
                                                         seatMaterial: vehicle.SeatMaterial,
                                                         specialFeatures: vehicle.SpecialFeatures,
                                                         storageVolume: vehicle.StorageVolume,
                                                         storageVolumeUnitOfMeasure: vehicle.StorageVolumeUnitOfMeasure,
                                                         tireType: vehicle.TireType,
                                                         transmissionType: vehicle.TransmissionType,
                                                         wheels: vehicle.Wheels,
                                                         wheelMaterial: vehicle.WheelMaterial,
                                                         wheelBase: vehicle.WheelBase,
                                                         wheelBaseUnitOfMeasure: vehicle.WheelBaseUnitOfMeasure,
                                                         year: vehicle.Year,
                                                         partNumber: vehicle.PartNumber,
                                                         productTaxCode: vehicle.ProductTaxCode,
                                                         euEnergyLabelEfficiencyClass: vehicle.EuEnergyLabelEfficiencyClass,
                                                         customAttributes: customAttributesCommand,
                                                         options: vehicle.Options,
                                                         cylinderCount: vehicle.CylinderCount,
                                                         torqueValue: vehicle.TorqueValue,
                                                         torqueUnit: vehicle.TorqueUnit,
                                                         maxTorqueRpm: vehicle.MaxTorqueRpm,
                                                         gearCount: vehicle.GearCount,
                                                         grossCombinationMass: vehicle.GrossCombinationMass,
                                                         grossVehicleMass: vehicle.GrossVehicleMass,
                                                         serviceHistory: vehicle.ServiceHistory,
                                                         batteryInformation: batteryInformationCommand,
                                                         conditionMaintenanceInfo: conditionMaintenanceInfoCommand,
                                                         taxHorsepower: vehicle.TaxHorsepower,
                                                         taxHorsepowerUnitOfMeasure: vehicle.TaxHorsepowerUnitOfMeasure,
                                                         marketplaceId: campaignModel.MarketplaceId,
                                                         secondaryMarketplaces: campaignModel.SecondaryMarketplaces
                                                        );

            var metadataCommand = new MetadataCommand(partnerBrand: campaignModel?.PartnerBrand,
                                                partnerLogo: campaignModel?.PartnerLogo,
                                                currency: campaignModel?.Currency,
                                                vat: campaignModel.Vat,
                                                firstRegistrationDate: campaignModel?.FirstRegistrationDate.ToString(),
                                                mileage: campaignModel?.Mileage,
                                                mileageUnitOfMeasure: campaignModel?.MileageUnitOfMeasure,
                                                previousOwnerCount: campaignModel?.PreviousOwnerCount,
                                                yearFirstRegistration: campaignModel?.YearFirstRegistration,
                                                conditionType: campaignModel?.ConditionType,
                                                subconditionType: campaignModel?.SubconditionType,
                                                category: campaignModel?.Category,
                                                warrantyDuration: campaignModel?.WarrantyDuration,
                                                warrantyDurationUnitOfMeasure: campaignModel?.WarrantyDurationUnitOfMeasure,
                                                location: campaignModel?.Location,
                                                vehicle: vehicleCommand,
                                                multimediaFunctionality: vehicle?.MultimediaFunctionality,
                                                locale: campaignModel?.I18NItems[0].Locale,
                                                services: campaignModel?.I18NItems[0].Services,
                                                legalNotice: campaignModel?.I18NItems[0].LegalNotice,
                                                description: campaignModel?.I18NItems[0].Description,
                                                title: campaignModel?.I18NItems[0].Title,
                                                conditionNote: campaignModel?.I18NItems[0].ConditionNote,
                                                financialInfo: financialInfoCommand,
                                                vehicleType: vehicleType,
                                                countrySource: campaignModel?.CountrySource,
                                                isDraft: campaignModel?.Draft,
                                                owner: owner
                                               );
            return metadataCommand;
        }

        internal protected virtual List<CustomAttributeCommand> CreateCustomAttributeCommand(List<CustomAttribute> customAttributesModel)
        {
            List<CustomAttributeCommand> customAttributesCommand = new List<CustomAttributeCommand>();
            if (customAttributesModel?.Any() ?? false)
            {
                foreach (var customAttribute in customAttributesModel)
                {
                    customAttributesCommand.Add(new CustomAttributeCommand(customAttribute.Key, customAttribute.Value));
                }
            }
            return customAttributesCommand;
        }

        internal protected virtual ConditionMaintenanceInfoCommand CreateConditionMaintenanceInfoCommand(List<MaintenanceInfo> maintenanceInfoModels)
        {
            List<MaintenanceInfoCommand> maintenanceInfoCommands = new List<MaintenanceInfoCommand>();
            if (maintenanceInfoModels?.Any() ?? false)
            {
                foreach (var maintenanceInfo in maintenanceInfoModels)
                {
                    maintenanceInfoCommands.Add(new MaintenanceInfoCommand(maintenanceInfo.DateIn, maintenanceInfo.DateOut, maintenanceInfo.Supplier, maintenanceInfo.OperationList, maintenanceInfo.Mileage, maintenanceInfo.MileageUnitOfMeasure));
                }
            }
            var conditionMaintenanceInfoCommand = new ConditionMaintenanceInfoCommand(maintenanceInfoCommands);
            return conditionMaintenanceInfoCommand;
        }
    }
}


Estos son los tests que hay:

using Ald.Omega.Dispatcher.Application.CampaignPIMMetadata;

using Ald.Omega.Dispatcher.Application.Campaigns;
using Ald.Omega.Dispatcher.Application.Campaigns.CampaignValidation;
using Ald.Omega.Dispatcher.Application.Tests.Factories;
using Ald.Omega.Dispatcher.Application.Validations;
using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Parameters;
using Ald.Omega.PlasmaLogger.Interfaces;
using AutoFixture;
using AutoMapper;
using CosmosDBServices.CampaignServices;
using FluentAssertions;
using FluentValidation;
using Infrastructure;
using MarketplaceCommunicator;
using Microsoft.Extensions.Options;
using Moq;
using Omega.Business.Base.Enums;
using Omega.Business.Models.Campaign;
using RepositoryCosmosDB.Models;
using RepositorySQLServer.Repositories;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Linq;
using System.Runtime.CompilerServices;
using System.Text;
using System.Threading.Tasks;
using Xunit;
using static Ald.Omega.Dispatcher.Domain.SimplyCampaignSQL;
using static Infrastructure.InfrastructureConstants;
using CampaignMarketplace = RepositoryCosmosDB.Models.CampaignMarketplace;

namespace Ald.Omega.Dispatcher.Application.Tests
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class UpdateMarketplaceMetadataCommandHandlerTest_L0
    {
        Mock<IValidator<UpdateMarketplaceMetadataCommand>> _validator = null;
        Mock<IMarketplaceDelegationRepository> _mkDelegationRepository;
        Mock<IValidator<MetadataCommand>> _validatorMetadata = null;
        private Fixture _fixture;
        Mock<IPlasmaLogger> _plasmaLogger;
        Mock<ICampaignRepository> _campaignRepository;
        Mock<IMapper> _mapper;
        protected readonly IOptions<ServiceSettings> _serviceSettings;
        Mock<ICampaignCosmosDBServices> _campaignCosmosDBServices;
        private readonly Dictionary<string, List<int>> operations;
        Campaign cosmosCampaign;

        public UpdateMarketplaceMetadataCommandHandlerTest_L0()
        {
            _mkDelegationRepository = new Mock<IMarketplaceDelegationRepository>();
            var restrictionsDict = new Dictionary<string, IEnumerable<Domain.Views.RestrictionView>>();
            _mkDelegationRepository.Setup(x => x.GetMarketplaceRestrictions(It.IsAny<List<string>>(), It.IsAny<string>())).Returns(restrictionsDict);

            _serviceSettings = Options.Create<ServiceSettings>(SettingsFactory.GetServiceSettings());
            operations = new Dictionary<string, List<int>>()
            {
                { "key",new List<int>(){1} }
            };
            _plasmaLogger = new Mock<IPlasmaLogger>(); ;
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
            _fixture.Inject(Guid.NewGuid().ToString());
            _fixture.Inject<bool?>(null);

            _campaignCosmosDBServices.Setup(p => p.GetCampaignByIdAsync(It.IsAny<string>())).ReturnsAsync(CurrentData("CMS"));

            _campaignCosmosDBServices.Setup(p => p.UpdatePIMCampaign(It.IsAny<Campaign>(), It.IsAny<string>())).ReturnsAsync(CurrentData("CMS"));


            _campaignRepository.Setup(p => p.AddEvolutionUpdateMetadataGroups(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>()));
            _campaignRepository.Setup(p => p.UpdateMarketplaceMetadata(It.IsAny<UpdateMetadataInfo>(), It.IsAny<string>())).Returns(operations);

            _validator = new Mock<IValidator<UpdateMarketplaceMetadataCommand>>();
            _validator.Setup(x => x.Validate(It.IsAny<UpdateMarketplaceMetadataCommand>())).Returns(new FluentValidation.Results.ValidationResult());

            _validatorMetadata = new Mock<IValidator<MetadataCommand>>();
            _validatorMetadata.Setup(x => x.Validate(It.IsAny<MetadataCommand>())).Returns(new FluentValidation.Results.ValidationResult());
            cosmosCampaign = CampaignTestFactory.GetCorrectCampaign("1", DateTime.Now, 2020, "Ford", "Fiesta", "Hatchback", "1");
        }

        [Fact]
        public async Task Handle_WithCorrectDataDifferentData_NoException()
		{
			// arrange
			var sut = InitSut();
			sut.Setup(p => p.CheckEqual(It.IsAny<List<MetadataModificationProperty>>(), It.IsAny<List<MetadataModificationProperty>>())).Returns(false);
			sut.Setup(p => p.UpdateInCosmos(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<List<MetadataModificationProperty>>()));
			sut.Setup(p => p.CreateMetadataCommand(It.IsAny<Campaign>(), It.IsAny<string>())).Returns(new MetadataCommand());
			sut.Setup(p => p.SetMetadataModificationProperties(It.IsAny<MetadataCommand>(), It.IsAny<List<MetadataModificationProperty>>()));

			UpdateMarketplaceMetadataCommand command = FillUpdateMkMetadataCommand();

			// act
			var result = await sut.Object.Handle(command);

			// assert
			_campaignRepository.Verify(p => p.AddEvolutionUpdateMetadataGroups(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>()), Times.Never);
			_campaignRepository.Verify(p => p.UpdateMarketplaceMetadata(It.IsAny<UpdateMetadataInfo>(), It.IsAny<string>()), Times.Once);
			result.IsSuccessful.Should().BeTrue();
			result.Result.OperationIds.Should().BeEquivalentTo(operations);
			result.Result.Result.Should().Be(UpdateResult.Ok);
		}

		private UpdateMarketplaceMetadataCommand FillUpdateMkMetadataCommand(string marketplaceId = "CMS")
		{
            Fixture fixtureAux = new();
            fixtureAux.Inject(cosmosCampaign);
            var command = fixtureAux.Create<UpdateMarketplaceMetadataCommand>();
            command.MarketplaceId = marketplaceId;
			command.User = "user";
            return command;			
		}

		[Fact]
        public async Task Handle_WithEmptyData_NoException()
        {
            // arrange
            var sut = InitSut();
            sut.Setup(p => p.CheckEqual(It.IsAny<List<MetadataModificationProperty>>(), It.IsAny<List<MetadataModificationProperty>>())).Returns(false);
            sut.Setup(p => p.CreateMetadataCommand(It.IsAny<Campaign>(), It.IsAny<string>())).Returns(new MetadataCommand());
            sut.Setup(p => p.SetMetadataModificationProperties(It.IsAny<MetadataCommand>(), It.IsAny<List<MetadataModificationProperty>>()));
            sut.Setup(p => p.UpdateInCosmos(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<List<MetadataModificationProperty>>()));
			UpdateMarketplaceMetadataCommand command = FillUpdateMkMetadataCommand();
			command.MetadataCustomization = null;

            // act
            var result = await sut.Object.Handle(command);

            // assert
            _campaignRepository.Verify(p => p.AddEvolutionUpdateMetadataGroups(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>()), Times.Never);
            _campaignRepository.Verify(p => p.UpdateMarketplaceMetadata(It.IsAny<UpdateMetadataInfo>(), It.IsAny<string>()), Times.Once);
            result.IsSuccessful.Should().BeTrue();
            result.Result.OperationIds.Should().BeEquivalentTo(operations);
            result.Result.Result.Should().Be(UpdateResult.Ok);
        }
        [Fact]
        public async Task Handle_WithNoValidation_ErrorsInResult()
        {
            // arrange
            var errorMessage = "Error";
            var validatorCustom = new Mock<IValidator<UpdateMarketplaceMetadataCommand>>();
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

            validatorCustom.Setup(x => x.Validate(It.IsAny<UpdateMarketplaceMetadataCommand>())).Returns(resultValidation);

            var sut = InitSut(_validatorParam: validatorCustom);
			UpdateMarketplaceMetadataCommand command = FillUpdateMkMetadataCommand();

			// act
			var result = await sut.Object.Handle(command);

            // assert
            _campaignRepository.Verify(p => p.AddEvolutionUpdateMetadataGroups(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>()), Times.Never);
            _campaignRepository.Verify(p => p.UpdateMarketplaceMetadata(It.IsAny<UpdateMetadataInfo>(), It.IsAny<string>()), Times.Never);
            result.IsSuccessful.Should().BeFalse();
            result.Result.Should().BeNull();
            result.Errors.Should().HaveCount(1);
            result.Errors.First().Message.Should().Be(errorMessage);
        }

        [Fact]
        public async Task Handle_WithNoMetadataCommandValidation_ErrorsInResult()
        {
            // arrange
            var errorMessage = "Error";
            var validatorCustom = new Mock<IValidator<MetadataCommand>>();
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

            validatorCustom.Setup(x => x.Validate(It.IsAny<MetadataCommand>())).Returns(resultValidation);

            var sut = InitSut(_metadataValidatorParam: validatorCustom.Object);
            sut.Setup(p => p.SetMetadataModificationProperties(It.IsAny<MetadataCommand>(), It.IsAny<List<MetadataModificationProperty>>()));
            sut.Setup(p => p.CheckEqual(It.IsAny<List<MetadataModificationProperty>>(), It.IsAny<List<MetadataModificationProperty>>())).Returns(false);

            var marketplaceId = "CMS";
			UpdateMarketplaceMetadataCommand command = FillUpdateMkMetadataCommand(marketplaceId);

			// act
			var result = await sut.Object.Handle(command);

            // assert
            _campaignRepository.Verify(p => p.AddEvolutionUpdateMetadataGroups(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>()), Times.Never);
            _campaignRepository.Verify(p => p.UpdateMarketplaceMetadata(It.IsAny<UpdateMetadataInfo>(), It.IsAny<string>()), Times.Never);
            result.IsSuccessful.Should().BeFalse();
            result.Result.Should().BeNull();
            result.Errors.Should().HaveCount(1);
            result.Errors.First().Message.Should().Be(errorMessage);
        }
        [Fact]
        public async Task Handle_WithValidationAndDictionary_NoException_L1()
        {
            // arrange
            var sut = InitSut(_metadataValidatorParam: new MetadataCommandValidator(_mkDelegationRepository.Object));
            var metadataCommand = CampaignCommandsFactory.CreateMetadataCommand(CampaignCommandsFactory.FillCampaignModelCreation());
            sut.Setup(p => p.CreateMetadataCommand(It.IsAny<Campaign>(), It.IsAny<string>())).Returns(metadataCommand);
			UpdateMarketplaceMetadataCommand command = FillUpdateMkMetadataCommand();
			command.MetadataCustomization = new List<MetadataModificationProperty>{ new MetadataModificationProperty { Key="Title", Value="NEW_TITLE"}};
            // act
            var result = await sut.Object.Handle(command);

            // assert
            _campaignRepository.Verify(p => p.AddEvolutionUpdateMetadataGroups(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>()), Times.Never);
            _campaignRepository.Verify(p => p.UpdateMarketplaceMetadata(It.IsAny<UpdateMetadataInfo>(), It.IsAny<string>()), Times.Once);

            result.IsSuccessful.Should().BeTrue();
            result.Result.OperationIds.Should().BeEquivalentTo(operations);
            result.Result.Result.Should().Be(UpdateResult.Ok);
        }
        [Fact]
        public async Task Handle_WithoutSomeProperties_HasErrors_L1()
        {
            // arrange
            var sut = InitSut(_metadataValidatorParam: new MetadataCommandValidator(_mkDelegationRepository.Object));
            var metadataCommand = CampaignCommandsFactory.CreateMetadataCommand(CampaignCommandsFactory.FillCampaignModelCreation());
            sut.Setup(p => p.CreateMetadataCommand(It.IsAny<Campaign>(), It.IsAny<string>())).Returns(metadataCommand);
			UpdateMarketplaceMetadataCommand command = FillUpdateMkMetadataCommand();

			command.MetadataCustomization = new List<MetadataModificationProperty> { new MetadataModificationProperty { Key = "Title", Value = "NEW_TITLE" } };
            // act
            var result = await sut.Object.Handle(command);

            // assert
            _campaignRepository.Verify(p => p.AddEvolutionUpdateMetadataGroups(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>()), Times.Never);
            _campaignRepository.Verify(p => p.UpdateMarketplaceMetadata(It.IsAny<UpdateMetadataInfo>(), It.IsAny<string>()), Times.Once);

            result.Errors.Should().NotBeNull();
        }
        [Fact]
        public void ManageCosmosExistingData_WithExistingData_Replace()
        {
            //arrange
            var marketplaceId = "CMS";
            var newMetadata = _fixture.CreateMany<MetadataProperty>(2).ToList();
            newMetadata.ForEach(p => p.Key = "NEWDATA");
            CampaignTestFactory.GetCorrectCampaign("1", DateTime.Now, 2020, "Ford", "Fiesta", "Hatchback", "1");

			UpdateMarketplaceMetadataCommand command = FillUpdateMkMetadataCommand();

			var campaignToUpdate = new Campaign()
            {
                CampaignMarketplaces = new List<CampaignMarketplace>()
                {
                    new CampaignMarketplace()
                    {
                        MarketplaceId = marketplaceId,
                        Metadata = newMetadata
                    }
                }
            };
            _mapper.Setup(x => x.Map<List<RepositoryCosmosDB.Models.MetadataProperty>>(It.IsAny<List<MetadataModificationProperty>>())).Returns(newMetadata);
            var sut = InitSut();

            //act
            sut.Object.ManageCosmosExistingData(marketplaceId, command.CampaignCosmos, command.MetadataCustomization);

            //assert
            campaignToUpdate.CampaignMarketplaces.FirstOrDefault(p => p.MarketplaceId == marketplaceId).Should().NotBeNull();
            campaignToUpdate.CampaignMarketplaces.FirstOrDefault(p => p.MarketplaceId == marketplaceId).Metadata.FirstOrDefault().Key.Should().Be("NEWDATA");
        }
        [Fact]
        public void ManageCosmosExistingData_WithDifferentExistingData_Replace()
        {
            //arrange
            var marketplaceId = "CMS";
            var newMetadata = _fixture.CreateMany<MetadataProperty>(2).ToList();
            newMetadata.ForEach(p => p.Key = "NEWDATA");
            var oldMetadata = _fixture.CreateMany<MetadataProperty>(2).ToList();
            oldMetadata.ForEach(p => p.Key = "OLDDATA");

			UpdateMarketplaceMetadataCommand command = FillUpdateMkMetadataCommand(marketplaceId);

			var campaignToUpdate = new Campaign()
            {
                CampaignMarketplaces = new List<CampaignMarketplace>()
                {
                    new CampaignMarketplace()
                    {
                        MarketplaceId = marketplaceId,
                        Metadata = oldMetadata
                    }
                }
            };
            _mapper.Setup(x => x.Map<List<RepositoryCosmosDB.Models.MetadataProperty>>(It.IsAny<List<MetadataModificationProperty>>())).Returns(newMetadata);
            var sut = InitSut();

            //act
            sut.Object.ManageCosmosExistingData(marketplaceId, campaignToUpdate, command.MetadataCustomization);

            //assert
            campaignToUpdate.CampaignMarketplaces.FirstOrDefault(p => p.MarketplaceId == marketplaceId).Should().NotBeNull();
            campaignToUpdate.CampaignMarketplaces.FirstOrDefault(p => p.MarketplaceId == marketplaceId).Metadata.FirstOrDefault().Key.Should().Be("NEWDATA");
        }
        [Fact]
        public void ManageCosmosExistingData_WithNoExistingData_Add()
        {
            //arrange
            var marketplaceId = "CMS";
            var newMetadata = _fixture.CreateMany<MetadataProperty>(2).ToList();
            newMetadata.ForEach(p => p.Key = "NEWDATA");


			UpdateMarketplaceMetadataCommand command = FillUpdateMkMetadataCommand(marketplaceId);

			var campaignToUpdate = command.CampaignCosmos;
            _mapper.Setup(x => x.Map<List<RepositoryCosmosDB.Models.MetadataProperty>>(It.IsAny<List<MetadataModificationProperty>>())).Returns(newMetadata);
            var sut = InitSut();

            //act
            sut.Object.ManageCosmosExistingData(marketplaceId, command.CampaignCosmos, command.MetadataCustomization);

            //assert
            campaignToUpdate.CampaignMarketplaces.FirstOrDefault(p => p.MarketplaceId == marketplaceId).Should().NotBeNull();
            campaignToUpdate.CampaignMarketplaces.FirstOrDefault(p => p.MarketplaceId == marketplaceId).Metadata.FirstOrDefault().Key.Should().Be("NEWDATA");
        }

        [Fact]
        public async Task Handle_WithCorrectDataEqualToPrevious_NoException()
        {
            // arrange
            var sut = InitSut();
            sut.Setup(p => p.CreateMetadataCommand(It.IsAny<Campaign>(), It.IsAny<string>())).Returns(new MetadataCommand());
            sut.Setup(p => p.SetMetadataModificationProperties(It.IsAny<MetadataCommand>(), It.IsAny<List<MetadataModificationProperty>>()));
            sut.Setup(p => p.CheckEqual(It.IsAny<List<MetadataModificationProperty>>(), It.IsAny<List<MetadataModificationProperty>>())).Returns(true);
			UpdateMarketplaceMetadataCommand command = FillUpdateMkMetadataCommand();

			// act
			var result = await sut.Object.Handle(command);

            // assert
            _campaignRepository.Verify(p => p.AddEvolutionUpdateMetadataGroups(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>()), Times.Once);
            _campaignRepository.Verify(p => p.UpdateMarketplaceMetadata(It.IsAny<UpdateMetadataInfo>(), It.IsAny<string>()), Times.Never);

            result.IsSuccessful.Should().BeTrue();
            result.Result.OperationIds.Should().BeNull();
            result.Result.Result.Should().Be(UpdateResult.ModificationNotMade);
        }

        private Campaign CurrentData(string marketplaceId)
        {
            var fixture = new Fixture();
            fixture.Inject(1);
			fixture.Inject("text");
			fixture.Inject(0M);
			var campaignMk = fixture.CreateMany<CampaignMarketplace>(1).ToList();
            campaignMk.ForEach(p => p.MarketplaceId = marketplaceId);
            return new Campaign()
            {
                CampaignMarketplaces = campaignMk
            };
        }
        private Mock<UpdateMarketplaceMetadataCommandHandler> InitSut(Mock<ICampaignCosmosDBServices> _campaignCosmosDBServicesParam = null, Mock<IValidator<UpdateMarketplaceMetadataCommand>> _validatorParam = null, IValidator<MetadataCommand> _metadataValidatorParam = null)
        {
            var sut = new Mock<UpdateMarketplaceMetadataCommandHandler>(_validatorParam != null ? _validatorParam.Object : _validator.Object, _metadataValidatorParam != null ? _metadataValidatorParam : _validatorMetadata.Object, _campaignRepository.Object,
                (_campaignCosmosDBServicesParam != null ? _campaignCosmosDBServicesParam.Object : _campaignCosmosDBServices.Object),
                _plasmaLogger.Object, _mapper.Object)
            {
                CallBase = true
            };

            return sut;
        }

    }
}

