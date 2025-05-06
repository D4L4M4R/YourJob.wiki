Pues sigue sin lanzar la excepción:

        [Fact]
        public void GetCloseOperationInfoList_WhenExceptionThrown_LogsAndThrows()
        {
            // Arrange
            var exception = new Exception("Something went wrong");

            mockRepo.Setup(r => r.GetOperationErrorListByStatus(false, 5, 2, out It.Ref<int>.IsAny))
                    .Throws(exception);

            var sut = new CloseOperationInfoService(mockLogger.Object, mockRepo.Object, mockOptions);

            // Act
            Action act = () =>
            {
                int totalCountOut;
                sut.GetCloseOperationInfoList(false, 5, 2, out totalCountOut);
            };

            // Assert
            act.Should().Throw<Exception>().WithMessage("Something went wrong");

            mockLogger.Verify(x => x.WriteLog(
                "ListCloseOperationInfo",
                LogCodes.Error,
                It.IsAny<string>(),
                It.Is<string>(msg => msg.Contains("Error Getting all the closing operation info in Cosmos")),
                It.Is<string>(msg => msg.Contains("Something went wrong"))
            ), Times.Once);
        }


Aunque ya la tienes, te vuelvo a pasar la clase a testear:

using Ald.Omega.PlasmaLogger.Interfaces;
using CosmosDbServices.Interfaces;
using Infrastructure;
using Microsoft.Azure.Cosmos;
using Microsoft.Extensions.Options;
using Omega.Business.Base.Enums;
using RepositoryCosmosDB.Models;
using RepositoryCosmosDB.OperationErrorRepository;
using System;
using System.Threading.Tasks;

namespace OmegaPartnerAPI.CosmosDbServices
{
	public class CloseOperationInfoService : ICloseOperationInfoService
	{
		private readonly IOperationErrorRepository _closeOperationInfoRepository;
		private readonly ServiceSettings _serviceSettings;
		private readonly IPlasmaLogger _logService;

		public CloseOperationInfoService(IPlasmaLogger logService, IOperationErrorRepository closeOperationInfoRepository, IOptions<ServiceSettings> serviceSettings)
		{
			_closeOperationInfoRepository = closeOperationInfoRepository;
			_serviceSettings = serviceSettings.Value;
			_logService = logService;
		}

		public async Task<OperationErrorDocument> GetCloseOperationInfoById(string id, string partitionKey)
		{
			try
			{
				var Operation = await _closeOperationInfoRepository.Get(id, partitionKey);

				return Operation;
			}
			catch (CosmosException ex)
			{
				if (ex.StatusCode == System.Net.HttpStatusCode.NotFound)
				{
					return null;
				}
				else
				{
					_logService.WriteLog("GetCloseOperationInfoById", LogCodes.SubmitCampaignCloseOperationFeeds, errorDescription: $"Error Getting closing operation info by Id: {id}" + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
					throw;
				}
			}
			catch (Exception ex)
			{
				_logService.WriteLog("GetCloseOperationInfoById", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"Error Getting closing operation info by Id: {id}" + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
		}

		public Omega.Business.PagedResult<OperationErrorDocument> GetCloseOperationInfoList(bool solved, int pageSize, int page, out int totalCount)
		{
			try
			{
				Omega.Business.PagedResult<OperationErrorDocument> paged = new Omega.Business.PagedResult<OperationErrorDocument>();
				paged = _closeOperationInfoRepository.GetOperationErrorListByStatus(solved, page, pageSize, out totalCount);
				return paged;
			}
			catch (Exception ex)
			{
				_logService.WriteLog("ListCloseOperationInfo", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: "Error Getting all the closing operation info in Cosmos" + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
		}
	}
}
