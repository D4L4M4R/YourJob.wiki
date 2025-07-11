ok con lo que me has pasado ahora me dice esto:

[CarMarketplaceComponent](http://localhost:9876/context.html?spec=CarMarketplaceComponent) > [should emit onDataPopulated when assignMarketplace is called](http://localhost:9876/context.html?spec=CarMarketplaceComponent%20should%20emit%20onDataPopulated%20when%20assignMarketplace%20is%20called)
Expected spy emit to have been called with:
  [ Object({ carmarketplaceId: '', marketplaceId: 'FR' }) ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/shared/carMarketplace/carMarketplace.component.spec.ts:97:44)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[CarMarketplaceComponent](http://localhost:9876/context.html?spec=CarMarketplaceComponent) > [should populate carMarketplaces on getCarmarketplacesList success](http://localhost:9876/context.html?spec=CarMarketplaceComponent%20should%20populate%20carMarketplaces%20on%20getCarmarketplacesList%20success)
Expected spy OwnersService.onMarketplaceChanged to have been called with:
  [ '', [ Marketplace({ name: 'Amazon ES', code: 'ES', owner: 'ES' }), Marketplace({ name: 'Amazon FR', code: 'FR', owner: 'FR' }) ] ]
but actual calls were:
  [ '', [  ] ].

Call 0:
  Expected $[1].length = 0 to equal 2.
  Expected $[1][0] = undefined to equal Marketplace({ name: 'Amazon ES', code: 'ES', owner: 'ES' }).
  Expected $[1][1] = undefined to equal Marketplace({ name: 'Amazon FR', code: 'FR', owner: 'FR' }).
Error: Expected spy OwnersService.onMarketplaceChanged to have been called with:
  [ '', [ Marketplace({ name: 'Amazon ES', code: 'ES', owner: 'ES' }), Marketplace({ name: 'Amazon FR', code: 'FR', owner: 'FR' }) ] ]
but actual calls were:
  [ '', [  ] ].
Call 0:
  Expected $[1].length = 0 to equal 2.
  Expected $[1][0] = undefined to equal Marketplace({ name: 'Amazon ES', code: 'ES', owner: 'ES' }).
  Expected $[1][1] = undefined to equal Marketplace({ name: 'Amazon FR', code: 'FR', owner: 'FR' }).
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/shared/carMarketplace/carMarketplace.component.spec.ts:66:51)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:1702:26)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)