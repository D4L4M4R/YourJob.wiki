### 4.3.3 Metadata


:::mermaid
sequenceDiagram
    Note over DE,Omega: MarketplaceID AUT

    participant DE
    participant Omega
    participant autoscout24   
    participant CMS
    
    DE->>+Omega: Update Campaign
    Omega-->>-DE: OK
   
    Note over Omega,autoscout24: Campaign sent async.
   
    Omega->>+autoscout24: Get listing
    autoscout24-->>-Omega : OK

    Omega->>+CMS: Update campaign  
    CMS-->>-Omega : OK

    Omega->>DE: Send SB message AUT publication result 
    Omega->>DE: Send SB message CMS publication result 

:::