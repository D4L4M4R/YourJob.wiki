_logService.Verify(x => x.WriteLog(
    "",
    LogCodes.Error,
    It.IsAny<string>(), // errorDescription
    It.IsAny<string>(), // exceptionMessage
    It.Is<string>(msg => msg.Contains("TenantNotConfiguratedException")) // <- Aquí es donde aparece realmente
), Times.Once);
