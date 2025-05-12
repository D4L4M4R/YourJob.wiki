Vale, ahora necesito hacer la cobertura para Sonarqube de esta clase:

using Ald.Omega.PlasmaLogger.Interfaces;
using CosmosDbRepository.Exceptions;
using Infrastructure;
using Infrastructure.Exceptions;
using Microsoft.AspNetCore.Http;
using Newtonsoft.Json;
using RepositoryCosmosDB.Exceptions;
using System;
using System.Net;
using System.Threading.Tasks;

namespace OmegaPartnerAPI.Middleware
{
	public class ExceptionHandlerMiddleware
	{
		private IPlasmaLogger _plasmaLogger;
		private readonly RequestDelegate _next;

		public ExceptionHandlerMiddleware(RequestDelegate next)
		{
			_next = next;
		}

		public async Task Invoke(HttpContext context, IPlasmaLogger plasmaLogger)
		{
			_plasmaLogger = plasmaLogger;
			try
			{
				await _next(context);
			}
			catch (Exception ex)
			{
				await ConvertException(context, ex);
			}
		}

		private Task ConvertException(HttpContext context, Exception exception)
		{
			HttpStatusCode httpStatusCode = HttpStatusCode.InternalServerError;

			context.Response.ContentType = "application/json";

			var result = string.Empty;

			switch (exception)
			{
				case OrderNotFoundException orderNotFoundException:
					httpStatusCode = HttpStatusCode.NotFound;
					result = exception.Message;
					break;
				case ExistingMarketplaceOrderIdException:
				case SubmissionIsCorrectException:
					httpStatusCode = HttpStatusCode.Conflict;
					result = exception.Message;
					break;
				case OmegaAPICommunicationException ex:
					if (ex.StatusCode != (int)HttpStatusCode.Conflict)
					{
						_plasmaLogger.WriteLog("-", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: "OmegaAPICommunicationException: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
					}
					httpStatusCode = (HttpStatusCode)ex.StatusCode;
					result = exception.Message;
					break;
				case TaskCanceledException ex:
					_plasmaLogger.WriteLog("-", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: "TaskCanceledException: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
					result = "There was some communication problem. Please, try again in a few seconds. If the problem persists contact with our tecnical support.";
					break;
				default:
					httpStatusCode = HttpStatusCode.InternalServerError;
					result = exception.Message;
					break;
			}

			context.Response.StatusCode = (int)httpStatusCode;

			if (result == string.Empty)
			{
				result = JsonConvert.SerializeObject(new { error = exception.Message });
			}

			return context.Response.WriteAsync(result);
		}
	}
}


He creado esta clase:

using Ald.Omega.PlasmaLogger.Interfaces;
using Moq;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using Xunit;

namespace OmegaPartnerAPI.IntegrationsTests.Middleware
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class ExceptionHandlerMiddlewareTest_L0
    {
        public readonly Mock<IPlasmaLogger> logService;

        public ExceptionHandlerMiddlewareTest_L0()
        {
            logService = new Mock<IPlasmaLogger>();
        }
    }
}