Tengo este componente en Angular:

import { Component, OnDestroy, OnInit } from '@angular/core';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { SimpleDialogComponent } from 'src/app/shared/simple-dialog/simple-dialog.component';
import { ActivatedRoute, Router } from '@angular/router';
import { MatDialog } from '@angular/material/dialog';
import { MarketplaceDelegationService } from '../marketplaceDelegation.service';
import { MarketplaceDelegation } from '../marketpalce-delegation';
import { Subscription } from 'rxjs';
import { ComponentBase } from "src/app/core/componentBase";

@Component({
  selector: 'pm-marketplaceDelegations-detail',
  templateUrl: './marketplaceDelegations-detail.component.html'
})
export class MarketplaceDelegationsDetailComponent extends ComponentBase implements OnInit, OnDestroy {

  marketplaceDelegation: MarketplaceDelegation | undefined;
  getSub: Subscription|undefined;

  constructor(private route: ActivatedRoute, private router: Router, dialog: MatDialog, private marketplaceDelegationService: MarketplaceDelegationService) {
    super(dialog);
   }
  
  ngOnInit(): void {
    let id: string = this.route.snapshot.params['id'];
    let mkId: string = this.route.snapshot.params['mkId'];

    this.getMarketplaceDelegation(id, mkId);
  }
  getMarketplaceDelegation(id: string, mkId: string) {
    this.getSub = this.marketplaceDelegationService.getMarketplaceDelegation(id, mkId).subscribe(
      {
        next: marketplaceDelegation => {
          this.marketplaceDelegation = <MarketplaceDelegation>marketplaceDelegation;

          console.log(this.marketplaceDelegation);
        },
        error: (error: EntityTrackerError) => this.onSaveError(error)
      }
    );
  }

  ngOnDestroy(): void {
    if (this.getSub!=undefined)
      this.getSub.unsubscribe();
  }
}


<div class="row omega-search-nav">
       <div class="col">
              <h2>Marketplace Delegation Detail</h2>
       </div>
</div>
<div class="grid-content"
     *ngIf="marketplaceDelegation">
       <div class="row">
              <div class="col-md-4">
                     <div class="card card-default">
                            <div class="card-body">
                                   <div asp-validation-summary="ModelOnly"
                                        class="text-danger"></div>
                                   <div class="form-group">
                                          <label for="Code"
                                                 class="control-label">Id</label>
                                          <label class="form-control"
                                                 id="Code">{{marketplaceDelegation.Id}}</label>
                                   </div>
                                   <div class="form-group">
                                          <label for="Name"
                                                 class="control-label">Api Url</label>
                                          <label class="form-control"
                                                 id="Name">{{marketplaceDelegation.ApiUrl}}</label>

                                   </div>
                                   <div class="form-group">
                                          <label for="CountrySource"
                                                 class="control-label">Name</label>
                                          <label class="form-control"
                                                 id="CountrySource">{{marketplaceDelegation.Name}}</label>

                                   </div>
                                   <div class="form-group">
                                          <label for="Locale"
                                                 class="control-label">Marketplace Id</label>
                                          <label class="form-control"
                                                 id="Locale">{{marketplaceDelegation.MarketplaceId}}</label>

                                   </div>
                                   <div class="form-group">
                                          <label for="CountryURL"
                                                 class="control-label">Recomended Browse Nodes</label>
                                          <label class="form-control"
                                                 id="CountryURL">{{marketplaceDelegation.RecomendedBrowseNodes}}</label>
                                   </div>
                                   <div class="form-group">
                                          <label for="Tenant"
                                                 class="control-label">Marketplace Type</label>
                                          <label class="form-control"
                                                 id="Tenant">{{marketplaceDelegation.MarketplaceType}}</label>

                                   </div>
                                   <div class="form-group">
                                          <label for="Tenant"
                                                 class="control-label">Logo Url</label>
                                          <label class="form-control"
                                                 id="Tenant">{{marketplaceDelegation.LogoUrl}}</label>
                                          <img class="img-circle elevation-2"
                                               src={{marketplaceDelegation.LogoUrl}}
                                               style="border: 3px solid #fff;
							height: auto; width: 120px; background-color: white; box-shadow: 0 3px 6px rgba(0,0,0,.16),0 3px 6px rgba(0,0,0,.23)!important; ">

                                   </div>
                            </div>
                     </div>
              </div>
              <div class="col-md-6">
                     <ng-container *ngIf="marketplaceDelegation.Restrictions === undefined || marketplaceDelegation.Restrictions.length == 0">
                            <span>No hay restrictions</span>
                     </ng-container>
                     <ng-container *ngIf="marketplaceDelegation.Restrictions !== undefined">
                            <div class="card card-default">
                                   <div class="card-body">
                                          <div id="field-list">
                                                 <span>{{marketplaceDelegation.Restrictions[0].Code}}</span>
                                                 <div *ngFor="let restriction of marketplaceDelegation.Restrictions">
                                                        <dl class="row">
                                                               <dt class="col-sm-1 text-right">
                                                                      <label>Key</label>
                                                               </dt>
                                                               <dd class="col-sm-2">
                                                                      <label
                                                                             class="form-control">{{restriction.Code}}</label>
                                                               </dd>
                                                               <dt class="col-sm-1 text-right">
                                                                      <label>Required</label>
                                                               </dt>
                                                               <dd class="col-sm-3">
                                                                      <!-- <label>
                                                                      <input type="checkbox"
                                                                             id="Required"
                                                                             disabled
                                                                             [checked]="restriction.Required" />
                                                               </label> -->
                                                               </dd>
                                                        </dl>
                                                 </div>
                                          </div>
                                   </div>
                            </div>
                     </ng-container>
              </div>
              <div class="col-md-12">
                     <br />
                     <a [routerLink]="['/marketplaceDelegations']"
                        class="btn btn-outline-secondary">Back to List</a>
              </div>
       </div>
</div>

Por qué si en el console.log(this.marketplaceDelegation); del método getMarketplaceDelegation pinta esto:

{
    "restrictions": [
        {
            "code": 1,
            "name": "Title",
            "required": true
        },
        {
            "code": 2,
            "name": "NumberOfDoors",
            "required": false
        }
    ],
    "Id": 6,
    "Name": "Spanish Mock.",
    "ApiUrl": "https://mws-eu.amazonservices.com",
    "RecomendedBrowseNodes": "15143778031",
    "MarketplaceId": "Mock",
    "CarMarketplaceId": 4,
    "MarketplaceType": "Mock",
    "CarMarketplaceName": "Mock",
    "LogoUrl": "https://www.aldautomotive.es/Portals/spain/ald_automotive_logo.png"
}

en el html muestra el ng-container que tiene el texto "No hay restrictions" en vez del que tiene el ngFor?