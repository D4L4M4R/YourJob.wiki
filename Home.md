	public class MockAuthorizationOmegaAdminAPIFactoryProgram<TProgram>
        : BaseOmegaAdminAPIFactoryProgram<TProgram> where TProgram : class
    {
        /// <summary>
        /// Configure test services
        /// </summary>
        /// <param name="builder"></param>
        protected override void ConfigureWebHost(IWebHostBuilder builder)
        {
            builder.ConfigureTestServices(services =>
            {
                // Don't run IHostedServices when running as a test
                services.RemoveAll(typeof(IHostedService));
                services.AddScoped<IOwnerService, OwnerService>();
                services.AddScoped<IOwnerRepository, OwnerRepository>();
				services.AddScoped<ICountryAccess, CountryAccessMock>();
				services.AddSingleton<IAuthorizationHandler, RolesHandlerTesting>();

				services.Configure<AuthenticationOptions>(o =>
				{
					if (o.Schemes is List<AuthenticationSchemeBuilder> schemes)
					{		
						schemes.RemoveAll(s => s.Name == AuthenticationOmegaSchemes.AAD);
						o.SchemeMap.Remove(AuthenticationOmegaSchemes.AAD);
					}
				});

				//Add a authentication by default
				services.AddAuthentication(AuthenticationOmegaSchemes.AAD)
                .AddScheme<AuthenticationSchemeOptions, ConsoleAuthHandler>(
						AuthenticationOmegaSchemes.AAD, options => { });
            });
        }
    }