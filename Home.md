Este test:

[Fact]
public async Task ReadInformation_WhenMappingOk_AndGetListingOk_ShouldReturnTrueAndBuildRequestObject()
{
    // arrange
    var sellerId = "SELLER_1";
    var listingId = "LIST_99";
    var baseUrl = "https://api.example.com/customers/SELL1/listings";
    var handler = new Mock<HttpMessageHandler>(MockBehavior.Loose);
    var client = CreateHttpClient(handler);

    var settings = new AutoscoutSettings { SellerId = sellerId };
    var sut = new Mock<AutoscoutSubmitPrices>(baseUrl, client, settings, TestHelper.GetMappingDictionary()) { 
        CallBase = true 
    };
    sut.Object.SetComponentSettings();

    var campaign = TestHelper.FillCampaign("myCampaign");
    sut.Object._campaign = campaign;

    var remoteListing = new AutoscoutListing { Images = new List<Guid> { Guid.NewGuid() } };
    var cs = new Mock<ICampaignService>(MockBehavior.Strict);

    sut.Setup(p => p.GetAttribute(Constants.ListingId, It.IsAny<IEnumerable<CustomAttribute>>())).Returns(listingId);

    cs.Setup(s => s.GetListing(It.IsAny<HttpClient>(), baseUrl, listingId, It.IsAny<AutoscoutListing>()))
      .ReturnsAsync((remoteListing, []));

    cs.Setup(s => s.GetPutPayload(It.IsAny<AutoscoutListing>(), remoteListing, false))
      .Returns(new AutoscoutListing { 
          CrossReferenceId = "X",
          Prices = new Prices()
          {
              Dealer = new DealerPrice
              {
                  Price = 12000,
              },
              Public = new PublicPrice
              {
                  Price = 15600
              }
          },
          LeasingOffers = new LeasingOffers()
          {
              Offers = new List<Offer>
            {
                new Offer
                {
                    GrossListPrice = 9000,
                    DownPayment = 7600,
                }
            }
          },
      });

    sut.Object._campaignService = cs.Object;

    // act
    var ok = await sut.Object.ReadInformation();

    // assert
    ok.Should().BeTrue();
    sut.Object.Errors.Should().BeEmpty();
}

Me está dando este error:

  Message: 
Expected sut.Object.Errors to be empty, but found at least one item {
    PartnerCommunicator.Abstractions.Models.Error
    {
        Description = "The mapped value Schwarz of ColorMap is not an integer",
        ErrorType = Type.Warning {value: 0}
    }
}

La funcion ToAutoscoutListing de esta clase, me devuelve varios errores de mapeo:

using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Helpers;
using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Models;
using Omega.Business.Validation;
using PartnerCommunicator.Abstractions.Models;
using System;
using System.Collections.Generic;
using System.Linq;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Mapper
{
    public class AutoscoutMapper : IAutoscoutMapper
    {
        public const string GRAMSPERKILOMETER = "Grams per kilometer";
        public const string MONTHS = "Monat";
        public const string YEARS = "Jahr";
        public const string MILIMETERS = "MM";
        public const string LITERS = "Liters";
        public const string CUBICCENTIMETERS = "Cubic centimeters";

        internal List<Error> Errors { get; private set; }

        private ConverterHelper _converterHelper;

        public AutoscoutMapper()
        {
            Errors = [];
            _converterHelper = new ConverterHelper(Errors);
        }

        public IEnumerable<Uri> GetImages(Car car)
        {
            if (car?.Images?.Count == 0)
                return [];

            var images = car.Images?.Concat(car?.OtherImages)
                 .Select((img, index) => new Uri(img.UrlStorage));

            return images;
        }

        public (AutoscoutListing, List<Error>) ToAutoscoutListing(Campaign campaign, List<Model> models)
        {
            Errors = [];
            if (campaign is null || !(campaign.I18NItems?.Count > 0) || campaign.I18NItems?.FirstOrDefault()?.Car == null)
            {
                Errors.Add(new Error("Campaign is null", Error.Type.Error));
                return (null, Errors);
            }
            if (!campaign.FirstRegistrationDate.HasValue)
                Errors.Add(new("FirstRegistrationDate empty", Error.Type.Warning));

            var cultureInfo = campaign.I18NItems[0].Locale;
            var carData = campaign.I18NItems[0].Car;
            var salePrice = campaign.SalePrices?.FirstOrDefault();

            var listing = new AutoscoutListing()
            {
                Availability = new Availability // ??? --> MANDATORY
                {
                    //availability.availabilityType --> MANDATORY
                },
                //Battery 
                BodyColor = TryToParseToInt(carData.ColorMap, nameof(carData.ColorMap)),
				Make = TryToParseToInt(carData.Brand, nameof(carData.Brand)), // MANDATORY
                BodyType = TryToParseToInt(carData.BodyStyle, nameof(carData.BodyStyle)), // MANDATORY
				EuEmissionStandard = carData.EnvironmentalDescription,
				//DEPRECATED INCLUDED IN WLTP
				//Co2Emissions = (int)carData.CO2Emission, // deprecated
				//Consumption = new Consumption
				//{
				//Combined = ConvertToNDigitFloat(carData.FuelEconomyCombined, 1)
				//},
				Wltp = new WltpCommon()
				{
					Co2EmissionsCombined = ConvertToNDigitDecimal((decimal)carData.CO2Emission, 1),
					ConsumptionHighway = ConvertToNDigitDecimal(carData.FuelEconomyHighway, 1),
					ConsumptionCity = ConvertToNDigitDecimal(carData.FuelEconomyHighway, 1),
					ConsumptionCombined = ConvertToNDigitDecimal(carData.FuelEconomyCombined, 1),
					Co2Class = TryToParseToInt(carData.EuEnergyLabelEfficiencyClass,nameof(carData.EuEnergyLabelEfficiencyClass))
				},
				BodyColorName = carData.ColorName,				
                Condition = new Condition
                {
                    Description = campaign.ConditionType.ToLower()
                },				
                CylinderCount = carData.CylinderCount ?? 1,
                CylinderCapacity = _converterHelper.ConvertAndTransform<decimal, int>(carData.EngineDisplacement ?? 0, carData.EngineDisplacementUnitOfMeasure, FieldType.engine_displacement_unit_of_measure, 0),
                Description = campaign.I18NItems[0].Description,
                DoorCount = carData.NumberOfDoors,
                Drivetrain = carData.DriveSystem,
                EmptyWeight = (int)carData.ItemHeight,
                Equipment = ToIntList(carData.IncludedFeature),
                //FinancingOffer = new FinancingOffer
                //{
                //    //ClosingCosts = loanPrices.downPayment ???
                //    Currency = campaign.Currency,
                //    //DebitInterestRate = loanPrices.debitInterest ??? (campaign.LoanPrices is an array)
                //    //Duration = loanPrices.termInMonths ??? (campaign.LoanPrices is an array)
                //    //MonthlyRate = loanPrices.monthFee ??? (campaign.LoanPrices is an array)
                //    //NetCreditAmount = loanPrices.effectiveInterest ??? (campaign.LoanPrices is an array)
                //},
                FirstRegistrationDate = campaign.FirstRegistrationDate.ToString(),
                FuelCategory = carData.FuelType,
                GearCount = carData?.GearCount ?? 1,
                GrossVehicleWeight = (int)(carData.GrossVehicleMass ?? 0),
                //HasCarRegistration = campaign.PublicationDate.HasValue,
                HasFullServiceHistory = !string.IsNullOrEmpty(carData.ServiceHistory),
                HasWarranty = campaign.WarrantyDuration.HasValue,
                Warranty = _converterHelper.ConvertAndTransform<int, int>(campaign.WarrantyDuration ?? 0, campaign.WarrantyDurationUnitOfMeasure, FieldType.warranty_duration_unit_of_measure, 0),
                Highlights = carData.BulletPoints?.ToList() ?? [],
                IncludedServices = campaign.I18NItems[0].Services?.Select(int.Parse).ToList() ?? [],
                LeasingOffers = MapLeasingOffers(campaign.Pricings),
                LicencePlate = carData.VehicleSKU.PlateNumber,               
                Model = GetRealModel(carData.Model, models),
                OfferType = MapConditionType(campaign.ConditionType), // MANDATORY
                Prices = MapSellPrices(salePrice, campaign.Currency),
                Publication = new Publication
                {
                    Status = campaign.PublicationDate.HasValue ? "Active" : "Inactive" // MANDATORY
                },
                SeatCount = carData.MaximumCompatibleNumberSeats,
                TotalHeight = _converterHelper.ConvertAndTransform<decimal, int>(carData.ItemHeight, carData.ItemDimensionsUnitOfMeasure, FieldType.item_dimensions_unit_of_measure, 0),
                TotalLength = _converterHelper.ConvertAndTransform<decimal, int>(carData.ItemLength, carData.ItemDimensionsUnitOfMeasure, FieldType.item_dimensions_unit_of_measure, 0),
                TotalWidth = _converterHelper.ConvertAndTransform<decimal, int>(carData.ItemWidth, carData.ItemDimensionsUnitOfMeasure, FieldType.item_dimensions_unit_of_measure, 0),
                Transmission = carData.TransmissionType,
                VehicleType = Constants.VehicleType, // MANDATORY 
                Vin = carData.VehicleSKU.Vin,
                Wheelbase = (int)(carData.WheelBase ?? 0),
                CrossReferenceId = campaign.CampaignId				
            };

            return (listing, Errors);
        }

        /// <summary>
        /// Tries to obtain the model id from Autoscout API. If not found, it tries to parse the value recieved to int. If not possible, it returns 0.
        /// </summary>
        /// <param name="model"></param>
        /// <param name="models"></param>
        /// <returns>Autoscout API model id. It returns 0 if not found.</returns>
        internal int GetRealModel(string model, List<Model> models)
        {
            var modelToFind = models?.Find(x => x.Name.Equals(model, StringComparison.InvariantCultureIgnoreCase));

            if (modelToFind != null)
            {
                return modelToFind.Id;
            }
            else
            {
                if (int.TryParse(model, out int nameToId))
                {
                    return nameToId;
                }
            }

            return 0;
        }

        internal Prices MapSellPrices(SalePrice salePrice, string currency)
        {
            if (salePrice == null) return null;

            Prices prices = new()
            {
                Public = new PublicPrice
                {
                    Currency = currency, // MANDATORY
                    NetPrice = (int)Math.Round(salePrice.PriceExcludingTaxes ?? 0),
                    Price = (int)Math.Round(salePrice.Price, 0), // MANDATORY
                }
            };

            return prices;
        }

        private LeasingOffers MapLeasingOffers(List<PricingCampaign> pricings)
        {
            LeasingOffers leasingOffers = new()
            {
                Offers = []
            };

            foreach (PricingCampaign campaignPrice in pricings)
            {
                leasingOffers.Offers.Add(new Offer
                {
                    //ContractType = pricings.KilometerLeasing ???
                    DownPayment = (int)Math.Round(campaignPrice.DownPayment ?? 0, 0),
                    Duration = campaignPrice.TermInMonths ?? 0,
                    GrossMonthlyRate = campaignPrice.MonthFee ?? 0,
                    IncludedMileage = campaignPrice.YearKms ?? 0,
                    LeaseTotalAmount = ParseToInt(campaignPrice.TotalAmountToBePaid),
                    NetMonthlyRate = campaignPrice.MonthFeeExcludingTaxes ?? 0,
                });
            }

            return leasingOffers;
        }

        private string MapConditionType(string conditionType)
        {
            switch (conditionType.ToLower())
            {
                case "used":
                    return "U";
                case "new":
                default:
                    return "N";
            }
        }

        private int ParseToInt(string str)
        {
            int.TryParse(str, out int result);

            return result;
        }		
		private int TryToParseToInt(string fieldValue, string fieldName)
		{
            if (!int.TryParse(fieldValue, out int result))
            {
				Errors.Add(new Error() { ErrorType = Error.Type.Warning, Description = $"The mapped value {fieldValue} of {fieldName} is not an integer" });
			}
			return result;
		}

		private static float ConvertToNDigitFloat(decimal? data, int decimals = 2)
        {
            return Convert.ToSingle(Math.Round(data ?? 0, decimals));
        }
		private static decimal ConvertToNDigitDecimal(decimal? data, int decimals = 2)
		{
			return Math.Round(data ?? 0, decimals);
		}

		private static List<int> ToIntList(string commaSeparated)
        {
            if (string.IsNullOrEmpty(commaSeparated)) return [];

            return commaSeparated
                .Split(',', StringSplitOptions.RemoveEmptyEntries)
                .Select(int.Parse)
                .ToList();
        }
    }	
}
