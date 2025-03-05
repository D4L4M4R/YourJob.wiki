public class AuthenticationDelegatingHandler : DelegatingHandler
{
	private Token token = null;
	private readonly ISSettings _iSSettings;
	readonly Mutex mutex = new Mutex();
	private readonly IHttpClientFactory _httpClientFactory;

	/// <summary>
	/// Constructor
	/// </summary>
	/// <param name="iSSettings"></param>
	/// <param name="logger"></param>
	/// <param name="_httpClientFactory"></param>
	public AuthenticationDelegatingHandler(IOptions<ISSettings> iSSettings, IHttpClientFactory httpClientFactory)
	{
		_iSSettings = iSSettings.Value;
		_httpClientFactory = httpClientFactory;
    }

    /// <summary>
    /// Return the current token if exists and it isn't expired
    /// else ask for a new one from IS
    /// </summary>
    /// <returns></returns>
    public string CurrentToken()
	{
		try
		{
			mutex.WaitOne();
			if (token == null || token.expire_time <= DateTime.Now)
			{
				token = DoAccess().Result;
			}
			return token.access_token;
		}
		catch (Exception)
		{
			throw;
		}
		finally
		{
			mutex.ReleaseMutex();
		}
	}
	/// <summary>
	/// Call to identity server service and take a token for the client
	/// </summary>
	/// <returns></returns>
	private async Task<Token> DoAccess()
	{
		Token _token = null;
		var securityProps = new List<KeyValuePair<string, string>>
		{
			new KeyValuePair<string, string>(nameof(_iSSettings.client_id), _iSSettings.client_id),
			new KeyValuePair<string, string>(nameof(_iSSettings.client_secret), _iSSettings.client_secret),
			new KeyValuePair<string, string>(nameof(_iSSettings.grant_type), _iSSettings.grant_type),
			new KeyValuePair<string, string>(nameof(_iSSettings.scope), _iSSettings.scope)
		};
		var request = new HttpRequestMessage
		{
			Method = new HttpMethod("POST"),
			RequestUri = new Uri(_iSSettings.uri),
			Content = new FormUrlEncodedContent(securityProps)
		};
		var client = _httpClientFactory.CreateClient(InfrastructureConstants.TokenClient);
		var response = await client.SendAsync(request);
		var result = response.Content.ReadAsStringAsync().GetAwaiter().GetResult();
		_token = JsonConvert.DeserializeObject<Token>(result);
		if (!string.IsNullOrWhiteSpace(_token?.expires_in))
		{
			if (double.TryParse(_token.expires_in, out var test))
			{
				_token.expire_time = DateTime.Now.AddSeconds(Double.Parse(_token.expires_in));
			}
			else
			{
				throw new Exception("expires not seem to be double " + _token.expires_in);
			}
		}
		else
		{
			var data = _token == null ? "token null" : "expires empty";
			throw new Exception("token not valid: " + data);
		}
		return _token;
	}

	/// <summary>
	/// Send the http request
	/// </summary>
	/// <param name="request"></param>
	/// <param name="cancellationToken"></param>
	/// <returns></returns>
	protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken cancellationToken)
	{
		var tokenString = this.CurrentToken();
		
		request.Headers.Authorization = new AuthenticationHeaderValue("Bearer", tokenString);
		return await base.SendAsync(request, cancellationToken);
	}
}