// Añadir el CountryDelegation correctamente vinculado al Owner
var owner = context.Owners.Single();
var delegation = new CountryDelegationSQL(owner, new MarketplaceDelegationSQL("AMZ", "url", "AMZ", "-"));
context.CountryDelegations.Add(delegation);
context.SaveChanges();

// Asignarlo al CampaignGroup
var cg = context.CampaignGroup.First(x => x.Id == 1);
cg.AddCountryDelegation(delegation, null, null);
context.CampaignGroup.Update(cg);
context.SaveChanges();
