Ahora necesito tests para este componente:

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

  get castedSalePricings(): SalePriceDetail[] {
    return this.pricings as SalePriceDetail[];
  }

  get castedLeaseLoanPricings(): PricingDetail[] {
    return this.pricings as PricingDetail[];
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


Esto es lo que tengo:

import { ComponentFixture, TestBed } from '@angular/core/testing';

import { PricingListComponent } from './pricing-list.component';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute } from '@angular/router';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { of } from 'rxjs';
import { MSALInstanceFactory, MSALGuardConfigFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';

fdescribe('PricingListComponent', () => {
  let component: PricingListComponent;
  let fixture: ComponentFixture<PricingListComponent>;

  beforeEach(() => {
    TestBed.configureTestingModule({
      declarations: [PricingListComponent],
      providers: [ 
        DatePipe,     
        {
          provide: ActivatedRoute,
          useValue: {
            paramMap: of({ get: () => 'mockMarketplaceId' }),
            parent: {
              parent: {
                parent: {
                  data: of({ resolvedData: { campaignDetail: {}, error: null } })
                }
              }
            }
          }
        },
        MsalService,
        {
            provide: MSAL_INSTANCE,
            useFactory: MSALInstanceFactory,
        },
        {
            provide: MSAL_GUARD_CONFIG,
            useFactory: MSALGuardConfigFactory,
        },
        {
            provide: MSAL_INTERCEPTOR_CONFIG,
            useFactory: MSALInterceptorConfigFactory,
        },
        provideHttpClient(withInterceptorsFromDi()),
        provideHttpClientTesting(),       
      ]
    });
    fixture = TestBed.createComponent(PricingListComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });
});
