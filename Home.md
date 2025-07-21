Ahora necesito cubrir el 80% de esto:

import { Component, OnDestroy, OnInit } from '@angular/core';
import { MatDialog } from '@angular/material/dialog';
import { ActivatedRoute, Router } from '@angular/router';
import { EntityTrackerError } from '../core/entityTrackerError';
import { OwnerService } from './owner.service';
import { OwnerModel, OwnerResolved } from '../model/ownerModel';
import { Subscription } from 'rxjs';
import { ComponentBase } from "src/app/core/componentBase";

@Component({
  templateUrl: './owner-detail.component.html',
  styleUrls: ['./owner-detail.component.css']
})
export class OwnerDetailComponent extends ComponentBase implements OnInit, OnDestroy {
  pageTitle = 'Owner Detail';
  errorMessage = '';
  owner!: OwnerModel | undefined;
  sub: Subscription | undefined;
  sub2: Subscription | undefined;
  customAttributes: string[] = [];
  constructor(private route: ActivatedRoute,
    private router: Router,
    private ownerService: OwnerService,
    dialog: MatDialog) {
    super(dialog);
  }
  ngOnDestroy(): void {
    if (this.sub)
      this.sub.unsubscribe();
    if (this.sub2)
      this.sub2.unsubscribe();
  }

  ngOnInit(): void {
    this.sub = this.route.data.subscribe(
      data => {
        const ownerResolved: OwnerResolved = data['ownerDataResolver'];
        if (ownerResolved.error) {
          this.openDialog(ownerResolved.error);
          this.onBack();
        }
        if (ownerResolved.owner) {
          this.owner = ownerResolved.owner;
          console.log(this.owner);
          if (this.owner?.customAttributesKeys)
            this.customAttributes = this.splitCustomAttributes(this.owner.customAttributesKeys);
        }
      }
    );
  }
  splitCustomAttributes(customAttributes: string): string[] {
    const result: string[] = [];
    if (customAttributes) {
      let parts = customAttributes.split(',');
      parts.forEach((p) => {
        if (p && p !== '')
          result.push(p);
      });
      return result.sort((a, b) => a!.localeCompare(b!));
    }
    return result;
  }
  showCountryDelegations(): void {
    //send criteria to the service
    this.router.navigate(['/owners', this.owner?.countryCode, 'countryDelegations']);
  }
  getOwner(code: string): void {
    this.sub2 = this.ownerService.getOwner(code).subscribe({
      next: owner => this.owner = <OwnerModel>owner,
      error: err => (error: EntityTrackerError) => this.onSaveError(error)
    });
  }


  onBack(): void {
    this.router.navigate(['/owners']);
  }
}
