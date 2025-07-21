Ahora necesito cubrir el 80% de esto:

import { Component, OnDestroy, OnInit } from "@angular/core";
import { MatDialog } from "@angular/material/dialog";
import { Subscription } from "rxjs";
import { EntityTrackerError } from "../core/entityTrackerError";
import { OwnerService } from "./owner.service";
import { OwnerModel } from "../model/ownerModel";
import { ComponentBase } from "../core/componentBase";

@Component({
  templateUrl: './owner-list.component.html',
  styleUrls: ['./owner-list.component.css'],
  styles: []
})
export class OwnerListComponent extends ComponentBase implements OnInit, OnDestroy {
  pageTitle = 'Owner List';
  sub: Subscription|undefined;
  sub2: Subscription|undefined;
  sub3: Subscription|undefined;
  owners: OwnerModel[] = [];

  constructor(private ownerService: OwnerService, dialog: MatDialog) {
    super(dialog);
  }
  
  performFilter(filterBy: string): OwnerModel[] {
    filterBy = filterBy.toLocaleLowerCase();
    return this.owners.filter((owner: OwnerModel) =>
      owner.countryCode.toLocaleLowerCase().includes(filterBy));
  }

  ngOnInit(): void {
    this.getOwners();
  } 
  ngOnDestroy(): void {
    if (this.sub)
      this.sub.unsubscribe();
    if (this.sub2)
      this.sub2.unsubscribe();
    if (this.sub3)
      this.sub3.unsubscribe();
  }

  onRatingClicked(message: string): void {
    this.pageTitle = 'Owner List: ' + message;
  }
  getOwners() {
    this.sub = this.ownerService.getOwners().subscribe(
      {
        next: owners => {
          this.owners = <OwnerModel[]>owners;
        },
        error: (error: EntityTrackerError) => this.onSaveError(error)
      }
    );
  }
  deleteOwner(code: string) {
    if (code === '' || code === undefined) {
      // Don't delete, it was never saved.
      this.getOwners();
    } else {
      if (confirm(`Really delete the owner: ${code}?`)) {
        this.sub2 = this.ownerService.deleteOwner(code).subscribe(
          {
            next: () => { this.getOwners(); this.openDialog(`Owner ${code} deleted correctly`) },
            error: (error: EntityTrackerError) => this.onSaveError(error)
          }
        );
      }
    }
  }
  deleteOwnerInfo(code: string) {
    if (code === '' || code === undefined) {
      // Don't delete, it was never saved.
      this.getOwners();
    } else {
      if (confirm(`Really delete only info of owner: ${code}?`)) {
        this.sub3 = this.ownerService.deleteOwnerInfo(code).subscribe(
          {
            next: () => { this.getOwners(); this.openDialog(`Owner ${code} info deleted correctly`) },
            error: (error: EntityTrackerError) => this.onSaveError(error)
          }
        );
      }
    }
  }  
}
