describe('Theory lease tests', () => {
        let detail: CampaignMarketplaceDetail = {
            marketplaceId: 'mk-1',
            availableFinanceModes: [],
            pricings: [],
            loanPrices: [],
            salePrices: [],
            status: undefined,
            publicationDate: undefined,
            cancelDate: undefined,
            errorDetail: undefined,
            externalId: undefined
        };
        const leasePricing = { termInMonths: 24, monthFee: 300, pricingId: '123456' } as PricingDetail;
        const leaseTestCases = [
            {
                availableFinanceModes: [],
                pricings: [],
                withLeaseGlobal: false,
                leaseGlobalInfoCheckedExpected: false,
                pricingsExpected: undefined,
                should: "should have leaseGlobalInfoChecked=false and return NO pricings when availableFinanceModes has not 'lease' and the pricings is empty"
            },
            {
                availableFinanceModes: ['lease'],
                pricings: [leasePricing],
                withLeaseGlobal: true,
                leaseGlobalInfoCheckedExpected: false,
                pricingsExpected: [leasePricing],
                should: "should have leaseGlobalInfoChecked=false and return pricings when availableFinanceModes has 'lease' and there are pricings (no matter withLeaseGlobal)"
            },
            {
                availableFinanceModes: ['lease'],
                pricings: [leasePricing],
                withLeaseGlobal: false,
                leaseGlobalInfoCheckedExpected: false,
                pricingsExpected: [leasePricing],
                should: "should have leaseGlobalInfoChecked=false and return pricings when availableFinanceModes has 'lease' and there are pricings (no matter withLeaseGlobal)"
            }
        ];

        beforeEach(() => {
            detail.availableFinanceModes = [];
            detail.pricings = [];
        });

        leaseTestCases.forEach(({ availableFinanceModes, pricings, withLeaseGlobal, leaseGlobalInfoCheckedExpected, pricingsExpected, should }) => {
            it(should, () => {
                //Arrange
                detail.availableFinanceModes = availableFinanceModes;
                detail.pricings = pricings;

                //Act
                const config = new CampaignMarketplaceDetailConfig(
                    detail,
                    withLeaseGlobal,  // withLeaseGlobal
                    false,  // withLoanGlobal
                    false  // withCashGlobal
                );

                //Assert
                expect(config.leaseAvailableChecked).toBe(availableFinanceModes.includes('lease'));
                expect(config.leaseGlobalInfoChecked).toBe(leaseGlobalInfoCheckedExpected);
                expect(config.pricings).toEqual(pricingsExpected);
            });
        });
    });


Argument of type '"lease"' is not assignable to parameter of type 'never'.ts(2345)