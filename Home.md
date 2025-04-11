Vale, me he fijado que tenía declarado 

private readonly IValidator<CampaignsErroredQueryCommand> _campaignsErroredQueryValidator;

pero no se lo pasaba en el constructor.

No sé si esto tiene que ver o no afecta para el test