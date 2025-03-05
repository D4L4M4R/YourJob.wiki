using System.Net.Http.Headers;
using System.Net.Http;
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Extensions.Options;
using Newtonsoft.Json;

public class AuthenticationDelegatingHandler : DelegatingHandler
{
    private Token _token = null;
    private readonly ISSettings _iSSettings;
    private readonly IHttpClientFactory _httpClientFactory;
    private readonly SemaphoreSlim _mutex = new SemaphoreSlim(1, 1);

    public AuthenticationDelegatingHandler(IOptions<ISSettings> iSSettings, IHttpClientFactory httpClientFactory)
    {
        _iSSettings = iSSettings.Value;
        _httpClientFactory = httpClientFactory;
    }

    private async Task<string> GetTokenAsync()
    {
        await _mutex.WaitAsync();
        try
        {
            if (_token == null || _token.ExpireTime <= DateTime.UtcNow)
            {
                _token = await FetchTokenAsync();
            }
            return _token.AccessToken;
        }
        finally
        {
            _mutex.Release();
        }
    }

    private async Task<Token> FetchTokenAsync()
    {
        var securityProps = new Dictionary<string, string>
        {
            { "client_id", _iSSettings.ClientId },
            { "client_secret", _iSSettings.ClientSecret },
            { "grant_type", _iSSettings.GrantType },
            { "scope", _iSSettings.Scope }
        };

        var request = new HttpRequestMessage(HttpMethod.Post, _iSSettings.Uri)
        {
            Content = new FormUrlEncodedContent(securityProps)
        };

        var client = _httpClientFactory.CreateClient();
        var response = await client.SendAsync(request);
        response.EnsureSuccessStatusCode();
        var result = await response.Content.ReadAsStringAsync();
        return JsonConvert.DeserializeObject<Token>(result);
    }

    protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken cancellationToken)
    {
        var token = await GetTokenAsync();
        request.Headers.Authorization = new AuthenticationHeaderValue("Bearer", token);
        return await base.SendAsync(request, cancellationToken);
    }
}
