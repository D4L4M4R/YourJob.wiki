![image](https://github.com/user-attachments/assets/ad934da1-ac4b-4dac-800d-bcc76e1441c1)

            var groupedRequest = await data.GroupBy(x => { x.Request.EntityId, x.Request.CountryDelegation.MarketplaceDelegation.MarketplaceId })
                                             .Select(g => g.OrderByDescending(x => x.Request.Date)
                                                            .FirstOrDefault()
                                                    )
                                             .ToListAsync();