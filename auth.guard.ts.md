import { Injectable } from '@angular/core';
import { ActivatedRouteSnapshot, Route, Router, RouterStateSnapshot, UrlTree } from '@angular/router';
import { MsalService } from '@azure/msal-angular';
import { AuthService } from './auth.service';
import { PolicyTypes } from './common';


@Injectable({
  providedIn: 'root'
})
export class AuthGuard  {

  constructor(private router: Router,private authService: AuthService, private authServiceMSAL : MsalService) {}

  canActivate(route: ActivatedRouteSnapshot,state: RouterStateSnapshot) 
    {
        if(!this.authService.isAuthenticated())
        {
            return false;
        }
        let found:boolean=false;
        if(!(route.data['roles']))
        {
            return true;
        }
        var enumValue: PolicyTypes = (<any>PolicyTypes)[route.data['roles']];
        if (enumValue) {
            found = this.authService.authorize(enumValue)
        }
        if(!found)
        {
            this.router.navigate(['/unauthorized']);
        }
        return found;
    }
    canLoad(route: Route): boolean {
        const accounts = this.authServiceMSAL.instance.getAllAccounts();
        if(accounts && accounts.length===1)
        {
            let account = accounts[0];
            if(account)
            {
                return true;
            }
        }
        return false;
    }
}