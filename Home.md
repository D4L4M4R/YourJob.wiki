Ahora tengo esta clase que tengo que cubrir con SonarQube:

using Ald.Omega.PlasmaLogger.Interfaces;
using Infrastructure;
using Microsoft.Azure.Cosmos;
using PartnerCommunicator.Abstractions.Exceptions;
using PartnerCommunicator.Abstractions.Models;
using RepositoryCosmosDB.Models;
using RepositoryCosmosDB.SubmissionRepository;
using System;
using System.Collections.Generic;
using System.Text;
using System.Threading.Tasks;

namespace OmegaPartnerAPI.Services
{
	public abstract class ThreadSubmissionBase : FeedBase
	{
		protected readonly ISubmissionCosmosRepository _submissionCosmosRepository;
		protected readonly IPlasmaLogger _logService;
		public ThreadSubmissionBase(ISubmissionCosmosRepository submissionCosmosRepository, IPlasmaLogger logService)
		{
			this._submissionCosmosRepository = submissionCosmosRepository;
			this._logService = logService;
		}

		/// <summary>
		/// Set the error message
		/// Set correct false
		/// Save in cosmos
		/// </summary>
		/// <param name="submission"></param>
		/// <param name="errorMessage"></param>
		/// <returns></returns>
		protected async Task SaveSubmissionError(SubmissionDocument submission, string errorMessage)
		{
			submission.ErrorMessage = errorMessage;
			submission.Correct = false;
			await _submissionCosmosRepository.UpdateAsync(submission);
		}
		/// <summary>
		/// Save submission with correct true to tell Omega List is ready
		/// </summary
		/// <param name="submission"></param>
		/// <param name="errorMessage"></param>
		/// <param name="process"></param>
		/// <returns></returns>
		protected async Task UpdateSubmissionForceCorrect(SubmissionDocument submission, string process)
		{
			submission.Correct = true;
			try
			{
				await _submissionCosmosRepository.UpdateAsync(submission);
			}
			catch (CosmosException ex)
			{
				_logService.WriteLog("SaveStockSubmission", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"Error storing submission {process} info: " + ex.StatusCode, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
			catch (Exception ex)
			{
				_logService.WriteLog("SaveStockSubmission", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"Error storing submission {process} info: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
		}
		protected List<Error> ProcessGenericError(string sku, string marketplaceId, StringBuilder errors, Exception ex, string process)
		{
			if (string.IsNullOrEmpty(sku))
			{
				_logService.WriteLog(process, Omega.Business.Base.Enums.LogCodes.Warning, errorDescription: $"Generic error - processing {process} - campaign sku is null to {marketplaceId} {ex.Message}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				errors.AppendLine($"Error sending campaign with sku null to {marketplaceId}");
				return new List<PartnerCommunicator.Abstractions.Models.Error>()
					{
						new PartnerCommunicator.Abstractions.Models.Error()
						{
							Description = $"Generic error - processing campaign {process} - {sku} in {marketplaceId} {ex.Message}",
							ErrorType = PartnerCommunicator.Abstractions.Models.Error.Type.Error
						}
					};
			}
			if (ex is ArgumentException && ex.Message.Contains("newStock can't be negative"))
			{
				_logService.WriteLog(process, Omega.Business.Base.Enums.LogCodes.StockControl, errorDescription: $"Generic error - processing {process} - campaign {sku} to {marketplaceId} {ex.Message}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
			}
			else
			{
				_logService.WriteLog(process, Omega.Business.Base.Enums.LogCodes.Warning, errorDescription: $"Generic error - processing {process} - campaign {sku} to {marketplaceId} {ex.Message}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
			}
			errors.AppendLine($"Error sending campaign {sku} to {marketplaceId}");
			return new List<PartnerCommunicator.Abstractions.Models.Error>()
					{
						new PartnerCommunicator.Abstractions.Models.Error()
						{
							Description = $"Generic error - processing campaign {process} - {sku} in {marketplaceId} {ex.Message}",
							ErrorType = PartnerCommunicator.Abstractions.Models.Error.Type.Error
						}
					};
		}
		protected List<Error> ProcessCommunicationError(string sku, string marketplaceId, CommunicationException ex, string process, StringBuilder errors)
		{
			switch (ex.HttpStatusCode)
			{
				case System.Net.HttpStatusCode.Conflict:
					_logService.WriteLog(process, Omega.Business.Base.Enums.LogCodes.Warning, errorDescription: $"Communication Error CONFLICT - processing {process} campaign {sku} to {marketplaceId}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
					break;
				case System.Net.HttpStatusCode.BadGateway:
					_logService.WriteLog(process, Omega.Business.Base.Enums.LogCodes.Warning, errorDescription: $"Communication Error BAD GATEWAY- processing {process} campaign {sku} to {marketplaceId}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
					break;
				default:
					_logService.WriteLog(process, Omega.Business.Base.Enums.LogCodes.Warning, errorDescription: $"Communication Error - {ex.HttpStatusCode} processing {process} campaign {sku} to {marketplaceId}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
					break;
			}
			errors.AppendLine($"Error sending campaign {sku} to {marketplaceId} in process {process}");
			return new List<PartnerCommunicator.Abstractions.Models.Error>()
					{
						new PartnerCommunicator.Abstractions.Models.Error()
						{
							Description = $"Communication Error - processing {process} - {sku} in {marketplaceId} {ex.Message}",
							ErrorType = PartnerCommunicator.Abstractions.Models.Error.Type.Error
						}
					};
		}
		protected List<Error> ProcessArgumentException(string sku, string marketplaceId, StringBuilder errors, ArgumentException ex, string process)
		{
			_logService.WriteLog(process, Omega.Business.Base.Enums.LogCodes.Error, errorDescription: "Error submit cancellation campaign feed. Wrong campaign data: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
			errors.AppendLine($"Error sending campaign {sku} to {marketplaceId}");
			return new List<PartnerCommunicator.Abstractions.Models.Error>()
					{
						new PartnerCommunicator.Abstractions.Models.Error()
						{
							Description = $"Argument exception - processing campaign {process} -  {sku} in {marketplaceId} {ex.Message}",
							ErrorType = PartnerCommunicator.Abstractions.Models.Error.Type.Error
						}
					};
		}

	}
}

Esta es mi clase de test:

using Ald.Omega.PlasmaLogger.Interfaces;
using RepositoryCosmosDB.SubmissionRepository;
using System.Diagnostics.CodeAnalysis;
using Moq;
using Xunit;

namespace OmegaPartnerAPI_Services.Test
{
    [ExcludeFromCodeCoverage]
    [Trait("Level", "L0")]
    public class ThreadSubmissionBaseTest_L0
    {
		private readonly Mock<ISubmissionCosmosRepository> _submissionCosmosRepository;
        private readonly Mock<IPlasmaLogger> _logService;

        public ThreadSubmissionBaseTest_L0()
        {
			_logService = new Mock<IPlasmaLogger>();
            _submissionCosmosRepository = new Mock<ISubmissionCosmosRepository>();
        }
    }
}
