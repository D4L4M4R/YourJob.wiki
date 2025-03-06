Por ahora no quiero tener los Endpoints login y logout. Eso es para el paso 3.
Primero quiero que el BFF cuando llame desde Angular me añada la seguridad automáticamente y ver que redirige a la API final y que esta no devuelve un 401 Unauthorized.


Tengo en otra API esta clase que maneja estos policies y estos roles:


using Microsoft.Extensions.DependencyInjection;
using OmegaConsole.Helpers;
using OmegaConsole.Interfaces;
using OmegaConsole.Models;
using OmegaConsole.Services;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Net;
using System.Net.Http;
using System.Threading.Tasks;

namespace OmegaConsole.Extensions
{
    public static class IServiceCollectionExtensions
    {
        public static IServiceCollection AddOmegaAuthorizationPolicies(this IServiceCollection services)
        {
            services.AddAuthorization(options =>
            {
                options.AddPolicy("AllALDUser", policy => policy.RequireRole("GlobalAdmin", "ALDReports", "ALDUser", "ALDMarketing", "ALDRisk", "ALDStockControl", "ALDAdmin",
                    "ALDLogger", "ALDPartnerLogger", "ALDExcelBatch", "ALDExcelBatch_ES", "ALDExcelBatch_GB", "ALDExcelBatch_PL", "ALDExcelBatch_FR", "ALDExcelBatch_BE",
                    "ALDExcelBatch_DE", "ALDExcelBatch_NL", "ALDExcelBatch_IT", "ALDExcelBatch_PT", "ALDExcelBatch_DK", "ALDExcelBatch_SE", "ALDExcelBatch_FI",
                    "ALDExcelBatch_AT", "ALDExcelBatch_CH", "ALDExcelBatch_HU", "ALDExcelBatch_PE", "ALDExcelBatch_GR", "ALDExcelBatch_RO", "ALDExcelBatch_BG", "ALDExcelBatch_NO", "ALDExcelBatch_TR"));
                options.AddPolicy("GlobalAdmin", policy => policy.RequireRole("GlobalAdmin"));
                options.AddPolicy("ALDAdmin", policy => policy.RequireRole("GlobalAdmin", "ALDAdmin"));
                options.AddPolicy("ALDUser", policy => policy.RequireRole("GlobalAdmin", "ALDReports", "ALDUser", "ALDMarketing", "ALDRisk", "ALDStockControl", "ALDAdmin"));
                options.AddPolicy("ALDReports", policy => policy.RequireRole("GlobalAdmin", "ALDReports", "ALDAdmin"));
                //Upload images for a campaign
                options.AddPolicy("ALDMarketing", policy => policy.RequireRole("GlobalAdmin", "ALDMarketing", "ALDAdmin"));
                options.AddPolicy("Transactions", policy => policy.RequireRole("GlobalAdmin", "ALDRisk", "ALDAdmin"));
                options.AddPolicy("StockControl", policy => policy.RequireRole("GlobalAdmin", "ALDStockControl", "ALDAdmin"));
                options.AddPolicy("ALDPartnerLogger", policy => policy.RequireRole("GlobalAdmin", "ALDPartnerLogger", "ALDAdmin"));
                options.AddPolicy("ALDLoggerAccess", policy => policy.RequireRole("GlobalAdmin", "ALDAdmin", "ALDLogger", "Spain_Validations", "ALDMasterData"));
                options.AddPolicy("ALDMasterData", policy => policy.RequireRole("GlobalAdmin", "ALDAdmin", "ALDMasterData"));
                //flex campaign
                options.AddPolicy("ALDFlex", policy => policy.RequireRole("GlobalAdmin", "ALDExcelBatch", "ALDAdmin",
                    "ALDExcelBatch_ES", "ALDExcelBatch_GB", "ALDExcelBatch_PL", "ALDExcelBatch_FR", "ALDExcelBatch_BE",
                    "ALDExcelBatch_DE", "ALDExcelBatch_NL", "ALDExcelBatch_IT", "ALDExcelBatch_PT", "ALDExcelBatch_DK",
                    "ALDExcelBatch_SE", "ALDExcelBatch_FI", "ALDExcelBatch_AT", "ALDExcelBatch_CH", "ALDExcelBatch_HU",
                    "ALDExcelBatch_PE", "ALDExcelBatch_GR", "ALDExcelBatch_RO", "ALDExcelBatch_BG", "ALDExcelBatch_NO",
                    "ALDExcelBatch_TR"));

                //flex country -> can't see the orders...
                options.AddPolicy("ALDFlexCountry", policy => policy.RequireRole("ALDExcelBatch_ES", "ALDExcelBatch_GB", "ALDExcelBatch_PL", "ALDExcelBatch_FR", "ALDExcelBatch_BE",
                    "ALDExcelBatch_DE", "ALDExcelBatch_NL", "ALDExcelBatch_IT", "ALDExcelBatch_PT", "ALDExcelBatch_DK",
                    "ALDExcelBatch_SE", "ALDExcelBatch_FI", "ALDExcelBatch_AT", "ALDExcelBatch_CH", "ALDExcelBatch_HU",
                    "ALDExcelBatch_PE", "ALDExcelBatch_GR", "ALDExcelBatch_RO", "ALDExcelBatch_BG", "ALDExcelBatch_NO", "ALDExcelBatch_TR"));
                //Log Campaign Error
                options.AddPolicy("Spain_Validations", policy => policy.RequireRole("GlobalAdmin", "ALDAdmin", "Spain_Validations"));
                options.AddPolicy("ALDLogger", policy => policy.RequireRole("GlobalAdmin", "ALDLogger"));
                options.AddPolicy("CancelCampaignUser", policy => policy.RequireRole("CancelCampaign", "GlobalAdmin", "ALDAdmin"));

                //Special Offers Management security
                options.AddPolicy("SpecialOffersManagement", policy => policy.RequireRole("GlobalAdmin", "ALDAdmin", "SpecialOffersManagement"));
                options.AddPolicy("ExchangeOrderManagement", policy => policy.RequireRole("GlobalAdmin", "ExchangeOrderManagement"));
            });

            return services;
        }
        public static IServiceCollection AddOmegaHttpClients(this IServiceCollection services, APIMSettings settings, Endpoints _endpoints)
        {
            services.AddHttpClient(InfrastructureConstants.TokenClient, client => client.Timeout = TimeSpan.FromSeconds(30));
            services.AddTransient<AuthenticationDelegatingHandler>();
            services.AddTransient<SpecialOffersAuthenticationDelegationHandler>();

            services.AddHttpClient<IOmegaAPIClientService, OmegaAPIClientService>(InfrastructureConstants.OmegaAPIClient,
                    client =>
                    {
                        client.BaseAddress = new Uri($"{_endpoints.OmegaBase}");
                        client.Timeout = TimeSpan.FromSeconds(300);
                        client.DefaultRequestHeaders.Add("x-ald-subscription-key", settings.Subscription_key_omegapi);
                    }
                )
                .AddHttpMessageHandler<AuthenticationDelegatingHandler>()
                .SetHandlerLifetime(TimeSpan.FromHours(2));

            services.AddHttpClient<IOmegaClientService, OmegaClientService>(InfrastructureConstants.OmegaConsoleAPIClient,
                    client =>
                    {
                        client.BaseAddress = new Uri($"{_endpoints.OmegaAdminApiBase}");
                        client.Timeout = TimeSpan.FromSeconds(300);
                        client.DefaultRequestHeaders.Add("x-ald-subscription-key", settings.Subscription_key_consoleapi);
                    }
                )
                .AddHttpMessageHandler<AuthenticationDelegatingHandler>()
                .SetHandlerLifetime(TimeSpan.FromHours(2));


            services.AddHttpClient<IOmegaPartnerAPIClientService, OmegaPartnerAPIClientService>(InfrastructureConstants.OmegaPartnerAPIClient,
                    client =>
                    {
                        client.BaseAddress = new Uri($"{_endpoints.OmegaPartnerBase}");
                        client.Timeout = TimeSpan.FromSeconds(300);
                        client.DefaultRequestHeaders.Add("x-ald-subscription-key", settings.Subscription_key_partnerapi);
                    }
                )
                .AddHttpMessageHandler<AuthenticationDelegatingHandler>()
                .SetHandlerLifetime(TimeSpan.FromHours(2));


            services.AddHttpClient(InfrastructureConstants.OmegaLandingAPIClient,
                    client =>
                    {
                        client.Timeout = TimeSpan.FromSeconds(300);
                        client.DefaultRequestHeaders.Add("x-ald-subscription-key", settings.Subscription_key_landingapi);
                    }
                )
                .ConfigurePrimaryHttpMessageHandler(() =>
                {
                    return new HttpClientHandler()
                    {
                        UseDefaultCredentials = true,
                        Credentials = new NetworkCredential(InfrastructureConstants.UserNameLanding, InfrastructureConstants.PasswordLanding),
                    };
                })
               .SetHandlerLifetime(TimeSpan.FromHours(1));

            services.AddHttpClient(InfrastructureConstants.OmegaMockClient, client => client.Timeout = TimeSpan.FromSeconds(300))
                .ConfigurePrimaryHttpMessageHandler(() =>
                {
                    return new HttpClientHandler()
                    {
                        UseDefaultCredentials = true,
                        Credentials = new NetworkCredential(InfrastructureConstants.UserName, InfrastructureConstants.Password),
                    };
                })
               .SetHandlerLifetime(TimeSpan.FromHours(1));

            services.AddHttpClient<ISpecialOffersAPIClientService, SpecialOffersAPIClientService>(InfrastructureConstants.SpecialOffersAPIClient,
                    client =>
                    {
                        client.BaseAddress = new Uri($"{_endpoints.APIMBase}{_endpoints.SpecialOffersBase}");
                        client.Timeout = TimeSpan.FromSeconds(300);
                        client.DefaultRequestHeaders.Add("x-ald-subscription-key", settings.Subscription_key_specialoffers);
                    }
                )
                .AddHttpMessageHandler<SpecialOffersAuthenticationDelegationHandler>()
                .SetHandlerLifetime(TimeSpan.FromHours(2));

            return services;

        }
    }
}




    public class OmegaClientService : OmegaClientServiceBase, IOmegaClientService
    {
        public OmegaClientService(HttpClient httpClient, IConsoleLogger plasmaLogger) : base(httpClient, plasmaLogger)
        {
        }
    }
	
	public interface IOmegaClientService : IOmegaClientServiceBase
{
}

public interface IOmegaClientServiceBase
{
    Task<T> GetDeserializedAsync<T>(string uri);
    Task<T> GetDeserializedAsync<T>(string uri, string country, string partner, string channel);
    Task<HttpResponseMessage> GetResponseAsync(string uri, string country, string partner, string channel);
    Task<int?> CreateJob(string channel, string partner, string country, List<IFormFile> files, string operation, string columnDelimiter, string lineEnding, string fileName, string contentType);
	Task<HttpResponseMessage> PutAsync(string uri, string country, string partner, string channel, HttpContent content);
}

    /// <summary>
    /// Base class to inject the client and the logger
    /// </summary>
    public abstract class OmegaClientServiceBase : IOmegaClientServiceBase
    {
        public readonly HttpClient _httpClient;
        protected IConsoleLogger _plasmaLogger;

        public OmegaClientServiceBase(
            HttpClient httpClient,
            IConsoleLogger plasmaLogger)
        {
            _httpClient = httpClient;
            _plasmaLogger = plasmaLogger;
        }


        public async Task<T> GetDeserializedAsync<T>(string uri)
        {
            HttpResponseMessage response = null;
            T deserializedResult = default;
            try
            {
                response = await _httpClient.GetAsync(uri);
                if (response == null || !response.IsSuccessStatusCode)
                {
                    _plasmaLogger.WriteLog(string.Empty, LogCodes.Warning, errorDescription: $"Response not success on GET {uri}: {response.ContentAsString()}");
                }
            }
            catch (Exception e)
            {
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Warning, errorDescription: $"Unexpected error on GET {uri}: {response.ContentAsString()}", exceptionMessage: CustomJsonConvert.SerializeObject(e));
            }
            finally
            {
                if (response != null && response.IsSuccessStatusCode)
                {
                    deserializedResult = await FromResultToJson<T>(response);
                }
            }
            return deserializedResult;
        }

        private async Task<T> FromResultToJson<T>(HttpResponseMessage response)
        {
            if (response == null)
                throw new ArgumentNullException("Response is null");

            try
            {
                var receiveStream = await response.Content.ReadAsStreamAsync();
                var readStream = new StreamReader(receiveStream, Encoding.UTF8);
                var text = readStream.ReadToEnd();

                return JsonConvert.DeserializeObject<T>(text);
            }
            catch (Exception e)
            {
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Warning, errorDescription: $"Error parsing json: response not deserialized to {typeof(T)}", exceptionMessage: CustomJsonConvert.SerializeObject(e));
                return default(T);
            }
        }
        /// <summary>
        /// To call special offers api
        /// </summary>
        /// <typeparam name="T"></typeparam>
        /// <param name="uri"></param>
        /// <param name="country"></param>
        /// <param name="partner"></param>
        /// <param name="channel"></param>
        /// <returns></returns>
        public async Task<T> GetDeserializedAsync<T>(string uri, string country, string partner, string channel)
        {
            HttpResponseMessage response = null;
            T deserializedResult = default;
            try
            {
                if (!string.IsNullOrEmpty(country))
                    _httpClient.DefaultRequestHeaders.Add("x-country", country);
                if (!string.IsNullOrEmpty(partner))
                    _httpClient.DefaultRequestHeaders.Add("x-partner", partner);
                if (!string.IsNullOrEmpty(channel))
                    _httpClient.DefaultRequestHeaders.Add("x-saleschannel", channel);

                response = await _httpClient.GetAsync(uri);
                if (response == null || (!response.IsSuccessStatusCode && (int)response.StatusCode>=500))
                {
                    _plasmaLogger.WriteLog(string.Empty, LogCodes.Warning, errorDescription: $"Response not success on GET {uri}: {response.ContentAsString()}");
                }
            }
            catch (Exception e)
            {
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Warning, errorDescription: $"Unexpected error on GET {uri}: {response.ContentAsString()}", exceptionMessage: CustomJsonConvert.SerializeObject(e));
            }
            finally
            {   
                if (response != null && response.IsSuccessStatusCode)
                {
                    deserializedResult = await FromResultToJson<T>(response);
                }
            }
            return deserializedResult;
        }
        /// <summary>
        /// To call special offers api
        /// </summary>
        /// <typeparam name="T"></typeparam>
        /// <param name="uri"></param>
        /// <param name="country"></param>
        /// <param name="partner"></param>
        /// <param name="channel"></param>
        /// <returns></returns>
        public async Task<HttpResponseMessage> GetResponseAsync(string uri, string country, string partner, string channel)
        {
            HttpResponseMessage response = null;
            try
            {
                if (!string.IsNullOrEmpty(country))
                    _httpClient.DefaultRequestHeaders.Add("x-country", country);
                if (!string.IsNullOrEmpty(partner))
                    _httpClient.DefaultRequestHeaders.Add("x-partner", partner);
                if (!string.IsNullOrEmpty(channel))
                    _httpClient.DefaultRequestHeaders.Add("x-saleschannel", channel);

                response = await _httpClient.GetAsync(uri);
                if (response == null || (!response.IsSuccessStatusCode && (int)response.StatusCode >= 500))
                {
                    _plasmaLogger.WriteLog(string.Empty, LogCodes.Warning, errorDescription: $"Response not success on GET {uri}: {response.ContentAsString()}");
                }
            }
            catch (Exception e)
            {
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Warning, errorDescription: $"Unexpected error on GET {uri}: {response.ContentAsString()}", exceptionMessage: CustomJsonConvert.SerializeObject(e));
            }
            return response;
        }

        public async Task<int?> CreateJob(string channel, string partner, string country, List<IFormFile> files, string operation, string columnDelimiter, string lineEnding = "CRLF", string fileName = "", string contentType = "text/csv")
        {
            if (string.IsNullOrWhiteSpace(channel))
            {
                throw new ArgumentException($"'{nameof(channel)}' cannot be null or whitespace.", nameof(channel));
            }

            if (string.IsNullOrWhiteSpace(partner))
            {
                throw new ArgumentException($"'{nameof(partner)}' cannot be null or whitespace.", nameof(partner));
            }

            if (string.IsNullOrWhiteSpace(country))
            {
                throw new ArgumentException($"'{nameof(country)}' cannot be null or whitespace.", nameof(country));
            }

            if (!(files?.Any() ?? false))
            {
                throw new ArgumentNullException(nameof(files));
            }

            if (string.IsNullOrEmpty(operation))
            {
                throw new ArgumentException($"'{nameof(operation)}' cannot be null or empty.", nameof(operation));
            }

            if (string.IsNullOrWhiteSpace(columnDelimiter))
            {
                throw new ArgumentException($"'{nameof(columnDelimiter)}' cannot be null or whitespace.", nameof(columnDelimiter));
            }

            var basePath = $"bulk/jobs";

            if (!string.IsNullOrEmpty(country))
                _httpClient.DefaultRequestHeaders.Add("x-country", country);
            if (!string.IsNullOrEmpty(partner))
                _httpClient.DefaultRequestHeaders.Add("x-partner", partner);
            if (!string.IsNullOrEmpty(channel))
                _httpClient.DefaultRequestHeaders.Add("x-saleschannel", channel);

            //Client has the base path already
            //_httpClient.DefaultRequestHeaders.Add("Content-Type", contentType);
            ByteArrayContent content = null;
            var path = $"{basePath}?operation={operation}&columnDelimiter={columnDelimiter}&lineEnding={lineEnding}&fileName={fileName}";
            foreach (var formFile in files)
            {
                if (formFile.Length > 0)
                {
                    using (var stream = new MemoryStream())
                    {
                        await formFile.CopyToAsync(stream);
                        content = new ByteArrayContent(stream.ToArray());
                        content.Headers.Remove("Content-Type");
                        content.Headers.Add("Content-Type", contentType);
                    }
                }
            }
            var httpResponse = await _httpClient.PostAsync(path, content);
            if (httpResponse.IsSuccessStatusCode)
            {
                try
                {
                    return (httpResponse.ContentAsType<dynamic>()).id;
                }
                catch
                {
                    throw new Infrastructure.Exceptions.OmegaCommunicationException($"The job was created but the id can't be retrieved",System.Net.HttpStatusCode.OK);
                }

            }
            else
            {
                var reason = httpResponse.StatusCode == System.Net.HttpStatusCode.BadRequest ? httpResponse.ContentAsString() : $"Error status {httpResponse.StatusCode.ToString()}";
                throw new Infrastructure.Exceptions.OmegaCommunicationException($"Error creating job {reason}", httpResponse.StatusCode);
            }
        }

		/// <summary>
		/// To call special offers api
		/// </summary>
		/// <typeparam name="T"></typeparam>
		/// <param name="uri"></param>
		/// <param name="country"></param>
		/// <param name="partner"></param>
		/// <param name="channel"></param>
		/// <returns></returns>
		public async Task<HttpResponseMessage> PutAsync(string uri, string country, string partner, string channel, HttpContent content)
		{
			HttpResponseMessage response = null;
			try
			{
				if (!string.IsNullOrEmpty(country))
					_httpClient.DefaultRequestHeaders.Add("x-country", country);
				if (!string.IsNullOrEmpty(partner))
					_httpClient.DefaultRequestHeaders.Add("x-partner", partner);
				if (!string.IsNullOrEmpty(channel))
					_httpClient.DefaultRequestHeaders.Add("x-saleschannel", channel);

				response = await _httpClient.PutAsync(uri, content);
				if (response == null || (!response.IsSuccessStatusCode && (int)response.StatusCode >= 500))
				{
					_plasmaLogger.WriteLog(string.Empty, LogCodes.Warning, errorDescription: $"Response not success on PUT {uri}: {response.ContentAsString()}");
				}
			}
			catch (Exception e)
			{
				_plasmaLogger.WriteLog(string.Empty, LogCodes.Warning, errorDescription: $"Unexpected error on PUT {uri}: {response.ContentAsString()}", exceptionMessage: CustomJsonConvert.SerializeObject(e));
			}
			return response;
		}
	}





El que me interesa implementar en el BFF para que la API final no me de un 401 es este:

InfrastructureConstants.OmegaConsoleAPIClient

Me ayudas a implementarlo?