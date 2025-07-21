Ahora necesito cubrir el 80% de esto:

import { Injectable } from '@angular/core';
import { ActivatedRouteSnapshot, Router, RouterStateSnapshot, UrlTree } from '@angular/router';
import { Observable } from 'rxjs';
import { OwnersComponent } from './owners.component';

@Injectable({
  providedIn: 'root'
})
export class OwnerGuard  {
  constructor(private router: Router) {}
  canDeactivate(component: OwnersComponent, 
    currentRoute: ActivatedRouteSnapshot, 
    currentState: RouterStateSnapshot, 
    nextState?: RouterStateSnapshot | undefined): boolean | UrlTree | Observable<boolean | UrlTree> | Promise<boolean | UrlTree> {
      if (component.isDirty) {
        const ownerCode = component.owner?.countryModelName || 'New Owner';
        return confirm(`Navigate away and lose all changes to ${ownerCode}?`);
      }
      return true;
  }
  
  canActivate(
    route: ActivatedRouteSnapshot,
    state: RouterStateSnapshot): Observable<boolean | UrlTree> | Promise<boolean | UrlTree> | boolean | UrlTree {
      //Case sensitive
      const code = route.paramMap.get('code');
      const isEdit = (route.url[route.url.length-1]).path.includes('edit');
      let redirect:boolean=false;

      if (code === undefined || code === '')
      {
        redirect = true;
      }
      else if(!isEdit && code === '0')
      {
        redirect = true;
      }
      if (redirect) {
        alert(`Invalid owner code ${code}`);
        this.router.navigate(['/owners']);
        return false;
      }
      return true;
  }
  
}
