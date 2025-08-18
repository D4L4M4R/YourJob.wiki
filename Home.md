Teniendo en cuenta este trozo de documentación:

[Upload standard images](https://listing-creation.api.autoscout24.com/docs#/examples?id=upload-standard-images)
Assuming your listing images are stored in files named front.jpg and rear.jpg, you can pre-upload them using the following:

curl \
    -u "$AS24_USER:$AS24_PASSWORD" \
    "https://listing-creation.api.autoscout24.com/customers/$CUSTOMER_ID/images" \
    -H "Content-Type:image/jpeg" \
    -X POST  \
    --data-binary @front.jpg

curl \
    -u "$AS24_USER:$AS24_PASSWORD" \
    "https://listing-creation.api.autoscout24.com/customers/$CUSTOMER_ID/images" \
    -H "Content-Type:image/jpeg" \
    -X POST \
    --data-binary @rear.jpg
Copy to clipboardErrorCopied
The response will give you back image ids, which you can use to update the listing as seen in the example below. We will assume you get back image ids 1797aae6-c962-4522-81cb-a9c3f9761129 and c3a1fae4-4177-4f4a-af63-c7bdaa95f8ed

[Update a listing](https://listing-creation.api.autoscout24.com/docs#/examples?id=update-a-listing)
In this example we update the listing by changing a few attributes. We also attach the images we pre-uploaded in in the previous example by updating the images attribute. And last but not least, we publish the listing by updating it with an appropriate publication attribute.

Assuming the previous file named listing-payload.json is modified to have the following content:

Car
{
  "additionalFuelTypes": [
    2,
    3
  ],
  "availability": {
    "availabilityType": 1
  },
  "belgianCarpassMileageUrl": "https://public.car-pass.be/vhr/2a0f0719-1b7a-4e42-84e1-c5c746ab1c39",
  "bodyColor": 2,
  "bodyColorName": "British Racing Green",
  "bodyType": 1,
  "co2Emissions": 23,
  "consumption": {
    "combined": 6.3
  },
  "countryVersion": "AT",
  "crossReferenceId": "DATX_002",
  "cylinderCapacity": 1998,
  "cylinderCount": 4,
  "description": "This car is **great**. \\ It has the following features: \\ * Low price \\ * Great interior",
  "doorCount": 5,
  "drivetrain": "R",
  "efficiencyClass": 2,
  "emptyWeight": 89999999,
  "equipment": [
    1,
    2
  ],
  "euEmissionStandard": "1",
  "firstRegistrationDate": "2015-01",
  "fuelCategory": "B",
  "gearCount": 6,
  "germanEmissionsSticker": 1,
  "hasFullServiceHistory": false,
  "hasParticleFilter": true,
  "hsn": "0583",
  "includedServices": [ 2 ],
  "condition": {
    "hadAccident": false
  },
  "isMetallic": true,
  "isNonSmoking": true,
  "lastCamBeltServiceDate": "2016-01",
  "lastTechnicalServiceDate": "2016-06",
  "leasingOffers": {
    "offers": [
      {
        "referenceOfferId": "10",
        "contractType": "KilometerLeasing",
        "targetGroup": "Both",
        "grossListPrice": 139999.95,
        "isTradeInPossible": true,
        "downPayment": 10000.00,
        "finalInstallment": 9000.00,
        "negotiable": false,
        "conditions": "Begrenztes Angebot, nur bis 31.02.2020.",
        "hasTransferCostsIncluded": true,
        "transferCosts": 100.00,
        "hasRegistrationCostsIncluded": false,
        "registrationCosts": 99.00,
        "leaseTotalAmount": 77005.60,
        "netLoanAmount": 35956.34,
        "borrowingRate": 95.00,
        "borrowingRateType": "Combined",
        "effectiveInterestRate": 80.00,
        "bank": "Volkswagen Bank AG, Römerstr. 145, 04109 Leipzig",
        "refundForLessDistance": 4.65,
        "additionalDistanceCost": 12.65,
        "dieselEnvironmentalBonus": false,
        "duration": 48,
        "includedMileage": 15,
        "grossMonthlyRate": 1395.95,
        "netMonthlyRate": 1095.95
      }
    ]
  },
  "licencePlate": "M-2411-DC",
  "make": 13,
  "mileage": 75000,
  "model": 1641,
  "nextInspectionDate": "2024-01",
  "offerReferenceId": "A12453",
  "offerType": "U",
  "power": 110,
  "previousOwnerCount": 1,
  "prices": {
    "public": {
      "price": 16500,
      "currency": "EUR",
      "isNegotiable": false,
      "isTaxDeductible": true
    },
    "dealer": {
      "price": 16500,
      "currency": "EUR"
    }
  },
  "primaryFuelType": 1,
  "seatCount": 5,
  "transmission": "M",
  "tsn": "936",
  "upholsteryType": "AL",
  "vehicleType": "C",
  "vin": "AB023475861123745",
  "warranty": 12,
  "youtubeVideoUrl": "https://www.youtube.com/watch?v=wnKJnWRa_Ks",
  "images": [{"id": "1797aae6-c962-4522-81cb-a9c3f9761129"}, {"id":"c3a1fae4-4177-4f4a-af63-c7bdaa95f8ed"}],
  "publication": {
    "status": "Active",
    "channels": [ {"id": "AS24" } ]
  }
}
Copy to clipboardErrorCopied
Motorbike
Light Commercial Vehicle
Caravan
Trailer
The previous listing can be updated using the following command:

curl \
   -u "$AS24_USER:$AS24_PASSWORD" \
   "https://listing-creation.api.autoscout24.com/customers/$CUSTOMER_ID/listings/$LISTING_ID" \
   -H "Content-Type: application/json" \
   -X PUT \
   --data @listing-payload.json


Necesito completar esta función para que me devuelva para cada Uri, el Id devuelto por la llamada a la API:

public async Task<Dictionary<Uri, Guid>> SendImages(HttpClient client, string campaignId, string sellerId, string adId, string baseUrl, IEnumerable<Uri> imageUris)
{
    Dictionary<Uri, Guid> imagesIds = new Dictionary<Uri, Guid>();


    if (imageUris?.Count() == 0)
    {
        return null;
    }
    ArgumentNullException.ThrowIfNull(client);

    if (string.IsNullOrWhiteSpace(campaignId))
    {
        throw new ArgumentException($"'{nameof(campaignId)}' cannot be null or whitespace.", nameof(campaignId));
    }

    if (string.IsNullOrWhiteSpace(sellerId))
    {
        throw new ArgumentException($"'{nameof(sellerId)}' cannot be null or whitespace.", nameof(sellerId));
    }
    client.DefaultRequestHeaders.Add("X-Mobile-Insertion-Request-Id", campaignId);

    using var provider = new ImagesProvider();
    var data = provider.ConvertUrisToStream(imageUris);

    await foreach (var d in data)
    {
        var imageContent = new MultipartFormDataContent();
        var streamContent = new StreamContent(d.data);
        streamContent.Headers.ContentType = new MediaTypeHeaderValue("image/jpeg");
        imageContent.Add(streamContent, "file", d.fileName);

        var requestUri = baseUrl;
        if (requestUri.Contains("{0}") && requestUri.Contains("{1}"))
        {
            requestUri = string.Format(requestUri, sellerId, adId);
        }

        //https://services.mobile.de/seller-api/sellers/{0}/ads/{1}/images

        var imageResponse = await client.PostAsync(requestUri, imageContent);
        if (!imageResponse.IsSuccessStatusCode)
        {
            imagesIds.Add(d.fileName, )
        }
    }

    return imagesIds;
}

Me puedes ayudar?