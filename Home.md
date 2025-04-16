
En:

var cgcd = cgcdMock.Object;

Me da este error:

System.ArgumentException: 'Can not instantiate proxy of class: Ald.Omega.Dispatcher.Domain.CampaignGroupCountryDelegationSQL.
Could not find a parameterless constructor. (Parameter 'constructorArguments')'

MissingMethodException: Constructor on type 'Castle.Proxies.CampaignGroupCountryDelegationSQLProxy' not found.

Además he tenido que comentar la línea:

requestMock.SetupGet(x => x.Id).Returns(requestId);

porque me daba este error:

System.NotSupportedException: 'Unsupported expression: x => x.Id
Non-overridable members (here: BaseEntitySQL.get_Id) may not be used in setup / verification expressions.'