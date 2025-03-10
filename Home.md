"ReverseProxy": {
  "Routes": {
    "bffApi": {
      "ClusterId": "apiCluster",
      "Match": {
        "Path": "bffApi/{**catch-all}"
      },
      "Transforms": [
        { "PathRemovePrefix": "/bffApi" },
        { "ResponseHeader", "Append", "Access-Control-Allow-Origin", "http://localhost:4200" },
        { "ResponseHeader", "Append", "Access-Control-Allow-Credentials", "true" }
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
}
