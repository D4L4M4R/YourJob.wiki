En el test 'should return marketplaces when ownerChange is triggered', la variable marketplaces es de tipo:
EntityTrackerError | Marketplace[]
por lo que en:
marketplaces.length
me da este error:
Property 'length' does not exist on type 'EntityTrackerError | Marketplace[]'.
  Property 'length' does not exist on type 'EntityTrackerError'.ts(2339)

y en:
marketplaces[0].name
me da este error:
Element implicitly has an 'any' type because expression of type '0' can't be used to index type 'EntityTrackerError | Marketplace[]'.
  Property '0' does not exist on type 'EntityTrackerError | Marketplace[]'.ts(7053)

Lo mismo pasa en el test 'should return countries when ownerChange is triggered' con la variable countries