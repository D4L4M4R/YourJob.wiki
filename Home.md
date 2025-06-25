He adaptado el componente para que quede así:

import { Component, EventEmitter, Input, OnInit, Output } from '@angular/core';
import { Observable, Subscription } from 'rxjs';
import { EditingPricingData, FormStatusByType, PricingDetail, PricingDetailBase, SalePriceDetail } from '../../../campaign-detail';
import { ComponentBase } from 'src/app/core/componentBase';
import { MatDialog } from '@angular/material/dialog';
import { ConfirmDialogSimplyComponent } from 'src/app/shared/confirm-dialog-simply/confirm-dialog-simply.component';
import { PricingService } from '../../pricing-modification.service';
import { FormStatus } from 'src/app/images-modification/ImagesModificationEntity';
import { PricingType } from 'src/app/enums/pricingType';
import { MasterData } from 'src/app/masterData/masterData';

@Component({
  selector: 'pm-pricing-list',
  templateUrl: './pricing-list.component.html',
  styleUrls: ['./pricing-list.component.css']
})
export class PricingListComponent extends ComponentBase implements OnInit {
  @Input() pricings: PricingDetailBase[] = [];
  @Input() mileageUnit: string = "-";
  @Input() currency: string = "EUR";
  @Input() pricingType!: PricingType;
  @Input() disabled: boolean = false;
  @Input() canClone: boolean = false;
  @Input() mileageUnits!: MasterData[];
  @Output() onEditItem = new EventEmitter();
  @Output() onDeleteItem = new EventEmitter();

  sub: Subscription | undefined;
  pricingTypeEnum = PricingType;
  current_index: number = -1;
  status: FormStatus = FormStatus.Read;
  constructor(dialog: MatDialog, private pricingService: PricingService) {
    super(dialog);
  }

  ngOnInit(): void {
    this.sub = this.pricingService.editingPricingIdAction$.subscribe(
      (data: EditingPricingData) => {
        if (data.type === this.pricingType)
          this.current_index = data.index;
      }
    );
    this.sub = this.pricingService.formStatusAction$.subscribe(
      (data: FormStatusByType) => {
        if (data.type === this.pricingType)
          this.status = data.formStatus;
      }
    );
  }

  editItem(index: number): void {
    if (this.status == FormStatus.Edit && this.current_index !== index) {
      this.openConfirmDialog('There is another price under edition. Discard changes and edit this price?', "Edit this price").subscribe((response) => {
        if (response) {
          this.setEditing(index);
        }
      });
    }
    else {
      if (this.status == FormStatus.New) {
        this.openConfirmDialog('You are adding a price. Discard changes and edit this price?', "Edit this price").subscribe((response) => {
          if (response) {
            this.setEditing(index);
          }
        });
      }
      else {
        this.setEditing(index);
      }
    }
  }

  deleteItem(index: number): void {
    this.openConfirmDialog('Are you sure you want to delete the price?', "Delete").subscribe((response) => {
      if (response) {
        this.onDeleteItem.emit(index);
      }
    });
  }

  get castedPricings(): SalePriceDetail[] | PricingDetail[] {
    switch (this.pricingType) {
      case PricingType.sale:
        return this.pricings as SalePriceDetail[];
      case PricingType.lease:
        case PricingType.loan:
        return this.pricings as PricingDetail[];
    }
  }

  private setEditing(index: number): void {
    this.onEditItem.emit(index);
  }

  private openConfirmDialog(message: string, textButtonAccept: string): Observable<boolean> {
    const dialogRef = this.dialog.open(ConfirmDialogSimplyComponent, {
      width: '250px',
      data: { title: 'Confirm', message, textButtonAccept }
    });

    return dialogRef.afterClosed();
  }
}


y el html así:

<div class="row">
    <ng-container *ngIf="pricings && pricings.length>0">
        <ng-container *ngFor='let pricing of castedPricings, let i=index'>
            <div pricing-list-item
                 [pricing]="pricing"
                 [mileageUnits]="mileageUnits"
                 [currency]="currency"
                 [index] = "i"
                 [editing]="i === current_index"
                 [pricingType]="pricingType"
                 (onEditItem)="editItem(i)"
                 (onDeleteItem)="deleteItem(i)"
                 [disabled]="disabled"
                 [ngClass]="!disabled?'col-md-12 col-lg-6':'col-4'"></div>
        </ng-container>
    </ng-container>
    <ng-container *ngIf="!pricings || pricings.length==0">
        <div style="height:350px;"
             class="d-flex justify-content-center align-items-center">
            <h3 class="text-center text-danger fw-bold">
                <i class="bi bi-exclamation-triangle"></i>
                <div>No {{pricingTypeEnum[pricingType]}} pricings found.</div>
            </h3>
        </div>
    </ng-container>
</div>

Pero me da este error:

ERROR
src/app/campaign-modification/pricing-modification/pricing-orchestrator/pricing-list/pricing-list.component.html:3:43 - error TS2322: Type 'SalePriceDetail[] | PricingDetail[]' is not assignable to type '(SalePriceDetail[] & NgIterable<SalePriceDetail>) | null | undefined'.

3         <ng-container *ngFor='let pricing of castedPricings, let i=index'>
                                            ~~

  src/app/campaign-modification/pricing-modification/pricing-orchestrator/pricing-list/pricing-list.component.ts:14:16
    14   templateUrl: './pricing-list.component.html',
                      ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    Error occurs in the template of component PricingListComponent.