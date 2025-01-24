Estoy haciendo un test en C# así:

using Ald.Omega.Dispatcher.Application.CampaignPIMImages;
using Ald.Omega.Dispatcher.Application.Interfaces;
using Ald.Omega.PlasmaLogger.Interfaces;
using AutoFixture;
using AutoMapper;
using CosmosDBServices.CampaignServices;
using FluentAssertions;
using FluentValidation;
using Moq;
using Omega.Business.Base.Enums;
using Omega.Business.Models.Campaign;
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
    public class DeleteMarketplaceImagesCommandHandlerTest_L0
    {
        Mock<IValidator<DeleteMarketplaceImagesCommand>> _validator = null;
        private Fixture _fixture;
        Mock<IPlasmaLogger> _plasmaLogger;
        Mock<ICampaignRepository> _campaignRepository;
        Mock<IMapper> _mapper;
        Mock<ICampaignImagesService> _campaignImagesService;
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
            _campaignImagesService = new Mock<ICampaignImagesService>(MockBehavior.Strict);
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
            //_campaignRepository.Setup(p => p.UpdateMarketplacePricings(It.IsAny<List<FinanceModes>>(), It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<List<string>>(), It.IsAny<string>(), It.IsAny<string>())).Returns(operations);

            //_campaignPricingService.Setup(p => p.ValidateCustomizationPricings(It.IsAny<List<SimplyCampaignGroupCountryDelegation>>(), It.IsAny<List<PricingCampaignModel>>(), It.IsAny<List<SalePriceModel>>(), It.IsAny<List<LoanPriceModel>>(), It.IsAny<string>(), It.IsAny<List<string>>(), It.IsAny<string>())).Returns(new ValidationResultObject()
            //{
            //    Result = true
            //});
            //_campaignPricingService.Setup(p => p.ValidateAllowPutPricings(It.IsAny<List<Pricing>>(), It.IsAny<string>(), It.IsAny<List<SimplyCampaignGroupCountryDelegation>>())).Returns(new ValidationResultObject()
            //{
            //    Result = true
            //});

            _validator = new Mock<IValidator<DeleteMarketplaceImagesCommand>>();
            _validator.Setup(x => x.Validate(It.IsAny<DeleteMarketplaceImagesCommand>())).Returns(new FluentValidation.Results.ValidationResult());
        }

        [Fact]
        public async Task Handle_WithNoValidation_ErrorsInResult()
        {
            //Arrange
			var errorMessage = "Error";
            var validator = new Mock<IValidator<DeleteMarketplaceImagesCommand>>();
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

            validator.Setup(x => x.Validate(It.IsAny<DeleteMarketplaceImagesCommand>())).Returns(resultValidation);

            var sut = new Mock<DeleteMarketplaceImagesCommandHandler>(validator, _campaignRepository.Object, _campaignCosmosDBServices.Object, _plasmaLogger.Object, _mapper.Object, _campaignImagesService.Object)
            {
                CallBase = true
            }; 
            var command = _fixture.Create<DeleteMarketplaceImagesCommand>();

            //Act
            var result = await sut.Object.Handle(command);

            //Assert
            //_campaignRepository.Verify(p => p.AddEvolutionUpdateImagesGroups(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>()), Times.Never);
            //_campaignRepository.Verify(p => p.UpdateMarketplaceImages(It.IsAny<List<FinanceModes>>(), It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<List<string>>(), It.IsAny<string>(), It.IsAny<string>()), Times.Never);
            result.IsSuccessful.Should().BeFalse();
            result.Result.Should().BeNull();
            result.Errors.Should().HaveCount(1);
            result.Errors.First().Message.Should().Be(errorMessage);
        }

        private Campaign CurrentData(string marketplaceId)
        {
            return new Campaign()
            {
                CampaignMarketplaces = new List<CampaignMarketplaceModel>()
                {
                    new CampaignMarketplaceModel()
                    {
                        MarketplaceId = marketplaceId
                    }
                }
            };
        }

        //private Mock<DeleteMarketplaceImagesCommandHandler> InitSut(Mock<ICampaignCosmosDBServices> _campaignCosmosDBServicesParam = null, Mock<IValidator<DeleteMarketplaceImagesCommand>> _validatorParam = null, Mock<ICampaignPricingService> _campaignPricingServiceParam = null)
        //{
        //    var sut = new Mock<DeleteMarketplaceImagesCommandHandler>((_validatorParam != null ? _validatorParam.Object : _validator.Object), _campaignRepository.Object,
        //        (_campaignCosmosDBServicesParam != null ? _campaignCosmosDBServicesParam.Object : _campaignCosmosDBServices.Object),
        //        _plasmaLogger.Object, _mapper.Object, _campaignPricingServiceParam != null ? _campaignPricingServiceParam.Object : _campaignPricingService.Object)
        //    {
        //        CallBase = true
        //    };

        //    return sut;
        //}
    }
}

Pero al ejecutarlo el test falla y devuelve este error:

   Source: DeleteMarketplaceImagesCommandHandlerTest_L0.cs line 77
   Duration: 3,9 sec

  Message: 
    System.ArgumentException : Can not instantiate proxy of class: Ald.Omega.Dispatcher.Application.CampaignPIMImages.DeleteMarketplaceImagesCommandHandler.
    Could not find a constructor that would match given arguments:
    Moq.Mock`1[FluentValidation.IValidator`1[Ald.Omega.Dispatcher.Application.CampaignPIMImages.DeleteMarketplaceImagesCommand]]
    Castle.Proxies.ICampaignRepositoryProxy
    Castle.Proxies.ICampaignCosmosDBServicesProxy
    Castle.Proxies.IPlasmaLoggerProxy
    Castle.Proxies.IMapperProxy
    Castle.Proxies.ICampaignImagesServiceProxy
     (Parameter 'constructorArguments')
    ---- System.MissingMethodException : Constructor on type 'Castle.Proxies.DeleteMarketplaceImagesCommandHandlerProxy' not found.

  Stack Trace: 
    ProxyGenerator.CreateClassProxyInstance(Type proxyType, List`1 proxyArguments, Type classToProxy, Object[] constructorArguments)
    ProxyGenerator.CreateClassProxy(Type classToProxy, Type[] additionalInterfacesToProxy, ProxyGenerationOptions options, Object[] constructorArguments, IInterceptor[] interceptors)
    CastleProxyFactory.CreateProxy(Type mockType, IInterceptor interceptor, Type[] interfaces, Object[] arguments) line 62
    Mock`1.InitializeInstance() line 309
    Mock`1.OnGetObject() line 323
    Mock.get_Object() line 181
    Mock`1.get_Object() line 281
    DeleteMarketplaceImagesCommandHandlerTest_L0.Handle_WithNoValidation_ErrorsInResult() line 104
    --- End of stack trace from previous location ---
    ----- Inner Stack Trace -----
    RuntimeType.CreateInstanceImpl(BindingFlags bindingAttr, Binder binder, Object[] args, CultureInfo culture)
    ProxyGenerator.CreateClassProxyInstance(Type proxyType, List`1 proxyArguments, Type classToProxy, Object[] constructorArguments)
