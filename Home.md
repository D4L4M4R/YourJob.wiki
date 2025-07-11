Ahora este:

import { Component, OnDestroy, OnInit } from '@angular/core';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { ActivatedRoute, Router } from '@angular/router';
import { MatDialog } from '@angular/material/dialog';
import { Subscription } from 'rxjs';
import { ComponentBase } from "src/app/core/componentBase";
import { I18nModel, Resource, ResourceResolved } from '../resource';
import { ResourcesService } from '../resources.service';

@Component({
  selector: 'pm-resource-detail',
  templateUrl: './resource-detail.component.html'
})
export class ResourceDetailComponent extends ComponentBase implements OnInit, OnDestroy {

  resource : Resource | undefined;
  resourceLanguages: I18nModel[] = [];
  sub: Subscription | undefined;
  sub2: Subscription | undefined;
  constructor(private route: ActivatedRoute,private router: Router, dialog: MatDialog,private service:ResourcesService) { super(dialog);}
  
  ngOnDestroy(): void {
    if (this.sub)
      this.sub.unsubscribe();
    if (this.sub2)
      this.sub2.unsubscribe();
  }

  ngOnInit(): void {       
    this.sub = this.route.data.subscribe(
        data => 
        {
            const resourceResolved: ResourceResolved = data['resourceDataResolver'];
            if(resourceResolved.error)
            {
                this.openDialog(resourceResolved.error);
                this.onBack();
            }
            if(resourceResolved.resource)
            {
                this.resource = resourceResolved.resource;
            }
        }
    );
}
  getResource(id:string) {
    this.sub2 = this.service.getResourceDetail(id).subscribe(
      {
        next : resource => 
        {
            this.resource = <Resource>resource;
            console.log(this.resource);
            if(this.resource.i18nitems)
            {
              this.resource.i18nitems.forEach(x=> {
                this.resourceLanguages?.push(new I18nModel(x.extendedDescription, x.description, x.locale));
              });  
            } 
        },
        error : (error : EntityTrackerError) => this.onSaveError(error)
      }
    );
  } 

  onBack(): void {
    this.router.navigate(['resources'], 
    {
        queryParamsHandling : "preserve"
    });
}

}
