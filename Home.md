
[OrderSummaryComponent](http://localhost:9876/context.html?spec=OrderSummaryComponent) > [ngOnInit behavior](http://localhost:9876/context.html?spec=OrderSummaryComponent%20ngOnInit%20behavior) > [should call setPreviousUrl on navService and build tabs if executeQuery is true](http://localhost:9876/context.html?spec=OrderSummaryComponent%20ngOnInit%20behavior%20should%20call%20setPreviousUrl%20on%20navService%20and%20build%20tabs%20if%20executeQuery%20is%20true)
Error: Cannot override provider when the test module has already been instantiated. Make sure you are not using `inject` before `overrideProvider`.
    at TestBedImpl.assertNotInstantiated (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:2077:19)
    at TestBedImpl.overrideProvider (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:2018:14)
    at TestBedImpl.overrideProvider (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1824:37)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderSummary/orderSummary.component.spec.ts:245:11)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)
[OrderSummaryComponent](http://localhost:9876/context.html?spec=OrderSummaryComponent) > [ngOnInit behavior](http://localhost:9876/context.html?spec=OrderSummaryComponent%20ngOnInit%20behavior) > [should not call buildSummaryTabs if executeQuery is false](http://localhost:9876/context.html?spec=OrderSummaryComponent%20ngOnInit%20behavior%20should%20not%20call%20buildSummaryTabs%20if%20executeQuery%20is%20false)
Expected spy NavigatorService.setPreviousUrl to have been called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderSummary/orderSummary.component.spec.ts:283:44)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected false to be true.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/orders/orderSummary/orderSummary.component.spec.ts:284:47)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[OrderSummaryComponent](http://localhost:9876/context.html?spec=OrderSummaryComponent) > [ngOnInit behavior](http://localhost:9876/context.html?spec=OrderSummaryComponent%20ngOnInit%20behavior)
TypeError: You provided 'undefined' where a stream was expected. You can provide an Observable, Promise, ReadableStream, Array, AsyncIterable, or Iterable.
    at createInvalidObservableTypeError (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/util/throwUnobservableError.js:2:12)
    at innerFrom (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/observable/innerFrom.js:37:43)
    at onNext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/operators/switchMap.js:14:22)
    at OperatorSubscriber._next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/operators/OperatorSubscriber.js:13:21)
    at OperatorSubscriber.next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Subscriber.js:31:18)
    at Observable._subscribe (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/observable/innerFrom.js:51:24)
    at Observable._trySubscribe (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Observable.js:37:25)
    at cb (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Observable.js:31:30)
    at errorContext (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/util/errorContext.js:19:9)
    at Observable.subscribe (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Observable.js:22:21)