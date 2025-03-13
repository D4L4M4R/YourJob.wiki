import { Injectable } from '@angular/core';
import { HttpInterceptor, HttpRequest, HttpHandler, HttpEvent } from '@angular/common/http';
import { Observable } from 'rxjs';

@Injectable()
export class HttpCredentialsInterceptor implements HttpInterceptor {
  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    
    // Verifica si ya tiene withCredentials
    if (!req.withCredentials) {
      // Clona la petición y añade withCredentials: true
      req = req.clone({
        withCredentials: true
      });
    }

    return next.handle(req);
  }
}
