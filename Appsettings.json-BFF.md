{
  "AzureAd": {
    "Instance": "https://login.microsoftonline.com/",
    "TenantId": "757bdf2a-9fe4-43ea-b5c9-fdb554650622/",
    "ClientId": "3c9f8958-eb63-43ed-a4eb-a22476ac74b0",
    "ClientSecret": "tCV8Q~X1byflHgSIiU.zxx1xrjaIdas2NBzD0aUN",
    "CallbackPath": "/signin-oidc"
  },
  "ReverseProxy": {
    "Routes": {
      "partners": {
        "ClusterId": "partnersCluster",
        "Match": {
          "Path": "PartnersBffAPI/{**catch-all}"
        },
        "Transforms": [
          {
            "PathRemovePrefix": "/PartnersBffAPI"
          }
        ]
      },
      "omega": {
        "ClusterId": "omegaCluster",
        "Match": {
          "Path": "OmegaBffAPI/{**catch-all}"
        },
        "Transforms": [
          {
            "PathRemovePrefix": "/OmegaBffAPI"
          }
        ]
      },
      "specialOffers": {
        "ClusterId": "specialOffersCluster",
        "Match": {
          "Path": "SpecialOffersBffAPI/{**catch-all}"
        },
        "Transforms": [
          {
            "PathRemovePrefix": "/SpecialOffersBffAPI"
          }
        ]
      },
      "consoleAPI": {
        "ClusterId": "consoleAPICluster",
        "Match": {
          "Path": "ConsoleBffAPI/{**catch-all}"
        },
        "Transforms": [
          {
            "PathRemovePrefix": "/ConsoleBffAPI"
          }
        ]
      }
    },
    "Clusters": {
      "partnersCluster": {
        "Destinations": {
          "partnersAPI": {
            "Address": "http://localhost:8093/"
          }
        }
      },
      "omegaCluster": {
        "Destinations": {
          "omegaAPI": {
            "Address": "http://localhost:8091/"
          }
        }
      },
      "specialOffersCluster": {
        "Destinations": {
          "specialOffersAPI": {
            "Address": "https://localhost:44327/"
          }
        }
      },
      "consoleAPICluster": {
        "Destinations": {
          "consoleAPI": {
            "Address": "http://localhost:8090/"
          }
        }
      }
    }
  },
  "SecuritySettings": {
    "uri": "https://login.microsoftonline.com/757bdf2a-9fe4-43ea-b5c9-fdb554650622/", //"https://identityserver.com/connect/token",
    "ClientId": "3c9f8958-eb63-43ed-a4eb-a22476ac74b0", //client_id_spain -->ALDSpain_ES    OmegaConsole 
    "ClientSecret": "tCV8Q~X1byflHgSIiU.zxx1xrjaIdas2NBzD0aUN", //client_secret_spain --> OmegaConsole_secret 
    "grant_type": "client_credentials",
    "scope": "api.read"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedOrigins": [
    "http://localhost:4200"
  ],
  "AllowedHosts": "*"
}
