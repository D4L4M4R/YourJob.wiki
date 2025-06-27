Es curioso porque cuando hay un elemento lo hace bien:

{
    "availableFinanceModes": [
        "sale"
    ],
    "salePrices": [
        {
            "pricingId": "77777",
            "price": 99999,
            "priceExcludingTaxes": 8888,
            "type": "b2c"
        }
    ]
}

Pero cuando salePrices tiene varios, lo hace mal:

{
    "availableFinanceModes": [
        "sale"
    ],
    "salePrices": [
        [
            {
                "pricingId": "77777",
                "price": 99999,
                "priceExcludingTaxes": 8888,
                "type": "b2c"
            },
            {
                "pricingId": "34535",
                "price": 453543,
                "priceExcludingTaxes": 234234,
                "type": "b2b"
            }
        ]
    ]
}