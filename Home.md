En:
mockRepo.Setup(x => x.GetCampaignGroupCountryDelegationSQLFromDatabase(It.IsAny<SQLContext>(), 1, 2))
        .Returns(cgcdMock.Object);

Este error:
System.ArgumentException: 'Can not instantiate proxy of class: Ald.Omega.Dispatcher.Domain.CampaignGroupCountryDelegationSQL.
Could not find a parameterless constructor. (Parameter 'constructorArguments')'
