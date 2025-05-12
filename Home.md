public class TestableThreadSubmission : ThreadSubmissionBase
{
    public TestableThreadSubmission(ISubmissionCosmosRepository repo, IPlasmaLogger logger)
        : base(repo, logger) { }

    // Exponemos los métodos protected para probarlos
    public Task CallSaveSubmissionError(SubmissionDocument doc, string message) => SaveSubmissionError(doc, message);
    public Task CallUpdateSubmissionForceCorrect(SubmissionDocument doc, string process) => UpdateSubmissionForceCorrect(doc, process);
    public List<Error> CallProcessGenericError(string sku, string mp, StringBuilder sb, Exception ex, string proc) => ProcessGenericError(sku, mp, sb, ex, proc);
    public List<Error> CallProcessCommunicationError(string sku, string mp, CommunicationException ex, string proc, StringBuilder sb) => ProcessCommunicationError(sku, mp, ex, proc, sb);
    public List<Error> CallProcessArgumentException(string sku, string mp, StringBuilder sb, ArgumentException ex, string proc) => ProcessArgumentException(sku, mp, sb, ex, proc);
}





[Fact]
public async Task SaveSubmissionError_SetsErrorAndCallsUpdate()
{
	var doc = new SubmissionDocument();
	var sut = new TestableThreadSubmission(_submissionCosmosRepository.Object, _logService.Object);

	await sut.CallSaveSubmissionError(doc, "error msg");

	doc.Correct.Should().BeFalse();
	doc.ErrorMessage.Should().Be("error msg");
	_submissionCosmosRepository.Verify(r => r.UpdateAsync(doc), Times.Once);
}

[Fact]
public async Task UpdateSubmissionForceCorrect_CallsUpdate()
{
	var doc = new SubmissionDocument();
	var sut = new TestableThreadSubmission(_submissionCosmosRepository.Object, _logService.Object);

	await sut.CallUpdateSubmissionForceCorrect(doc, "test");

	doc.Correct.Should().BeTrue();
	_submissionCosmosRepository.Verify(r => r.UpdateAsync(doc), Times.Once);
}

[Theory]
[InlineData(true)]
[InlineData(false)]
public async Task UpdateSubmissionForceCorrect_LogsAndThrowsOnError(bool isCosmos)
{
	var doc = new SubmissionDocument();
	var ex = isCosmos ? new CosmosException("cosmos", System.Net.HttpStatusCode.InternalServerError, 0, "", 0) : new Exception("error");
	_submissionCosmosRepository.Setup(r => r.UpdateAsync(doc)).ThrowsAsync(ex);

	var sut = new TestableThreadSubmission(_submissionCosmosRepository.Object, _logService.Object);

	var act = async () => await sut.CallUpdateSubmissionForceCorrect(doc, "proc");
	await act.Should().ThrowAsync<Exception>();

	_logService.Verify(x => x.WriteLog(
		"SaveStockSubmission",
		Omega.Business.Base.Enums.LogCodes.Error,
		It.Is<string>(s => s.Contains("proc")),
		It.IsAny<string>(),
		It.IsAny<string>()), Times.Once);
}

[Fact]
public void ProcessGenericError_WithNullSku_ReturnsExpectedErrorAndLogs()
{
	var sb = new StringBuilder();
	var sut = new TestableThreadSubmission(_submissionCosmosRepository.Object, _logService.Object);
	var ex = new Exception("gen");

	var result = sut.CallProcessGenericError(null, "MK", sb, ex, "proc");

	result.Should().ContainSingle();
	sb.ToString().Should().Contain("sku null");
	_logService.Verify(l => l.WriteLog("proc", Omega.Business.Base.Enums.LogCodes.Warning, It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()));
}

[Fact]
public void ProcessGenericError_WithNegativeStock_ReturnsExpectedErrorAndLogsStock()
{
	var sb = new StringBuilder();
	var sut = new TestableThreadSubmission(_submissionCosmosRepository.Object, _logService.Object);
	var ex = new ArgumentException("newStock can't be negative");

	var result = sut.CallProcessGenericError("SKU", "MP", sb, ex, "proc");

	result.Should().ContainSingle();
	_logService.Verify(l => l.WriteLog("proc", Omega.Business.Base.Enums.LogCodes.StockControl, It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()));
}

[Fact]
public void ProcessGenericError_WithOtherException_ReturnsExpectedErrorAndLogsWarning()
{
	var sb = new StringBuilder();
	var sut = new TestableThreadSubmission(_submissionCosmosRepository.Object, _logService.Object);
	var ex = new Exception("other");

	var result = sut.CallProcessGenericError("SKU", "MP", sb, ex, "proc");

	result.Should().ContainSingle();
	_logService.Verify(l => l.WriteLog("proc", Omega.Business.Base.Enums.LogCodes.Warning, It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()));
}

[Theory]
[InlineData(System.Net.HttpStatusCode.Conflict)]
[InlineData(System.Net.HttpStatusCode.BadGateway)]
[InlineData(System.Net.HttpStatusCode.InternalServerError)]
public void ProcessCommunicationError_LogsCorrectly(HttpStatusCode code)
{
	var sb = new StringBuilder();
	var sut = new TestableThreadSubmission(_submissionCosmosRepository.Object, _logService.Object);
	var ex = new CommunicationException("fail", code);

	var result = sut.CallProcessCommunicationError("SKU", "MP", ex, "proc", sb);

	result.Should().ContainSingle();
	_logService.Verify(l => l.WriteLog("proc", Omega.Business.Base.Enums.LogCodes.Warning, It.Is<string>(s => s.Contains(code.ToString())), It.IsAny<string>(), It.IsAny<string>()));
}

[Fact]
public void ProcessArgumentException_LogsErrorAndReturnsExpected()
{
	var sb = new StringBuilder();
	var sut = new TestableThreadSubmission(_submissionCosmosRepository.Object, _logService.Object);
	var ex = new ArgumentException("bad data");

	var result = sut.CallProcessArgumentException("SKU", "MP", sb, ex, "proc");

	result.Should().ContainSingle();
	_logService.Verify(l => l.WriteLog("proc", Omega.Business.Base.Enums.LogCodes.Error, It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()));
}
