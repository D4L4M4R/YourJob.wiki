import { Component, Input, OnInit } from '@angular/core';
import { AuthService } from 'src/app/core/auth.service';
import { OptionMenu } from './option';
import { Router } from '@angular/router';
import { BreadcrumbService } from '../breadcrumb/breadcrumbService';

@Component({
  selector: 'pm-menu-option',
  templateUrl: './menu-option.component.html'
})
export class MenuOptionComponent implements OnInit {

  @Input() optionMenu! : OptionMenu;
  constructor(protected authService : AuthService, private router: Router,
    private breadcrumbService: BreadcrumbService,
  ) {  }

  ngOnInit(): void {
  }  

  withPermission():boolean
  {
    let result:boolean = false;
    if(!this.authService.isAuthenticated())
      return false;
    if(this.optionMenu.policies)
    {
      this.optionMenu.policies.forEach(policy => {
       if(this.authService.authorize(policy))
       {
        result = true;
       }
      });
    }
    return result;
  }

  ClearBreadCRumb(route: string) {
    this.breadcrumbService.onClear();
  }
}
