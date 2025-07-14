[ResourceComponent](http://localhost:9876/context.html?spec=ResourceComponent) > [should call saveResource if form is valid and id is 0](http://localhost:9876/context.html?spec=ResourceComponent%20should%20call%20saveResource%20if%20form%20is%20valid%20and%20id%20is%200)
Expected spy openDialog to have been called with:
  [ 'Resource abc123 saved correctly' ]
but actual calls were:
  [ 'Resource 0 saved correctly' ].

Call 0:
  Expected $[0] = 'Resource 0 saved correctly' to equal 'Resource abc123 saved correctly'.
Error: Expected spy openDialog to have been called with:
  [ 'Resource abc123 saved correctly' ]
but actual calls were:
  [ 'Resource 0 saved correctly' ].
Call 0:
  Expected $[0] = 'Resource 0 saved correctly' to equal 'Resource abc123 saved correctly'.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/resources/resource/resource.component.spec.ts:71:37)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)