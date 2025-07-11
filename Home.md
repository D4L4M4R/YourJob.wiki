Este test:

  it('should delete resource when deleteResource is called', () => {
    service.deleteResource('abc123').subscribe(data => {
      expect(data).toBeUndefined(); // returns void
    });

    const req = httpTestingController.expectOne(`${environment.uriLanding}Resources/abc123`);
    expect(req.request.method).toBe('DELETE');
    req.flush(null);
  });

Me devuelve este error:

[Resources Service](http://localhost:9876/context.html?spec=Resources%20Service) > [should delete resource when deleteResource is called](http://localhost:9876/context.html?spec=Resources%20Service%20should%20delete%20resource%20when%20deleteResource%20is%20called)
Expected null to be undefined.
    at <Jasmine>
    at Object.next (http://localhost:9876/_karma_webpack_/webpack:/src/app/resources/resources.service.spec.ts:109:20)
    at ConsumerObserver.next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Subscriber.js:91:33)
    at SafeSubscriber._next (http://localhost:9876/_karma_webpack_/webpack:/node_modules/rxjs/dist/esm/internal/Subscriber.js:60:26)