Vale, ahora necesito cubrir esta clase:

using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.PlasmaLogger.Interfaces;
using Infrastructure;
using Microsoft.Extensions.Options;
using Newtonsoft.Json;
using Omega.Business.Base.Enums;
using System.IO;
using System.Net.Http;
using System.Text;
using System.Threading.Tasks;

namespace Ald.Omega.Dispatcher.Application.Services
{
    /// <summary>
    /// Service to get Partner data
    /// </summary>
    public class PartnerService : IPartnerService
    {
        /// <summary>
        /// PlasmaLogger
        /// </summary>
        protected readonly IPlasmaLogger _plasmaLogger;
        /// <summary>
        /// ServiceSettings
        /// </summary>
        private readonly ServiceSettings _serviceSettings;
        /// <summary>
        /// HttpClientFactory
        /// </summary>
        IHttpClientFactory _httpClientFactory = null;

        /// <summary>
        /// Constructor
        /// </summary>
        /// <param name="plasmaLogger"></param>
        /// <param name="serviceSettings"></param>
        /// <param name="httpClientFactory"></param>
        public PartnerService(IPlasmaLogger plasmaLogger, IOptions<ServiceSettings> serviceSettings, IHttpClientFactory httpClientFactory)
        {
            _plasmaLogger = plasmaLogger;
            _serviceSettings = serviceSettings.Value;
            _httpClientFactory = httpClientFactory;
        }

        /// <summary>
        /// Get partner tenant
        /// </summary>
        /// <param name="code"></param>
        /// <returns></returns>
        public async Task<string> GetPartnerTenant(string code)
        {
            var client = _httpClientFactory.CreateClient("OmegaPartnerAPI");
            var uri = _serviceSettings.uriPartner + "Partners/" + code;
            var response = await client.GetAsync(uri);
            if (!response.IsSuccessStatusCode)
            {
                _plasmaLogger.WriteLog(code, LogCodes.Warning, errorDescription: $"{uri} to get partner returns {response?.StatusCode}");
                return null;
            }

            var partner = await FromResultToJson<Partner>(response);

            if(string.IsNullOrEmpty(partner.Tenant))
            {
                return code;
            }

            return partner.Tenant;
        }

        private async Task<T> FromResultToJson<T>(HttpResponseMessage response)
        {
            if (response != null && response.IsSuccessStatusCode)
            {
                var receiveStream = await response.Content.ReadAsStreamAsync();
                var readStream = new StreamReader(receiveStream, Encoding.UTF8);
                var text = readStream.ReadToEnd();
                return JsonConvert.DeserializeObject<T>(text);
            }
            return default(T);
        }
    }
}


Ya tengo la clase de tests preparada:

using Ald.Omega.PlasmaLogger.Interfaces;
using Infrastructure;
using Microsoft.Extensions.Options;
using Moq;
using Plasma2API.Services.Tests.Factories;
using System.Diagnostics.CodeAnalysis;
using System.Net.Http;
using Xunit;

namespace Plasma2API.Services.Test
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class PartnerServiceTest_L0
    {
        protected readonly Mock<IPlasmaLogger> _plasmaLogger;
        protected readonly IOptions<ServiceSettings> _serviceSettings;
        Mock<IHttpClientFactory> _httpClientFactory;

        public PartnerServiceTest_L0()
        {
            _plasmaLogger = new Mock<IPlasmaLogger>();
            _serviceSettings = Options.Create<ServiceSettings>(SettingsFactory.GetServiceSettings());
            _httpClientFactory = new Mock<IHttpClientFactory>();
        }


    }
}
