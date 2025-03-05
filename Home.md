{
  "ReverseProxy": {
    "Routes": {
      "bffApi": {
        "ClusterId": "apiCluster",
        "Match": {
          "Path": "bffApi/{**catch-all}"
        },
        "Transforms": [
          { "PathPrefix": "/bffApi" }
        ]
      }
    },
    "Clusters": {
      "apiCluster": {
        "Destinations": {
          "api": {
            "Address": "https://api.tuempresa.com"
          }
        }
      }
    }
  },
  "ISSettings": {
    "uri": "https://identityserver.com/connect/token",
    "client_id": "tu_cliente_id",
    "client_secret": "tu_cliente_secreto",
    "grant_type": "client_credentials",
    "scope": "api.read"
  }
}
