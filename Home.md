using Microsoft.AspNetCore.Builder;
using AutoMapper;
using OmegaAdminAPI.Automapper;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.ApplicationInsights.DependencyCollector;
using Infrastructure;
using Microsoft.Extensions.Configuration;
using MarketplaceCommunicator.Helpers;
using ALD.RepositoryBaseCosmosDB.Settings;
using MarketplaceCommunicator.OperationsCampaigns.Partner;
using static Infrastructure.InfrastructureConstants;
using CountryService = OmegaAdminAPI.Services.CountryService;
using ITransactionService = OmegaAdminAPI.Interfaces.ITransactionService;
using OrderService = OmegaAdminAPI.Services.OrderService;
using TransactionService = OmegaAdminAPI.Services.TransactionService;
using CosmosDBServices.FlatFileServices;
using CosmosDBServices.LogServices;
using MarketplaceCommunicator.Interfaces;
using MarketplaceCommunicator;
using Ald.MasterDataServices;
using OmegaAdminAPI.Interfaces;
using OmegaAdminAPI.Services;
using FluentValidation;
using Ald.Omega.Dispatcher.Application.CountryDelegations;
using Ald.Omega.Dispatcher.Application.Owners;
using Ald.Omega.Dispatcher.Domain;
using RepositorySQLServer.Repositories;
using Ald.Omega.Dispatcher.Domain.Interfaces;
using RepositorySQLServer.Repositories.Interfaces;
using RepositoryCosmosDB.LogRepository;
using RepositoryCosmosDB.CampaignsRepository;
using RepositoryCosmosDB.CampaignsSummaryRepository;
using RepositoryCosmosDB.ReportsRepository;
using RepositoryCosmosDB.FlatFileRepository;
using RepositorySQLServer.Queries;
using ALD.RepositoryBaseCosmosDB;
using ALD.RepositoryBaseCosmosDB.Extensions;
using MasterDataCosmosDBService.Extensions;
using System.Collections.Generic;
using Ald.Omega.PlasmaLogger.Extensions;
using System.Text.Json.Serialization;
using System;
//DON'T DELETE. RELEASE CONFIGURATION
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Formatters;
//DON'T DELETE. RELEASE CONFIGURATION
using Microsoft.AspNetCore.OData;
using Microsoft.OData.Edm;
using Microsoft.OData.ModelBuilder;
using Ald.OmegaAdmin.Business.Model;
using IdentityServer4.AccessTokenValidation;
using Ald.Omega.Dispatcher.Application.Services;
using ReservationService = OmegaAdminAPI.Services.ReservationService;
using Ald.Omega.Dispatcher.Application.EmailTemplate;
using Ald.Omega.Dispatcher.Application.Campaigns.CampaignValidation;
using OmegaAdminAPI.Middleware;
using OmegaAdminAPI.Registrations;
using Microsoft.Data.SqlClient;
using System.Data.Common;
using System.Reflection;
using Ald.Omega.Dispatcher.Application.MarketplaceDelegations;
using Ald.Omega.Dispatcher.Application.Campaigns;
using Ald.Omega.Dispatcher.Application.Campaigns.CommandValidation;
using ICampaignService = OmegaAdminAPI.Interfaces.ICampaignService;
using CampaignService = OmegaAdminAPI.Services.CampaignService;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.Net.Http.Headers;
using System.IdentityModel.Tokens.Jwt;
using System.Net;
using Microsoft.IdentityModel.Tokens;
using DocumentFormat.OpenXml.Bibliography;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Authentication;
using OmegaAdminAPI.Utilities;
using Infraestructure.Security;
using System.Net.Http;
using Microsoft.IdentityModel.Protocols.OpenIdConnect;
using Microsoft.IdentityModel.Protocols;
using Microsoft.Extensions.Hosting;
using NuGet.DependencyResolver;
using Microsoft.Identity.Client.Platforms.Features.DesktopOs.Kerberos;
using static Ald.Omega.Dispatcher.Application.Interfaces.ICampaignImagesService;
using Ald.Omega.Dispatcher.Application.CampaignImages;
using Ald.Omega.Dispatcher.Application.Campaigns.CampaignCommands;
var builder = WebApplication.CreateBuilder(args);

ConfigureServices(builder.Configuration, builder.Services, builder.Environment);

builder.Services.AddSwaggerGen();
var app = builder.Build();

app.UseSecurityHeadersHandler();

// Configure the HTTP request pipeline.
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI(c =>
    {
        c.SwaggerEndpoint("v1/swagger.json", "Omega Admin API");
        c.OAuthClientId("ALDSpain");
        c.OAuthClientSecret("ALDSpain_secret");
        c.OAuthAppName("OmegaConsole");
        c.OAuthScopeSeparator(" ");
        c.OAuthUseBasicAuthenticationWithAccessCodeGrant();
    });
}

if (!app.Environment.IsDevelopment())
{
    app.UseHttpsRedirection();
}
app.UseMinimalApisForQueries();

app.UseCors();
app.UseCustomExceptionHandler();

app.UseAuthentication();
app.UseAuthorization();

app.MapControllers();


app.Run();


/// <summary>
/// This method gets called by the runtime. Use this method to add services to the container.
/// </summary>
/// <param name="services"></param>
void ConfigureServices(ConfigurationManager configuration, IServiceCollection services, Microsoft.AspNetCore.Hosting.IWebHostEnvironment environment)
{


    // monitoring
    services.AddApplicationInsightsTelemetry();
    services.ConfigureTelemetryModule<DependencyTrackingTelemetryModule>((module, o) =>
    {
        module.EnableSqlCommandTextInstrumentation = true;
    });

    var config = new MapperConfiguration(cfg =>
    {
        cfg.AddProfile(new MappingProfile());
    });

    var mapper = config.CreateMapper();
    services.AddSingleton(mapper);
    services.AddMemoryCache();

    ServiceSettingsAdminAPI serviceSettings = configuration.GetSection("ServiceSettingsAdminAPI").Get<ServiceSettingsAdminAPI>();
    // Claim transformation
    services.AddScoped<IClaimsTransformation, ClaimsTransformation>();

    services.AddAuthentication(options => 
    {
        options.DefaultScheme = AuthenticationOmegaSchemes.All;
        options.DefaultChallengeScheme = AuthenticationOmegaSchemes.All;
    })
    .AddJwtBearer(AuthenticationOmegaSchemes.AAD, options => ConfigureAadOptions(options, configuration))
    .AddJwtBearer(AuthenticationOmegaSchemes.OMG, options => ConfigureOMGOptions(options, configuration))
    .AddPolicyScheme(AuthenticationOmegaSchemes.All, AuthenticationOmegaSchemes.All, options => 
    {
        options.ForwardDefaultSelector = context => {
            string authorization = context.Request.Headers[HeaderNames.Authorization]!;
            if (!string.IsNullOrEmpty(authorization) && authorization.StartsWith("Bearer "))
            {
                var authToken = authorization["Bearer ".Length..].Trim();
                var jwtHandler = new JwtSecurityTokenHandler();
                if (jwtHandler.CanReadToken(authToken))
                {
                    var token = jwtHandler.ReadToken(authToken);
                    if (token.Issuer.Contains("//sts.windows.net", StringComparison.InvariantCultureIgnoreCase))
                    {
                        return AuthenticationOmegaSchemes.OMG;
                    }
                    if (serviceSettings != null)
                    {
                        if (token.Issuer.Equals(serviceSettings.IdentityServer, StringComparison.InvariantCultureIgnoreCase) || token.Issuer.Equals(serviceSettings.IdentityServerOld, StringComparison.InvariantCultureIgnoreCase)
                        )
                        {
                            return AuthenticationOmegaSchemes.AAD;
                        }
                    }
                }
            }
            return AuthenticationOmegaSchemes.AAD;
        };
    });

    services.AddAuthorizationAngularConsole();

    services.AddCors(options =>
    {
        // this defines a CORS policy called "default"
        options.AddDefaultPolicy(policy =>
        {
            policy.SetIsOriginAllowed(o => true).AllowAnyHeader().AllowAnyMethod().WithExposedHeaders("X-Pagination").AllowCredentials();
        });
    });


    services.Configure<ServiceSettingsAdminAPI>(configuration.GetSection("ServiceSettingsAdminAPI"));
    services.Configure<CosmosConnectionSettings>(configuration.GetSection("CosmosConnectionSettings"));
    services.Configure<BlobStorageBatchSettings>(configuration.GetSection("BlobStorageBatchSettings"));
    services.Configure<ISSettings>(configuration.GetSection("ISSettings"));
    services.AddSingleton<TokenFactory, TokenFactory>();

    // Services
    services.AddScoped<IOwnerService, OwnerService>();
    services.AddScoped<ICampaignService, CampaignService>();
    services.AddScoped<ILogService, LogService>();
    services.AddScoped<IOrderService, OrderService>();
    services.AddScoped<ICountryAccess, CountryAccess>();
    services.AddScoped<IEmailTemplateService, EmailTemplateService>();
    //Cosmos services
    services.AddScoped<ICampaignCosmosDBServices, CampaignCosmosDBServices>();
    services.AddScoped<IFlatFileCosmosDBServices, FlatFileCosmosDBServices>();
    services.AddScoped<ILogErrorCosmosDBServices, LogErrorCosmosDBServices>();

    services.AddScoped<ILogErrorCosmosServices, LogErrorComosServices>();
    services.AddScoped<IServiceBusMessageService, ServiceBusMessageService>();
    services.AddScoped<IEmailService, EmailService>();

    services.AddScoped<ISubmissionService, SubmissionService>();
    services.AddScoped<ICountryDelegationService, CountryDelegationService>();
    services.AddScoped<ITransactionService, TransactionService>();
    services.AddScoped<ICampaignParentService, CampaignParentService>();
    services.AddScoped<ICountryDelegationEmailService, CountryDelegationEmailService>();
    services.AddScoped<IMailsService, MailsService>();
    services.AddScoped<ICountryOperationsService, CountryOperationsService>();
    services.AddScoped<IStockOperationService, StockOperationService>();
    services.AddScoped<IRequestService, RequestService>();
    services.AddScoped<IMarketplaceDelegationService, MarketplaceDelegationService>();
    services.AddScoped<ICountryService, CountryService>();

    services.AddScoped<ICustomerServiceInfoServices, CustomerServiceInfoServices>();
    services.AddScoped<IMasterDataService, MasterDataService>();
    services.AddScoped<IReservationService, ReservationService>();
    services.AddScoped<IDashboardService, DashboardService>();

    //commands
    services.AddScoped<IValidator<CountryDelegationUpdateCommand>, CountryDelegationUpdateCommandValidator>();
    services.AddScoped<IValidator<CountryDelegationInsertCommand>, CountryDelegationInsertCommandValidator>();
    services.AddScoped<IValidator<MarketplaceDelegationUpdateCommand>, MarketplaceDelegationUpdateCommandValidator>();
    services.AddScoped<IValidator<MarketplaceDelegationCreationCommand>, MarketplaceDelegationCreationCommandValidator>();
    services.AddScoped<IValidator<OwnerCommand>, OwnerCommandValidator>();
    services.AddScoped<IValidator<EmailTemplateCreateCommand>, EmailTemplateCreateCommandValidator>();
    services.AddScoped<IValidator<CarSearchersQueryCommand>, CarSearchersQueryCommandValidator>();
    services.AddScoped<IValidator<ImageUpdateCommand>, ImageUpdateCommandValidator>();
    services.AddScoped<IValidator<CampaignsErroredQueryCommand>, CampaignsErroredQueryCommandValidator>();
    services.AddScoped<IValidator<CampaignsErroredSolvingCommand>, CampaignsErroredSolvingCommandValidator>();
    services.AddScoped<IValidator<CampaignNoteCreateCommand>, CampaignNoteCreateCommandValidator>();

    // Repositories
    services.AddScoped<IOwnerRepository, OwnerRepository>();
    services.AddScoped<ICampaignRepository, CampaignRepository>();
    services.AddScoped<IImageRepository, ImageRepository>();
    services.AddScoped<IEntityEvolutionRepository, EntityEvolutionRepository>();
    services.AddScoped<IOrderRepository, OrderRepository>();
    services.AddScoped<IStockRepository, StockRepository>();
    services.AddScoped<IStockManager, StockManager>();
    services.AddScoped<ILogRepository, LogRepository>();
    services.AddScoped<IOrderRepository, OrderRepository>();
    services.AddScoped<IMarketplaceDelegationRepository, MarketplaceDelegationRepository>();
    services.AddScoped<ICampaignParentRepository, CampaignParentRepository>();
    services.AddScoped<IEmailTemplateRepository, EmailTemplateRepository>();
    services.AddScoped<ICountryDelegationRepository, CountryDelegationRepository>();
    services.AddScoped<IBatchRepository, BatchRepository>();
    services.AddScoped<IBatchCampaignRepository, BatchCampaignRepository>();
    services.AddScoped<ICampaignGroupRepository, CampaignGroupRepository>();
    services.AddScoped<ITransactionRepository, TransactionRepository>();
    services.AddScoped<IServiceBusMessageRepository, ServiceBusMessageRepository>();
    services.AddScoped<IEmailRepository, EmailRepository>();
    services.AddScoped<ISubmissionRepository, SubmissionRepository>();
    services.AddScoped<IRequestRepository, RequestRepository>();
    services.AddScoped<ICampaignOfferRepository, CampaignOfferRepository>();
    services.AddScoped<ICountryDelegationEmailRepository, CountryDelegationEmailRepository>();
    services.AddScoped<ICountryOperationsRepository, CountryOperationsRepository>();
    services.AddScoped<ICampaignGroupCountryDelegationRepository, CampaignGroupCountryDelegationRepository>();
    services.AddScoped<ICountryRepository, CountryRepository>();
    services.AddScoped<ICarMarketplaceRepository, CarMarketplaceRepository>();
    services.AddScoped<IReservationRepository, ReservationRepository>();
    services.AddScoped<ILogCosmosRepository, LogCosmosRepository>();
    //To use cosmos connector
    services.AddScoped<ICampaignCosmosRepository, CampaignCosmosRepository>();
    services.AddScoped<ICampaignSummaryCosmosRepository, CampaignSummaryCosmosRepository>();
    services.AddScoped<ICustomerServiceInfoRepository, CustomerServiceInfoRepository>();
    services.AddScoped<IFlatFileCosmosRepository, FlatFileCosmosRepository>();
    services.AddScoped<CosmosDBServices.CampaignServices.ICampaignCosmosDBServices, CosmosDBServices.CampaignServices.CampaignCosmosDBServices>();
    services.AddScoped<IImageHelper, ImageHelper>();
    services.AddScoped<Ald.Omega.Dispatcher.Application.Interfaces.ICampaignImagesService, CampaignImagesService>();

    // Cosmos, masterData, logger and cosmos connection
    var SQLconnectionString = configuration.GetSection("ConnectionStrings").GetValue(typeof(string), "DefaultConnection");

    //Dapper
    services.AddSingleton<DbProviderFactory>(SqlClientFactory.Instance);
    services.AddSingleton(new CarsQueriesOptions
    {
        ConnectionString = SQLconnectionString?.ToString()
    });

    //Queries
    services.AddScoped<ISubmissionQueries, SubmissionQueries>();
    services.AddScoped<IReservationQueries, ReservationQueries>();
    services.AddScoped<ICampaignGroupQueries, CampaignGroupQueries>();
    services.AddScoped<ICarQueries, CarQueries>();
    services.AddScoped<IOrderQueries, OrderQueries>();


    CosmosConnectionWithContainersSettings cosmosDbConfig = configuration.GetSection("ConnectionStrings:CosmosConnectionWithContainersSettings").Get<CosmosConnectionWithContainersSettings>();
    // Cosmos connection settings
    if (cosmosDbConfig != null)
    {
        services.AddPartnerCosmosDb(cosmosDbConfig.CosmosUri,
               cosmosDbConfig.AuthKey,
               cosmosDbConfig.CosmosDatabaseName,
               cosmosDbConfig.Containers,
			   "");


        // MasterData
        // IMasterDataService injected here
        services.AddPartnerMasterdataCosmosDb(cosmosDbConfig.CosmosUri,
             cosmosDbConfig.AuthKey,
             cosmosDbConfig.CosmosDatabaseName,
             new List<ContainerInfo>() { cosmosDbConfig.Containers.Find(p => p.Key == Ald.MasterDataServices.Enums.Constants.MasterDataKey) },
			 "");

        // PlasmaLogger
        // IPlasmaLogger injected here
        services.AddPartnerLoggerCosmosSqlDb(cosmosDbConfig.CosmosUri,
              cosmosDbConfig.AuthKey,
              cosmosDbConfig.CosmosDatabaseName,
              new List<ContainerInfo>() { cosmosDbConfig.Containers.Find(p => p.Key == Ald.Omega.PlasmaLogger.Constants.LoggerKey) },
		SQLconnectionString?.ToString(),
		"");
    }
	if (!environment.IsDevelopment())
	{
		services.Configure<MvcOptions>(options => options.Filters.Add(new RequireHttpsAttribute()));
	}	

	services.AddControllers(MvcOptions => MvcOptions.EnableEndpointRouting = false);

    //Required by LocService because it needs IStringLocalizerFactory interface
    services.AddLocalization(options => options.ResourcesPath = "Resources");

    services.AddControllers().AddJsonOptions(options =>
    {
        options.JsonSerializerOptions.Converters.Add(new JsonStringEnumConverter());
    });

    services.AddControllers()
        .AddNewtonsoftJson()
        .AddOData(opt => opt.AddRouteComponents("v1", GetEdmModel()).Select().Filter().OrderBy().Expand().Count().SetMaxTop(100));

    services.AddTransient<AuthenticationDelegatingHandler>();
    services.AddHttpClient(OmegaPartnerAPIHttpClientName, client => client.Timeout = TimeSpan.FromSeconds(300))
        .AddHttpMessageHandler<AuthenticationDelegatingHandler>()
        .SetHandlerLifetime(TimeSpan.FromHours(2));

    
    //APP -> OMG
    static void ConfigureOMGOptions(JwtBearerOptions options, IConfiguration configuration)
    {
		ServiceSettingsAdminAPI serviceSettings = configuration.GetSection("ServiceSettingsAdminAPI").Get<ServiceSettingsAdminAPI>();
		AzureAD azureAd = configuration.GetSection("AzureAD").Get<AzureAD>();
        if (azureAd != null)
        {
            options.Authority = $"{azureAd.Instance}/{azureAd.TenantId}";
			options.MetadataAddress = $"{options.Authority}/.well-known/openid-configuration";

			if (!string.IsNullOrWhiteSpace(serviceSettings?.Proxy))
			{
				var proxyAddress = serviceSettings.Proxy;
				var webProxy = new WebProxy(proxyAddress);
				var httpClientHandler = new HttpClientHandler { Proxy = webProxy };
				var httpClient = new HttpClient(httpClientHandler);

				options.ConfigurationManager = new ConfigurationManager<OpenIdConnectConfiguration>(
				    options.MetadataAddress,
				    new OpenIdConnectConfigurationRetriever(),
				    httpClient);
			}

			//options.SaveToken = true; -> Default is true
			options.TokenValidationParameters = new TokenValidationParameters()
            {
                ValidAudiences = new List<string>
                {
                    $"{azureAd.ClientId}",
                    $"{azureAd.Scope}",
                },
                ValidIssuers = new List<string>
                {
                    $"http://sts.windows.net/{azureAd.TenantId}",
                    $"http://sts.windows.net/{azureAd.TenantId}/v2.0",
                    $"https://sts.windows.net/{azureAd.TenantId}",
                    $"https://sts.windows.net/{azureAd.TenantId}/v2.0",
                },
                //NEW!
                AuthenticationType = AuthenticationOmegaSchemes.OMG,
                //NEW!
                NameClaimType = JwtRegisteredClaimNames.Sub,
                //ValidateIssuer = true, -> Default is true
                //ValidateAudience = true,-> Default is true
            };
            options.RequireHttpsMetadata = true;
        }
    }
    //IS -> AAD
    static void ConfigureAadOptions(JwtBearerOptions options, IConfiguration configuration)
    {

        ServiceSettingsAdminAPI serviceSettings = configuration.GetSection("ServiceSettingsAdminAPI").Get<ServiceSettingsAdminAPI>();
        if (serviceSettings != null)
        {
            options.Authority = serviceSettings.IdentityServer;
            options.RequireHttpsMetadata = serviceSettings.RequireHttp;
            var issuers = new List<string>()
            {
                serviceSettings.IdentityServer
            };
            if (!string.IsNullOrWhiteSpace(serviceSettings.IdentityServerOld))
            {
                issuers.Add(serviceSettings.IdentityServerOld);
            }
            options.TokenValidationParameters = new TokenValidationParameters()
            {
                ValidIssuers = issuers,
                //NEW!
                AuthenticationType = AuthenticationOmegaSchemes.AAD,
                //NEW!
                NameClaimType = JwtRegisteredClaimNames.Sub
            };
            // This previously was: options.ApiName = scopeName;
            options.Audience = serviceSettings.APIName;
        }
    }
}

IEdmModel GetEdmModel()
{
    var builder = new ODataConventionModelBuilder();
    builder.EntitySet<Campaign>("CampaignsSummary").EntityType.HasKey(item => item.Id);
    return builder.GetEdmModel();
}

/// <summary>
/// To do it public for the integration tests - alternative 2 https://docs.microsoft.com/en-us/aspnet/core/migration/50-to-60-samples?view=aspnetcore-6.0
/// </summary>
public partial class Program { }
