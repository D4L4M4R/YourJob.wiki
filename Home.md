No sé por qué pero no se selecciona la opción del select al cargar los datos.
Si después de que cargue la página, selecciono yo la opción CustomAttributes, aparecen los chips con los valores correctos y además el siguiente error:

ERROR RangeError: Maximum call stack size exceeded
    at reportUnhandledError (reportUnhandledError.js:4:5)
    at handleUnhandledError (Subscriber.js:158:29)
    at ConsumerObserver.next (Subscriber.js:94:17)
    at SafeSubscriber._next (Subscriber.js:60:26)
    at SafeSubscriber.next (Subscriber.js:31:18)
    at Subject.js:34:30
    at errorContext (errorContext.js:19:9)
    at EventEmitter_.next (Subject.js:27:21)
    at EventEmitter_.emit (core.mjs:6789:19)
    at FormControl.updateValueAndValidity (forms.mjs:2250:31)