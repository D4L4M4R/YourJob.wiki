Estoy haciendo una colección de peticiones en Postman. 
La primera petición se llama "PUT Images" y hace una petición a esta ruta:

{{basePath}}/Campaigns/{{current_campaign}}/Marketplaces/{{marketplaceId}}/Images

con este payload:

{
   "images":[
      {
         "id":null,
         "urlStorage":"http://azurite:10000/devstoreaccount1/images/3f3d5e6c-495c-4e76-bf13-4a123c7107d4/main.jpeg",
         "date":"0001-01-01T00:00:00",
         "statusImage":"SavedBlobStorage",
         "countrySource":"ES",
         "countryImageId":"2FMTK4V33LBB04305_6_1730999344227",
         "description":null,
         "view":"Other",
         "urlCountry":"https://aldshowroom.blob.ald.digital/armsgeneratedimages/2FMTK4V33LBB04305_6_nobg.jpeg",
         "tags":[
            "top"
         ],
         "index":0
      }
   ],
   "otherImages":[
      {
         "id":null,
         "urlStorage":"http://azurite:10000/devstoreaccount1/images/3f3d5e6c-495c-4e76-bf13-4a123c7107d4/otherimages1.jpeg",
         "date":"0001-01-01T00:00:00",
         "statusImage":"SavedBlobStorage",
         "countrySource":"ES",
         "countryImageId":"2FMTK4V33LBB04305_1_1730999344227",
         "description":null,
         "view":"FrontAngle",
         "urlCountry":"https://aldshowroom.blob.ald.digital/armsgeneratedimages/2FMTK4V33LBB04305_1_nobg.jpeg",
         "tags":[
            "top"
         ],
         "index":1
      },
      {
         "id":null,
         "urlStorage":"http://azurite:10000/devstoreaccount1/images/3f3d5e6c-495c-4e76-bf13-4a123c7107d4/otherimages2.jpeg",
         "date":"0001-01-01T00:00:00",
         "statusImage":"SavedBlobStorage",
         "countrySource":"ES",
         "countryImageId":"2FMTK4V33LBB04305_4_1730999344227",
         "description":null,
         "view":"FrontAngle",
         "urlCountry":"https://aldshowroom.blob.ald.digital/armsgeneratedimages/2FMTK4V33LBB04305_4_nobg.jpeg",
         "tags":[
            "top",
            "default"
         ],
         "index":2
      },
      {
         "id":null,
         "urlStorage":"http://azurite:10000/devstoreaccount1/images/3f3d5e6c-495c-4e76-bf13-4a123c7107d4/otherimages3.jpeg",
         "date":"0001-01-01T00:00:00",
         "statusImage":"SavedBlobStorage",
         "countrySource":"ES",
         "countryImageId":"2FMTK4V33LBB04305_2_1730999344227",
         "description":null,
         "view":"FullBack",
         "urlCountry":"https://aldshowroom.blob.ald.digital/armsgeneratedimages/2FMTK4V33LBB04305_2_nobg.jpeg",
         "tags":[
            "top"
         ],
         "index":3
      },
      {
         "id":null,
         "urlStorage":"http://azurite:10000/devstoreaccount1/images/3f3d5e6c-495c-4e76-bf13-4a123c7107d4/otherimages4.jpeg",
         "date":"0001-01-01T00:00:00",
         "statusImage":"SavedBlobStorage",
         "countrySource":"ES",
         "countryImageId":"2FMTK4V33LBB04305_5_1730999344227",
         "description":null,
         "view":"Other",
         "urlCountry":"https://aldshowroom.blob.ald.digital/armsgeneratedimages/2FMTK4V33LBB04305_5.jpeg",
         "tags":[
            "top"
         ],
         "index":4
      },
      {
         "id":null,
         "urlStorage":"http://azurite:10000/devstoreaccount1/images/3f3d5e6c-495c-4e76-bf13-4a123c7107d4/otherimages5.jpeg",
         "date":"0001-01-01T00:00:00",
         "statusImage":"SavedBlobStorage",
         "countrySource":"ES",
         "countryImageId":"2FMTK4V33LBB04305_3_1730999344227",
         "description":null,
         "view":"FullBack",
         "urlCountry":"https://aldshowroom.blob.ald.digital/armsgeneratedimages/2FMTK4V33LBB04305_3_nobg.jpeg",
         "tags":[
            "top"
         ],
         "index":5
      },
      {
         "id":null,
         "urlStorage":"http://azurite:10000/devstoreaccount1/images/3f3d5e6c-495c-4e76-bf13-4a123c7107d4/otherimages6.jpeg",
         "date":"0001-01-01T00:00:00",
         "statusImage":"SavedBlobStorage",
         "countrySource":"ES",
         "countryImageId":"2FMTK4V33LBB04305_7_1730999344227",
         "description":null,
         "view":"FrontSeats",
         "urlCountry":"https://aldshowroom.blob.ald.digital/armsgeneratedimages/2FMTK4V33LBB04305_7.jpeg",
         "tags":[
            "bottom"
         ],
         "index":6
      },
      {
         "id":null,
         "urlStorage":"http://azurite:10000/devstoreaccount1/images/3f3d5e6c-495c-4e76-bf13-4a123c7107d4/otherimages7.jpeg",
         "date":"0001-01-01T00:00:00",
         "statusImage":"SavedBlobStorage",
         "countrySource":"ES",
         "countryImageId":"2FMTK4V33LBB04305_8_1730999344227",
         "description":null,
         "view":"RearSeats",
         "urlCountry":"https://aldshowroom.blob.ald.digital/armsgeneratedimages/2FMTK4V33LBB04305_8.jpeg",
         "tags":[
            "bottom"
         ],
         "index":7
      },
      {
         "id":null,
         "urlStorage":"http://azurite:10000/devstoreaccount1/images/3f3d5e6c-495c-4e76-bf13-4a123c7107d4/otherimages8.jpeg",
         "date":"0001-01-01T00:00:00",
         "statusImage":"SavedBlobStorage",
         "countrySource":"ES",
         "countryImageId":"2FMTK4V33LBB04305_9_1730999344227",
         "description":null,
         "view":"BootOpen",
         "urlCountry":"https://aldshowroom.blob.ald.digital/armsgeneratedimages/2FMTK4V33LBB04305_9_nobg.jpeg",
         "tags":[
            "bottom"
         ],
         "index":8
      },
      {
         "id":null,
         "urlStorage":"http://azurite:10000/devstoreaccount1/images/3f3d5e6c-495c-4e76-bf13-4a123c7107d4/otherimages9.jpeg",
         "date":"0001-01-01T00:00:00",
         "statusImage":"SavedBlobStorage",
         "countrySource":"ES",
         "countryImageId":"2FMTK4V33LBB04305_10_1730999344227",
         "description":null,
         "view":"DashboardPhoto",
         "urlCountry":"https://aldshowroom.blob.ald.digital/armsgeneratedimages/2FMTK4V33LBB04305_10_nobg.jpeg",
         "tags":[
            "bottom"
         ],
         "index":9
      }
   ]
}

Dos peticiones más tarde se ejecuta una con nombre "Get Campaign" a esta ruta:

{{basePath}}/campaigns/{{current_campaign}}

cuya respuesta tiene el siguiente formato:


{
    "id": "834cf45e-fbed-40cd-8a91-ef30255fd92d",
    "campaignStatus": "Published",
    "campaignGroupId": "11767",
    "campaignParentId": "07834c0f-9d67-4a22-b994-5700275563d4",
    "creationDate": "2024-11-13T11:17:53.0000000Z",
    "publicationDate": null,
    "modificationDate": "2024-11-29T10:50:31.0000000Z",
    "errorDetail": null,
    "campaignMarketplaces": [
        {
            "marketplaceId": "LDA",
            "status": "Published",
            "publicationDate": null,
            "cancelDate": null,
            "errorDetail": null,
            "externalId": null,
            "pricings": [],
            "salePrices": [],
            "loanPrices": [],
            "images": [
                {
                    "id": "fe8c3259-edb8-436c-9edc-292cbe21c455",
                    "urlStorage": "http://azurite:10000/devstoreaccount1/images/834cf45e-fbed-40cd-8a91-ef30255fd92d/main0.jpeg",
                    "date": "2025-02-06T10:39:38.2603939Z",
                    "statusImage": "SavedBlobStorage",
                    "countrySource": null,
                    "index": null,
                    "countryImageId": "2FMTK4V33LBB04305_6_1730999344227",
                    "description": null,
                    "view": "Other",
                    "urlCountry": "https://aldshowroom.blob.ald.digital/armsgeneratedimages/2FMTK4V33LBB04305_6_nobg.jpeg",
                    "tags": [
                        "top"
                    ]
                },
                {
                    "id": "56b88c6f-7a43-48e4-a56d-8f3e228c1734",
                    "urlStorage": "http://azurite:10000/devstoreaccount1/images/834cf45e-fbed-40cd-8a91-ef30255fd92d/otherImage0.jpeg",
                    "date": "2025-02-06T10:39:47.5586543Z",
                    "statusImage": "SavedBlobStorage",
                    "countrySource": null,
                    "index": null,
                    "countryImageId": "2FMTK4V33LBB04305_1_1730999344227",
                    "description": null,
                    "view": "FrontAngle",
                    "urlCountry": "https://aldshowroom.blob.ald.digital/armsgeneratedimages/2FMTK4V33LBB04305_1_nobg.jpeg",
                    "tags": [
                        "top"
                    ]
                },
                {
                    "id": "02609841-68e3-47dd-b168-8b7d05853f8c",
                    "urlStorage": "http://azurite:10000/devstoreaccount1/images/834cf45e-fbed-40cd-8a91-ef30255fd92d/otherImage1.jpeg",
                    "date": "2025-02-06T10:39:54.100684Z",
                    "statusImage": "SavedBlobStorage",
                    "countrySource": null,
                    "index": null,
                    "countryImageId": "2FMTK4V33LBB04305_4_1730999344227",
                    "description": null,
                    "view": "FrontAngle",
                    "urlCountry": "https://aldshowroom.blob.ald.digital/armsgeneratedimages/2FMTK4V33LBB04305_4_nobg.jpeg",
                    "tags": [
                        "top",
                        "default"
                    ]
                },
                {
                    "id": "8a550361-c1ee-447d-920b-e6e067f2fbbc",
                    "urlStorage": "http://azurite:10000/devstoreaccount1/images/834cf45e-fbed-40cd-8a91-ef30255fd92d/otherImage2.jpeg",
                    "date": "2025-02-06T10:39:59.0646095Z",
                    "statusImage": "SavedBlobStorage",
                    "countrySource": null,
                    "index": null,
                    "countryImageId": "2FMTK4V33LBB04305_2_1730999344227",
                    "description": null,
                    "view": "FullBack",
                    "urlCountry": "https://aldshowroom.blob.ald.digital/armsgeneratedimages/2FMTK4V33LBB04305_2_nobg.jpeg",
                    "tags": [
                        "top"
                    ]
                },
                {
                    "id": "1106e11a-ffea-451d-8627-2d7436659843",
                    "urlStorage": "http://azurite:10000/devstoreaccount1/images/834cf45e-fbed-40cd-8a91-ef30255fd92d/otherImage3.jpeg",
                    "date": "2025-02-06T10:40:02.4043218Z",
                    "statusImage": "SavedBlobStorage",
                    "countrySource": null,
                    "index": null,
                    "countryImageId": "2FMTK4V33LBB04305_5_1730999344227",
                    "description": null,
                    "view": "Other",
                    "urlCountry": "https://aldshowroom.blob.ald.digital/armsgeneratedimages/2FMTK4V33LBB04305_5.jpeg",
                    "tags": [
                        "top"
                    ]
                },
                {
                    "id": "7a9a6f1a-93f9-4bca-9c9e-9364936ebfe7",
                    "urlStorage": "http://azurite:10000/devstoreaccount1/images/834cf45e-fbed-40cd-8a91-ef30255fd92d/otherImage4.jpeg",
                    "date": "2025-02-06T10:40:13.1769733Z",
                    "statusImage": "SavedBlobStorage",
                    "countrySource": null,
                    "index": null,
                    "countryImageId": "2FMTK4V33LBB04305_3_1730999344227",
                    "description": null,
                    "view": "FullBack",
                    "urlCountry": "https://aldshowroom.blob.ald.digital/armsgeneratedimages/2FMTK4V33LBB04305_3_nobg.jpeg",
                    "tags": [
                        "top"
                    ]
                },
                {
                    "id": "e39b6788-4179-4205-bc3e-4228371a359c",
                    "urlStorage": "http://azurite:10000/devstoreaccount1/images/834cf45e-fbed-40cd-8a91-ef30255fd92d/otherImage5.jpeg",
                    "date": "2025-02-06T10:40:19.6905296Z",
                    "statusImage": "SavedBlobStorage",
                    "countrySource": null,
                    "index": null,
                    "countryImageId": "2FMTK4V33LBB04305_7_1730999344227",
                    "description": null,
                    "view": "FrontSeats",
                    "urlCountry": "https://aldshowroom.blob.ald.digital/armsgeneratedimages/2FMTK4V33LBB04305_7.jpeg",
                    "tags": [
                        "bottom"
                    ]
                },
                {
                    "id": "bea6b48e-bf29-4b09-9165-04879e8843d9",
                    "urlStorage": "http://azurite:10000/devstoreaccount1/images/834cf45e-fbed-40cd-8a91-ef30255fd92d/otherImage6.jpeg",
                    "date": "2025-02-06T10:40:30.8886393Z",
                    "statusImage": "SavedBlobStorage",
                    "countrySource": null,
                    "index": null,
                    "countryImageId": "2FMTK4V33LBB04305_8_1730999344227",
                    "description": null,
                    "view": "RearSeats",
                    "urlCountry": "https://aldshowroom.blob.ald.digital/armsgeneratedimages/2FMTK4V33LBB04305_8.jpeg",
                    "tags": [
                        "bottom"
                    ]
                },
                {
                    "id": "569603d1-07d6-45d4-96e1-cb611a1073c4",
                    "urlStorage": "http://azurite:10000/devstoreaccount1/images/834cf45e-fbed-40cd-8a91-ef30255fd92d/otherImage7.jpeg",
                    "date": "2025-02-06T10:40:36.2072332Z",
                    "statusImage": "SavedBlobStorage",
                    "countrySource": null,
                    "index": null,
                    "countryImageId": "2FMTK4V33LBB04305_9_1730999344227",
                    "description": null,
                    "view": "BootOpen",
                    "urlCountry": "https://aldshowroom.blob.ald.digital/armsgeneratedimages/2FMTK4V33LBB04305_9_nobg.jpeg",
                    "tags": [
                        "bottom"
                    ]
                },
                {
                    "id": "0c41a573-924d-44a2-9c85-9dcdb9e6bbb9",
                    "urlStorage": "http://azurite:10000/devstoreaccount1/images/834cf45e-fbed-40cd-8a91-ef30255fd92d/otherImage8.jpeg",
                    "date": "2025-02-06T10:40:40.0179353Z",
                    "statusImage": "SavedBlobStorage",
                    "countrySource": null,
                    "index": null,
                    "countryImageId": "2FMTK4V33LBB04305_10_1730999344227",
                    "description": null,
                    "view": "DashboardPhoto",
                    "urlCountry": "https://aldshowroom.blob.ald.digital/armsgeneratedimages/2FMTK4V33LBB04305_10_nobg.jpeg",
                    "tags": [
                        "bottom"
                    ]
                }
            ],
            "availableFinanceModes": []
        }
    ],
    "sold": false,
    "i18NItems": [
        {
            "type": "Car",
            "car": {
                "multimediaFunctionality": null,
                "images": [
                    {
                        "id": "908f6d88-9705-4237-9129-0cb2363bc212",
                        "urlStorage": "http://azurite:10000/devstoreaccount1/images/834cf45e-fbed-40cd-8a91-ef30255fd92d/main.jpeg",
                        "date": "2024-11-13T10:17:53.3919495+00:00",
                        "statusImage": "SavedBlobStorage",
                        "countrySource": "ES",
                        "index": null,
                        "countryImageId": "1",
                        "description": null,
                        "view": "FullBack",
                        "urlCountry": "https://staticcdn.ald-automotive.es/vim/6a67dcaf873646728409962c5e3985be.JPG",
                        "tags": []
                    }
                ],
                "otherImages": [],
                "vehicleSKU": {
                    "vehicleId": "344324",
                    "vin": "YV1FS848BE2316209",
                    "plateNumber": "99840HHH"
                },
                "acceleration": 99.0,
                "accelerationUnitOfMeasure": "0 to 100 kmh",
                "bodyStyle": "Sedán",
                "brand": "MINI",
                "bulletPoints": [
                    "Motor 1.6 D2 Momentum Auto, Diesel, Cambio de marchas manual, Tracción delantera",
                    "Panel Instrumentos Digital, Pintura metalizada especial, Sensus Connect Alto Rendimiento, Sensus Navigation, Sistema de ventilación, Controles digitales, Filtro de pólen, Filtro de carbón activo, Control climatizacion en conductor/acompañante, Control climatización digital, Aire acondicionado, 2 zonas de climatización, Tipo de control del climatizador auto, Apertura remota maletero, funcionamiento control remoto, Control de crucero, luces de cortesia delante, luces de cortesia trasero, Luz malet",
                    "Este servicio de renting a particulares te permite alquilar de forma personalizada y a largo plazo un vehículo con todos los servicios asociados a su uso: Mantenimiento, Sustitución de neumáticos, Política de devoluciones de 30 días, Asistencia en carretera 24/7, Entrega a domicilio, Tramitación de sanciones, Póliza de seguro a terceros y Margen de exceso del kilometraje contratado. NO está incluido el combustible ni el pago de peajes.",
                    "La tarifa mensual mostrada corresponde con un contrato de 12 meses de duración y 10000 kilómetros anuales. En caso de exceso de kilómetros recorridos al final del contrato, tienes un 10% gratuito y el resto de kilómetros excedidos tienen un coste de 0.0799€/Km. Por ejemplo, para este contrato si realizas 2000 kms adicionales, los primeros 1000 kms son gratuitos y deberás pagar un ajuste final total de 79.9 € por los 1.000kms adicionales. Los importes incluyen IVA.",
                    "Requisitos: tener 21 años y permiso de conducir válido con 2 años de antigüedad. Para completar el proceso se hará una verificación de crédito e identidad y se firmará digitalmente el contrato con ALD. Después de realizar tu pedido en CSV, ALD te enviará un correo con el enlace para poder completar el proceso. Tendrás 5 días naturales para finalizarlo. Solo si firmas se te cobrará el precio que se muestra en CSV, que cubre el primer mes. En caso de no firmarlo no se hará ningún cargo."
                ],
                "colorName": "Negro",
                "colorMap": "Negro",
                "configuration": "30182CONFIGURATION",
                "cO2Emission": 107.0,
                "cO2EmissionUnitOfMeasure": "Grams per kilometer",
                "driveSystem": "Tracción delantera",
                "engineDisplacement": 1560.0,
                "engineDisplacementUnitOfMeasure": "Cubic centimeters",
                "engineType": "1.6 D2 Momentum Auto",
                "environmentalDescription": "E5",
                "fuelCapacity": 68.0,
                "fuelCapacityUnitOfMeasure": "Liters",
                "fuelEconomyCity": 4.7,
                "fuelEconomyCityUnitOfMeasure": "Liters per 100 kilometers",
                "fuelEconomyHighway": 3.7,
                "fuelEconomyHighwayUnitOfMeasure": "Liters per 100 kilometers",
                "fuelEconomyCombined": 4.1,
                "fuelEconomyCombinedUnitOfMeasure": "Liters per 100 kilometers",
                "fuelType": "Diesel",
                "genericKeywords": [
                    "coche"
                ],
                "includedFeature": "Apertura remota maletero, funcionamiento control remoto ,Control de crucero ,luces de cortesia delante, luces de cortesia trasero ,Luz maletero ,Espejo de cortesía para ",
                "indications": null,
                "insuranceGroup": "ALD GROUP",
                "interiorColor": "Gris",
                "interiorColorName": "Gris",
                "itemDimensionsUnitOfMeasure": "MM",
                "itemWeightUnitOfMeasure": "KG",
                "itemHeight": 1484.0,
                "itemLength": 0.0,
                "itemWidth": 4635.0,
                "itemWeight": 2040.0,
                "maximumCompatibleNumberSeats": 5,
                "maximumHorsepower": 115.0,
                "maximumHorsepowerUnitOfMeasure": "CV",
                "maximumOperatingDistance": 0.0,
                "maximumOutputPower": "85",
                "maximumSpeed": 190.0,
                "maximumSpeedUnitOfMeasure": "KPH",
                "model": "S60",
                "modelName": "OMEGATEST",
                "modelYearRange": "2014",
                "numberOfDoors": 4,
                "paymentSchedule": "",
                "seatMaterial": "C",
                "specialFeatures": null,
                "storageVolume": 1.0,
                "storageVolumeUnitOfMeasure": "Liters",
                "tireType": "215/50/17",
                "transmissionType": "Cambio de marchas manual",
                "wheels": "whels",
                "wheelMaterial": "",
                "wheelBase": null,
                "wheelBaseUnitOfMeasure": null,
                "year": 2014,
                "partNumber": null,
                "productTaxCode": null,
                "euEnergyLabelEfficiencyClass": "A",
                "customAttributes": [
                    {
                        "key": "DamageAssessment",
                        "value": "http://staticcdn.ald-automotive.es/vim/60b6f00f92d74a6dbd0fd0515f569c8d.JPG"
                    },
                    {
                        "key": "HasAbs",
                        "value": "true"
                    },
                    {
                        "key": "AirbagCount",
                        "value": "5"
                    }
                ],
                "options": [
                    {
                        "category": null,
                        "isAffectingPrice": false,
                        "isStandardEquipment": true,
                        "name": "Panel Instrumentos Digital",
                        "parentUniqueId": null,
                        "uniqueId": null
                    },
                    {
                        "category": null,
                        "isAffectingPrice": false,
                        "isStandardEquipment": true,
                        "name": " Pintura metalizada especial",
                        "parentUniqueId": null,
                        "uniqueId": null
                    },
                    {
                        "category": null,
                        "isAffectingPrice": false,
                        "isStandardEquipment": true,
                        "name": " Sensus Connect Alto Rendimiento",
                        "parentUniqueId": null,
                        "uniqueId": null
                    },
                    {
                        "category": null,
                        "isAffectingPrice": false,
                        "isStandardEquipment": true,
                        "name": " Sensus Navigation",
                        "parentUniqueId": null,
                        "uniqueId": null
                    }
                ],
                "cylinderCount": null,
                "torqueValue": null,
                "torqueUnit": null,
                "maxTorqueRpm": null,
                "gearCount": null,
                "grossCombinationMass": null,
                "grossVehicleMass": null,
                "serviceHistory": null,
                "batteryInformation": null,
                "conditionMaintenanceInfo": {
                    "maintenanceInfo": [
                        {
                            "dateIn": "2018-01-17T00:00:00",
                            "dateOut": "2018-01-17T00:00:00",
                            "supplier": "IBERICAR",
                            "operationList": [
                                "Coste Gestión Autorización",
                                "Revisión periódica",
                                "Sustituir aceite",
                                "Cambio de neumáticos: Delanteros y Trasero"
                            ],
                            "mileage": 125552,
                            "mileageUnitOfMeasure": "km"
                        },
                        {
                            "dateIn": "2019-01-17T00:00:00",
                            "dateOut": "2019-01-17T00:00:00",
                            "supplier": "IBERICAR2",
                            "operationList": [
                                "Coste Gestión Autorización 2",
                                "Revisión periódica 2",
                                "Sustituir aceite 2",
                                "Cambio de neumáticos: Delanteros y Trasero 2"
                            ],
                            "mileage": 135552,
                            "mileageUnitOfMeasure": "km"
                        }
                    ]
                },
                "taxHorsepower": null,
                "taxHorsepowerUnitOfMeasure": null
            },
            "bike": null,
            "locale": "es-ES",
            "services": [],
            "legalNotice": "El precio pagado en CSV por los clientes cubrirá la tarifa de renting del primer mes y se cobrará solo si el contrato de renting es firmado. Se aplica la política de devolución de 30 días y se reembolsará la totalidad del pago si: se han recorrido menos de 50 km recorridos desde la entrega y el vehículo no tiene daños.",
            "description": "Motor 1.6 D2 Momentum Auto, Diesel, Cambio de marchas manual, Tracción delantera",
            "title": "VOLVO S60 1.6 D2 Momentum Auto  10000/12",
            "conditionNote": null,
            "financialInfo": null
        }
    ],
    "campaignId": "bda390af-006c-428a-af29-e7d36209c3be",
    "asin": null,
    "countrySource": "ES",
    "actualStock": 10,
    "actualCountryStock": 10,
    "launchDate": "2020-05-04T00:00:00.0000000Z",
    "dueDate": "2025-08-04T00:00:00.0000000Z",
    "marketplaceId": "LDA",
    "secondaryMarketplaces": [],
    "pricings": [
        {
            "annualMileageUnit": "KM",
            "yearKms": 15000,
            "termInMonths": 12,
            "monthFee": 199.0,
            "monthFeeExcludingTaxes": 199.0,
            "debitInterest": "5.00",
            "effectiveInterest": "1.99",
            "totalAmountToBePaid": "2388",
            "excessMileageRate": "0.0799",
            "underMileageRate": "0.0532",
            "serviceRates": [],
            "pricingId": "123457",
            "downPayment": 0.0
        },
        {
            "annualMileageUnit": "kms",
            "yearKms": 5000,
            "termInMonths": 12,
            "monthFee": 123.0,
            "monthFeeExcludingTaxes": 123.0,
            "debitInterest": null,
            "effectiveInterest": null,
            "totalAmountToBePaid": "1326",
            "excessMileageRate": null,
            "underMileageRate": null,
            "serviceRates": [],
            "pricingId": "654654456",
            "downPayment": 150.0
        }
    ],
    "salePrices": [
        {
            "pricingId": "sp-30025415",
            "price": 4594.0,
            "priceExcludingTaxes": 44.0
        }
    ],
    "loanPrices": [
        {
            "termInMonths": 12,
            "monthFee": 150.0,
            "monthFeeExcludingTaxes": 150.0,
            "debitInterest": "120",
            "effectiveInterest": "120",
            "totalAmountToBePaid": "1680",
            "serviceRates": null,
            "pricingId": "123456",
            "downPayment": 120.0
        },
        {
            "termInMonths": 12,
            "monthFee": 150.0,
            "monthFeeExcludingTaxes": 150.0,
            "debitInterest": "120",
            "effectiveInterest": "120",
            "totalAmountToBePaid": "1680",
            "serviceRates": null,
            "pricingId": "123789",
            "downPayment": 120.0
        }
    ],
    "initialStock": 10,
    "defaultPricingId": "sp-30025415",
    "draft": false,
    "location": "94316",
    "partnerBrand": null,
    "partnerLogo": null,
    "currency": "EUR",
    "vat": 0.0,
    "firstRegistrationDate": "2014-05-19T00:00:00.0000000Z",
    "mileage": 9846,
    "mileageUnitOfMeasure": "KM",
    "previousOwnerCount": null,
    "yearFirstRegistration": null,
    "conditionType": "Used",
    "subconditionType": "Like new",
    "category": null,
    "warrantyDuration": null,
    "warrantyDurationUnitOfMeasure": null
}


Cómo puedo comprobar en el javascript del Post-response de la petición "Get Campaign" compruebe que en campaignMarketplaces.Images estén las imágenes que envié en el payload de la primera petición "PUT Images"?