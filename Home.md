Entiendo que Con MockAuthorizationHandler te refieres a MockAuthorizationOmegaAdminAPIFactoryProgram. Esto es lo que hay:

using Ald.Omega.Dispatcher.Domain;
using Infraestructure.Security;
using Infrastructure;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.TestHost;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.DependencyInjection.Extensions;
using Microsoft.Extensions.Hosting;
using OmegaAdminAPI.Interfaces;
using OmegaAdminAPI.Services;
using RepositorySQLServer.Repositories;
using System.Collections.Generic;
using System.Security.Claims;
using System.Threading.Tasks;

namespace OmegaAdminAPI.Tests.Base
{
	public class RolesHandlerTesting : AuthorizationHandler<RolesRequirement>
	{
		/// <summary>
		/// Handle for testing
		/// </summary>
		/// <param name="context"></param>
		/// <param name="requirement"></param>
		/// <returns></returns>
		protected override Task HandleRequirementAsync(AuthorizationHandlerContext context, RolesRequirement requirement)
		{
			context.Succeed(requirement);
			return Task.CompletedTask;
		}
	}
	public class CountryAccessMock : ICountryAccess
	{
		public bool CheckCountrySourceWithNoAdmin(string country, ClaimsPrincipal user)
		{
            return false;
		}

		public bool IsAdmin(ClaimsPrincipal user)
		{
			return true;
		}

		public List<string> OwnersWithAccess(ClaimsPrincipal user)
		{
			return new List<string>() { "ES","IDF","FR","DE"};
		}

		public bool WithAccess(string country, ClaimsPrincipal use)
		{
            return true;
		}
	}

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
}
