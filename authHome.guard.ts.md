import { Injectable } from '@angular/core';
import { ActivatedRouteSnapshot, Route, Router, RouterStateSnapshot, UrlTree } from '@angular/router';
import { MsalService } from '@azure/msal-angular';
import { AuthService } from './auth.service';
import { PolicyTypes } from './common';


@Injectable({
  providedIn: 'root'
})
export class AuthHomeGuard  {

  constructor(private router: Router,private authService: AuthService, private authServiceMSAL : MsalService) {}

  canActivate(route: ActivatedRouteSnapshot,state: RouterStateSnapshot) 
    {
      if(!this.authService.isAuthenticated()){
        return true;
      }
      let result = this.authService.authorize(PolicyTypes.GlobalAdmin);
      if(result)
      {
          console.log('Redirect to adminHome');
          this.router.navigate(['/adminHome']);
      }
      return result;
    }   
}