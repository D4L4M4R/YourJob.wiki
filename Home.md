Tengo este componente donde se listan las restricciones en modo lectura:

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
                     <div class="card card-default">
                            <div class="card-body">
                                   <ng-container
                                                 *ngIf="marketplaceDelegation.restrictions === undefined || marketplaceDelegation.restrictions.length == 0">
                                          <span>There are no restrictions</span>
                                   </ng-container>
                                   <ng-container *ngIf="marketplaceDelegation.restrictions !== undefined">
                                          <div id="field-list">
                                                 <div *ngFor="let restriction of marketplaceDelegation.restrictions">
                                                        <dl class="row">
                                                               <dt class="col-sm-2 text-right">
                                                                      <label>Restriction</label>
                                                               </dt>
                                                               <dd class="col-sm">
                                                                      <label
                                                                             class="form-control">{{restriction.name}}</label>
                                                               </dd>
                                                               <dd class="col">
                                                                      <label>
                                                                             @if(restriction.required){
                                                                             <span>
                                                                                    Required
                                                                                    <mat-icon color="warn"
                                                                                              class="ml-1">error_outline</mat-icon>
                                                                             </span>
                                                                             }
                                                                             @else {
                                                                             <span>Not required</span>
                                                                             }
                                                                      </label>
                                                               </dd>
                                                        </dl>
                                                 </div>
                                          </div>
                                   </ng-container>
                            </div>
                     </div>
              </div>
              <div class="col-md-12">
                     <br />
                     <a [routerLink]="['/marketplaceDelegations']"
                        class="btn btn-outline-secondary">Back to List</a>
              </div>
       </div>
</div>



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


Siguiendo la línea de lo que estabamos haciendo antes, me puedes añadir en modo lectura los CustomAttributes debajo de las restricciones?

En otro componente utiliza lo siguiente:

      <div class="col-md-12 col-lg-8"
           style="max-height: 200px;overflow-y:auto">
        <h4>Custom Attributes Keys</h4>
        <mat-chip-listbox aria-label="Custom Attributes Keys"
                          *ngIf="customAttributes">
          <ng-container *ngFor="let c of customAttributes">
            <mat-chip-option>{{c}}</mat-chip-option>
          </ng-container>
        </mat-chip-listbox>
        <label class="badge text-primary"
               *ngIf="!customAttributes || customAttributes.length===0">There are no custom attributes defined for this
          owner</label>
      </div>