this.IdentityUser

000057/feature-Vehicle-notes-by-user-and-vehicle



1. Navego a http://localhost:4200/campaigns/2b33c323-0120-481e-af02-be4b9628a06f/ES/evolution
	El breadcrumb tiene esto:
	[
		{
			"pageName": "campaignSearcher",
			"url": [
				"",
				"campaigns"
			],
			"criteria": {
				"ownerId": "ALL",
				"countryId": "",
				"marketplaceDelegationId": "",
				"category": "",
				"sold": "",
				"brandSelected": "",
				"model": "",
				"campaignStatus": "",
				"marketplaceStatus": "",
				"idsPlateNumber": "",
				"vehicleDetails": "",
				"creationRangeStart": null,
				"creationRangeEnd": null,
				"modificationRangeStart": null,
				"modificationRangeEnd": null,
				"configuration": "",
				"engineType": "",
				"color": "",
				"interiorColor": "",
				"campStockIssue": "",
				"currentStock": "",
				"currentStockOperator": "",
				"initialStock": "",
				"initialStockOperator": "",
				"financeMode": "",
				"soldWithErrors": "",
				"pageNumber": 0,
				"pageSize": 10,
				"orderBy": "",
				"orderDirection": "",
				"previousPage": "/campaigns"
			}
		}
	]
	
2. Navego a http://localhost:4200/drafts/campaignModification/2b33c323-0120-481e-af02-be4b9628a06f/metadata/globaldata/main
	El breadcrumb tiene esto:
	[
		{
			"pageName": "campaignSearcher",
			"url": [
				"",
				"campaigns"
			],
			"criteria": {
				"ownerId": "ALL",
				"countryId": "",
				"marketplaceDelegationId": "",
				"category": "",
				"sold": "",
				"brandSelected": "",
				"model": "",
				"campaignStatus": "",
				"marketplaceStatus": "",
				"idsPlateNumber": "",
				"vehicleDetails": "",
				"creationRangeStart": null,
				"creationRangeEnd": null,
				"modificationRangeStart": null,
				"modificationRangeEnd": null,
				"configuration": "",
				"engineType": "",
				"color": "",
				"interiorColor": "",
				"campStockIssue": "",
				"currentStock": "",
				"currentStockOperator": "",
				"initialStock": "",
				"initialStockOperator": "",
				"financeMode": "",
				"soldWithErrors": "",
				"pageNumber": 0,
				"pageSize": 10,
				"orderBy": "",
				"orderDirection": "",
				"previousPage": "/campaigns"
			}
		},
		{
			"pageName": "CampaignDetail",
			"url": [
				"",
				"campaigns",
				"2b33c323-0120-481e-af02-be4b9628a06f",
				"ES",
				"evolution"
			],
			"criteria": null
		}
	]
	
3. Doy a Publish Draft, que hace onGoBack y this.breadcrumbService.onNavigateTo(PageIdentifier.CampaignDetail, [path, omegaId], null, null);
	La ruta actual es http://localhost:4200/campaignModification/2b33c323-0120-481e-af02-be4b9628a06f/metadata/globaldata/main
	El breadcrumb tiene esto:
	[
		{
			"pageName": "campaignSearcher",
			"url": [
				"",
				"campaigns"
			],
			"criteria": {
				"ownerId": "ALL",
				"countryId": "",
				"marketplaceDelegationId": "",
				"category": "",
				"sold": "",
				"brandSelected": "",
				"model": "",
				"campaignStatus": "",
				"marketplaceStatus": "",
				"idsPlateNumber": "",
				"vehicleDetails": "",
				"creationRangeStart": null,
				"creationRangeEnd": null,
				"modificationRangeStart": null,
				"modificationRangeEnd": null,
				"configuration": "",
				"engineType": "",
				"color": "",
				"interiorColor": "",
				"campStockIssue": "",
				"currentStock": "",
				"currentStockOperator": "",
				"initialStock": "",
				"initialStockOperator": "",
				"financeMode": "",
				"soldWithErrors": "",
				"pageNumber": 0,
				"pageSize": 10,
				"orderBy": "",
				"orderDirection": "",
				"previousPage": "/campaigns"
			}
		},
		{
			"pageName": "CampaignDetail",
			"url": [
				"",
				"drafts",
				"campaignModification",
				"2b33c323-0120-481e-af02-be4b9628a06f",
				"metadata",
				"globaldata",
				"main"
			],
			"criteria": null
		}
	]