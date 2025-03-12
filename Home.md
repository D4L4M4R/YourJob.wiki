  "ReverseProxy": {
    "Routes": {
      "bff": {
        "ClusterId": "apiCluster",
        "Match": {
          "Path": "bff/{**catch-all}"
        },
        "Transforms": [
          {
            "PathRemovePrefix": "/bff"
          }
        ]
      }
    },
    "Clusters": {
      "apiCluster": {
        "Destinations": {
          "api": {
            "Address": "http://localhost:8190/"
          }
        }
      }
    }
  },


export const environment = {
  production: false,
  uriPartner: "http://localhost:8093/",
  uriOmega: "http://localhost:8091/",
  uriLanding: "http://localhost/LandingAPI/v0.1/",
  uriSpecialOffers: "https://localhost:44327/",
  redirectUrl : "http://localhost:4200/",
  omegaConsoleAPIUrl : "http://localhost:8090/",
  subscription : "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
  appIdUri: "3c9f8958-eb63-43ed-a4eb-a22476ac74b0",
  apiExposed : "omega_console_api",
  carmarketShopUrlBase: "https://ald-rms-retail-website-dev-we.azurewebsites.net/",
  bff: "https://localhost:44389/"
};