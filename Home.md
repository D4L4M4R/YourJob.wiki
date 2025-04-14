He pedido ayuda a mi jefe y me dice esto:

Como tienes que tirar de los request
Request join Campaign.Include(p=>p.CampaignGroup).ThenInclude(p=>p.CampaignGroupCountryDelegation.Where(cg=>cg.MarketplaceDelegation.MarketplaceId)=="MarketplaceId")
where campaign.Id in ("CampaignId","Cid2")
 
Con eso tendrías cruzados los request con el campaign y de esos campaign el countrydelegation que corresponde al marketplace que necesitas
 
En teoría te manda los campaignId
 
Dentro de ellos ya luego tienes acceso a CGCD.PublicastionStatus y SoldWIthError
 
Hay muchas maneras de plantear eso...
El request.Include(p=>p.CountryDelegation.MarketplaceDelegation) también para filtrar por marketplaceId
 