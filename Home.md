🔍 Configuración de YARP: Clusters => 
🔍 Configuración de YARP: Routes => 


Creo que algo no hay bien configurado en el appsettings.json:

"ReverseProxy": {
  "Routes": {
    //"bff": {
    //  "ClusterId": "apiCluster",
    //  "Match": {
    //    "Path": "bff/{**catch-all}"
    //  },
    //  "Transforms": [
    //    {
    //      "PathRemovePrefix": "/bff"
    //    }
    //  ]
    //},
    "partners": {
      "ClusterId": "partnersCluster",
      "Match": {
        "Path": "Partners/{**catch-all}"
      },
      "Transforms": [
        {
          "PathRemovePrefix": "/Partners"
        }
      ]
    },
    "omega": {
      "ClusterId": "omegaCluster",
      "Match": {
        "Path": "Omega/{**catch-all}"
      },
      "Transforms": [
        {
          "PathRemovePrefix": "/Omega"
        }
      ]
    },
    "specialOffers": {
      "ClusterId": "specialOffersCluster",
      "Match": {
        "Path": "SpecialOffers/{**catch-all}"
      },
      "Transforms": [
        {
          "PathRemovePrefix": "/SpecialOffers"
        }
      ]
    },
    "consoleAPI": {
      "ClusterId": "consoleAPICluster",
      "Match": {
        "Path": "ConsoleAPI/{**catch-all}"
      },
      "Transforms": [
        {
          "PathRemovePrefix": "/ConsoleAPI"
        }
      ]
    }
  },
  "Clusters": {
    //"apiCluster": {
    //  "Destinations": {
    //    "api": {
    //      "Address": "http://localhost:8190/"
    //    }
    //  }
    //},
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