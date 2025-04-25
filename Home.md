import { Component, OnDestroy, OnInit } from '@angular/core';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { SimpleDialogComponent } from 'src/app/shared/simple-dialog/simple-dialog.component';
import { ActivatedRoute, Router } from '@angular/router';
import { MatDialog } from '@angular/material/dialog';
import { MarketplaceDelegationService } from '../marketplaceDelegation.service';
import { MarketplaceDelegation, Restriction } from '../marketpalce-delegation';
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
        },
        error: (error: EntityTrackerError) => this.onSaveError(error)
      }
    );
  }

  getCustomAttributesList(): string[] {
    if (!this.marketplaceDelegation?.restrictions) return [];
  
    return this.marketplaceDelegation.restrictions
      .flatMap(r =>
        r.customAttributes
          ? r.customAttributes.split(',').map(attr => attr.trim()).filter(Boolean)
          : []
      );
  }

  ngOnDestroy(): void {
    if (this.getSub!=undefined)
      this.getSub.unsubscribe();
  }
}

