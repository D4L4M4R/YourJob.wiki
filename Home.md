Necesito un test L2 para
https://listing-creation.api.autoscout24.com/makes?makeId=14&culture=de-DE&marketplace=de

Esto es lo que tengo:

using System.Diagnostics.CodeAnalysis;
using System.Threading.Tasks;
using Xunit;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Tests
{
    [Trait("Level", "L2")]
    [ExcludeFromCodeCoverage]
    public class ModelsServiceTest_L2BaseTest: BaseTest
    {
        public ModelsServiceTest_L2BaseTest() : base()
        {
        }

        [Fact]
        public async Task CloseOperationCampaign_WithExistingListing_ShouldWork()
        {

        }
    }
}


using Microsoft.Extensions.Configuration;
using System;
using System.Net.Http;
using System.Text;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Tests
{
    public class BaseTest
    {
        protected readonly HttpClient _httpClient;
        public string UserName { get; internal set; }
        public string Password { get; internal set; }

        private string Credentials { get; set; }
        public BaseTest()
        {
            var configuration = new ConfigurationBuilder()
               .AddUserSecrets<BaseTest>()
               .AddJsonFile("appsettings.json", optional: true, reloadOnChange: true)
               .Build();

            UserName = configuration["AutoscoutDe:Username"];
            Password = configuration["AutoscoutDe:Password"];

            Credentials = Convert.ToBase64String(Encoding.UTF8.GetBytes($"{UserName}:{Password}"));
            _httpClient = new HttpClient();
            _httpClient.DefaultRequestHeaders.Add("Authorization", $"Basic {Credentials}");
        }
    }
}
