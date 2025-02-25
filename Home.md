campaignMarketplacesDetails.forEach(detail => {
            // Comprobar si ya existe una configuración para este marketplace
            const existingConfig = this.marketplacesPricesConfig.find(cfg => cfg.marketplaceId === detail.marketplaceId);
            
            if (!existingConfig) {
                // Sólo crear una nueva configuración si no existe
                this.marketplacesPricesConfig.push(
                    new CampaignMarketplaceDetailConfig(detail, withLeaseGlobal, withLoanGlobal, withCashGlobal)
                );
            }
        });

        // Emitir los cambios sólo si se ha añadido una nueva configuración
        this.marketplacesPricesConfigSubject.next(this.marketplacesPricesConfig);