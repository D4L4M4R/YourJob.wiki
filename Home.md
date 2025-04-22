Te paso el test que ya hay:

using Ald.Omega.Dispatcher.Application.Campaigns;
using Ald.Omega.Dispatcher.Application.Campaigns.CampaignValidation;
using Ald.Omega.Dispatcher.Application.Tests.Factories;
using Ald.Omega.Dispatcher.Domain;
using FluentAssertions;
using FluentValidation.TestHelper;
using Moq;
using System.Collections.Generic;
using System.Linq;
using Xunit;

namespace Ald.Omega.Dispatcher.Application.Tests.CommandValidators
{
    public class MetadataCommandValidatorTest_L0
    {
        /// <summary>
        /// Metadata command fluent validator 
        /// </summary>        
        private MetadataCommandValidator _metadataCommandValidator;
        private Mock<IMarketplaceDelegationRepository> _mkDelegationRepository;

        private const string prefix = "I18NItems[0].";

        private const string stringMaxLength = "012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789"
            + "012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789"
            + "012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789"
            + "012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789"
            + "012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789"
            + "012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789"
            + "012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789"
            + "012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789"
            + "012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789";

        public MetadataCommandValidatorTest_L0()
        {
            _mkDelegationRepository = new Mock<IMarketplaceDelegationRepository>();
            var restrictionsDict = new Dictionary<string, IEnumerable<Domain.Views.RestrictionView>>();
            _mkDelegationRepository.Setup(x => x.GetMarketplaceRestrictions(It.IsAny<List<string>>(), It.IsAny<string>())).Returns(restrictionsDict);
            _metadataCommandValidator = new MetadataCommandValidator(_mkDelegationRepository.Object);
        }

        [Theory]
        [InlineData(null, null, true, null, null, "EUR", 0, "2021-01-01T00:00:00.0000000Z", 0, "KM", 0, null, "New", "New", null, null, null, null, null, "es-ES", null, null, "Motor (O)  1.0 TSI 81kW (110CV), Gasolina, Tracción delantera", "OMEGA T-ROCA (O) Advance R-Line 1.0 TSI 81kW (110CV)  15000/48", null, null, "Car", "ES")]
        [InlineData("Location", "The 'Location': '{ Location = 0, CountrySource = ES }' is not valid.", false, null, null, "EUR", 0, "2021-01-01T00:00:00.0000000Z", 0, "KM", 0, null, "New", "New", null, null, null, "0", null, "es-ES", null, null, "Motor (O)  1.0 TSI 81kW (110CV), Gasolina, Tracción delantera", "OMEGA T-ROCA (O) Advance R-Line 1.0 TSI 81kW (110CV)  15000/48", null, null, "Car", "ES")]
        [InlineData("I18NItems[0].Type", "With vehicle type car/bike a car/bike information must be included", false, null, null, "EUR", 0, "2021-01-01T00:00:00.0000000Z", 0, "KM", 0, null, "New", "New", null, null, null, null, null, "es-ES", null, null, "Motor (O)  1.0 TSI 81kW (110CV), Gasolina, Tracción delantera", "OMEGA T-ROCA (O) Advance R-Line 1.0 TSI 81kW (110CV)  15000/48", null, null, "Error", "ES")]
        [InlineData("I18NItems[0].ConditionNote", "'ConditionNote' is not accepted for products with a new condition type.", false, null, null, "EUR", 0, "2021-01-01T00:00:00.0000000Z", 0, "KM", 0, null, "New", "New", null, null, null, null, null, "es-ES", null, null, "Motor (O)  1.0 TSI 81kW (110CV), Gasolina, Tracción delantera", "OMEGA T-ROCA (O) Advance R-Line 1.0 TSI 81kW (110CV)  15000/48", "New", null, "Car", "ES")]
        [InlineData("ConditionType", "The 'ConditionType' field is required.", false, null, null, "EUR", 0, "2021-01-01T00:00:00.0000000Z", 0, "KM", 0, null, null, "New", null, null, null, null, null, "es-ES", null, null, "Motor (O)  1.0 TSI 81kW (110CV), Gasolina, Tracción delantera", "OMEGA T-ROCA (O) Advance R-Line 1.0 TSI 81kW (110CV)  15000/48", null, null, "Car", "ES")]
        [InlineData("Currency", "The 'Currency' field is required.", false, null, null, null, 0, "2021-01-01T00:00:00.0000000Z", 0, "KM", 0, null, "New", "New", null, null, null, null, null, "es-ES", null, null, "Motor (O)  1.0 TSI 81kW (110CV), Gasolina, Tracción delantera", "OMEGA T-ROCA (O) Advance R-Line 1.0 TSI 81kW (110CV)  15000/48", null, null, "Car", "ES")]
        [InlineData("I18NItems[0].Vat", "'Vat' value between 0 and 1.", false, null, null, "EUR", -1, "2021-01-01T00:00:00.0000000Z", 0, "KM", 0, null, "New", "New", null, null, null, null, null, "es-ES", null, null, "Motor (O)  1.0 TSI 81kW (110CV), Gasolina, Tracción delantera", "OMEGA T-ROCA (O) Advance R-Line 1.0 TSI 81kW (110CV)  15000/48", null, null, "Car", "ES")]
        [InlineData("FirstRegistrationDate", "The field FirstRegistrationDate must be between 1/1/2000 12:00:00 AM and 12/31/2500 12:00:00 AM.", true, null, null, "EUR", 0, "2600-01-01T00:00:00.0000000Z", 0, "KM", 0, null, "New", "New", null, null, null, null, null, "es-ES", null, null, "Motor (O)  1.0 TSI 81kW (110CV), Gasolina, Tracción delantera", "OMEGA T-ROCA (O) Advance R-Line 1.0 TSI 81kW (110CV)  15000/48", null, null, "Car", "ES")]
        [InlineData("Mileage", "The 'Mileage' field must be between 0 and 2147483647.", false, null, null, "EUR", 0, "2021-01-01T00:00:00.0000000Z", -1, "KM", 0, null, "New", "New", null, null, null, null, null, "es-ES", null, null, "Motor (O)  1.0 TSI 81kW (110CV), Gasolina, Tracción delantera", "OMEGA T-ROCA (O) Advance R-Line 1.0 TSI 81kW (110CV)  15000/48", null, null, "Car", "ES")]
        [InlineData("PreviousOwnerCount", "The field 'PreviousOwnerCount' must be between 0 and 2147483647.", false, null, null, "EUR", 0, "2021-01-01T00:00:00.0000000Z", 0, "KM", -1, null, "New", "New", null, null, null, null, null, "es-ES", null, null, "Motor (O)  1.0 TSI 81kW (110CV), Gasolina, Tracción delantera", "OMEGA T-ROCA (O) Advance R-Line 1.0 TSI 81kW (110CV)  15000/48", null, null, "Car", "ES")]
        [InlineData("SubconditionType", "'SubconditionType' is required when ConditionType is Used.", false, null, null, "EUR", 0, "2021-01-01T00:00:00.0000000Z", 0, "KM", 0, null, "Used", null, null, null, null, null, null, "es-ES", null, null, "Motor (O)  1.0 TSI 81kW (110CV), Gasolina, Tracción delantera", "OMEGA T-ROCA (O) Advance R-Line 1.0 TSI 81kW (110CV)  15000/48", null, null, "Car", "ES")]
        [InlineData("SubconditionType", "'SubconditionType' cannot be 'Used'.", false, null, null, "EUR", 0, "2021-01-01T00:00:00.0000000Z", 0, "KM", 0, null, "New", "Used", null, null, null, null, null, "es-ES", null, null, "Motor (O)  1.0 TSI 81kW (110CV), Gasolina, Tracción delantera", "OMEGA T-ROCA (O) Advance R-Line 1.0 TSI 81kW (110CV)  15000/48", null, null, "Car", "ES")]
        [InlineData("I18NItems[0].Locale", "The 'Locale' field is required.", false, null, null, "EUR", 0, "2021-01-01T00:00:00.0000000Z", 0, "KM", 0, null, "New", "New", null, null, null, null, null, null, null, null, "Motor (O)  1.0 TSI 81kW (110CV), Gasolina, Tracción delantera", "OMEGA T-ROCA (O) Advance R-Line 1.0 TSI 81kW (110CV)  15000/48", null, null, "Car", "ES")]
        [InlineData("I18NItems[0].ConditionNote", "The 'ConditionNote' field must not exceed 2000 characters.", false, null, null, "EUR", 0, "2021-01-01T00:00:00.0000000Z", 0, "KM", 0, null, "Used", "New", null, null, null, null, null, "es-ES", null, null, "Motor (O)  1.0 TSI 81kW (110CV), Gasolina, Tracción delantera", "OMEGA T-ROCA (O) Advance R-Line 1.0 TSI 81kW (110CV)  15000/48", stringMaxLength, null, "Car", "ES")]
        [InlineData("I18NItems[0].LegalNotice", "The 'LegalNotice' field must not exceed 2500 characters.", false, null, null, "EUR", 0, "2021-01-01T00:00:00.0000000Z", 0, "KM", 0, null, "New", "New", null, null, null, null, null, "es-ES", null, stringMaxLength, "Motor (O)  1.0 TSI 81kW (110CV), Gasolina, Tracción delantera", "OMEGA T-ROCA (O) Advance R-Line 1.0 TSI 81kW (110CV)  15000/48", null, null, "Car", "ES")]
        [InlineData("I18NItems[0].Description", "The 'Description' field is required.", false, null, null, "EUR", 0, "2021-01-01T00:00:00.0000000Z", 0, "KM", 0, null, "New", "New", null, null, null, null, null, "es-ES", null, null, null, "OMEGA T-ROCA (O) Advance R-Line 1.0 TSI 81kW (110CV)  15000/48", null, null, "Car", "ES")]
        [InlineData("I18NItems[0].Description", "The 'Description' field must not exceed 2500 characters.", false, null, null, "EUR", 0, "2021-01-01T00:00:00.0000000Z", 0, "KM", 0, null, "New", "New", null, null, null, null, null, "es-ES", null, null, stringMaxLength, "OMEGA T-ROCA (O) Advance R-Line 1.0 TSI 81kW (110CV)  15000/48", null, null, "Car", "ES", "Mock")]
        [InlineData("I18NItems[0].Title", "The 'Title' field is required.", false, null, null, "EUR", 0, "2021-01-01T00:00:00.0000000Z", 0, "KM", 0, null, "New", "New", null, null, null, null, null, "es-ES", null, null, "Motor (O)  1.0 TSI 81kW (110CV), Gasolina, Tracción delantera", null, null, null, "Car", "ES")]
        [InlineData("I18NItems[0].Title", "The 'Title' field must not exceed 200 characters.", false, null, null, "EUR", 0, "2021-01-01T00:00:00.0000000Z", 0, "KM", 0, null, "New", "New", null, null, null, null, null, "es-ES", null, null, "Motor (O)  1.0 TSI 81kW (110CV), Gasolina, Tracción delantera", stringMaxLength, null, null, "Car", "ES")]
        public void ValidateMetadataCommand(string errorCodeExpected, 
                                       string errorMessageExpected, 
                                       bool isValidexpected,
                                       string partnerBrand = null,
                                       string partnerLogo = null,
                                       string currency = null,
                                       double vat = 0,
                                       string firstRegistrationDate = null,
                                       int? mileage = 0,
                                       string mileageUnitOfMeasure = null,
                                       int? previousOwnerCount = null,
                                       string yearFirstRegistration = null,
                                       string conditionType = null,
                                       string subconditionType = null,
                                       string category = null,
                                       int? warrantyDuration = null,
                                       string warrantyDurationUnitOfMeasure = null,
                                       string location = null,                                       
                                       string multimediaFunctionality = null,
                                       string locale = null,
                                       string[] services = null,
                                       string legalNotice = null,
                                       string description = null,
                                       string title = null,
                                       string conditionNote = null,
                                       FinancialInfoCommand financialInfo = null,
                                       string vehicleType = null,
                                       string countrySource = null,
                                       string marketplaceId = "LDA")
        {
            // Arrange
            var vehicleSKUCommand = new VehicleSKUCommand(vehicleId: "0", vin: "-", plateNumber: null);
            var vehicle = VehicleCommandFactory.GetDefaultVehicleCommand(vehicleSKUCommand: vehicleSKUCommand, marketplaceId : marketplaceId);
            var metadataCommand = MetadataCommandFactory.GetMetadataCommand(partnerBrand,
                                                                            partnerLogo,
                                                                            currency,
                                                                            vat,
                                                                            firstRegistrationDate,
                                                                            mileage,
                                                                            mileageUnitOfMeasure,
                                                                            previousOwnerCount,
                                                                            yearFirstRegistration,
                                                                            conditionType,
                                                                            subconditionType,
                                                                            category,
                                                                            warrantyDuration,
                                                                            warrantyDurationUnitOfMeasure,
                                                                            location,
                                                                            vehicle,
                                                                            multimediaFunctionality,
                                                                            locale,
                                                                            services,
                                                                            legalNotice,
                                                                            description,
                                                                            title,
                                                                            conditionNote,
                                                                            financialInfo,
                                                                            vehicleType,
                                                                            countrySource
                                                                            );
            

            //Act
            var result = _metadataCommandValidator.TestValidate(metadataCommand);

            //Assert                                 
            result.IsValid.Should().Be(isValidexpected);
            if (result.Errors?.Any() ?? false)
            {
                result.Errors[0].ErrorCode.Should().Be(errorCodeExpected);
                result.Errors[0].ErrorMessage.Should().Be(errorMessageExpected);
            }
        }

    }
}
