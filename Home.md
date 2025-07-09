Ahora este componente:

import { Component, Inject } from '@angular/core';
import { MatDialogRef, MatDialogModule, MAT_DIALOG_DATA } from '@angular/material/dialog';
import { MatButtonModule } from '@angular/material/button';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'confirm-dialog-with-reason',
  templateUrl: 'confirm-dialog-with-reason.component.html',
  standalone: true,
  imports: [MatDialogModule, MatButtonModule, FormsModule],
})
export class ConfirmDialogWithReasonComponent {
  reason: string = '';

  constructor(public dialogRef: MatDialogRef<ConfirmDialogWithReasonComponent>,
    @Inject(MAT_DIALOG_DATA) public data: string){ }

    onConfirmClose(): void {
      this.dialogRef.close({success: true, reason: this.reason});
    }
    onCancelClose(): void {
        this.dialogRef.close({success: false, reason: ''});
  }
}


Tengo esto:




import { ComponentFixture, TestBed, fakeAsync } from '@angular/core/testing';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute } from '@angular/router';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { of } from 'rxjs';
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { ConfirmDialogWithReasonComponent } from './confirm-dialog-with-reason.component';
import { MAT_DIALOG_DATA, MatDialogRef } from '@angular/material/dialog';

describe('ConfirmDialogWithReasonComponent', () => {
  let component: ConfirmDialogWithReasonComponent;
  let fixture: ComponentFixture<ConfirmDialogWithReasonComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [ ConfirmDialogWithReasonComponent ],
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
        { provide:MAT_DIALOG_DATA, useValue:{} },
        { provide:MatDialogRef, useValue:{open: jasmine.createSpy().and.returnValue({afterClosed:()=> of(true), close:()=> {}})} },
                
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
    })
    .compileComponents();

    fixture = TestBed.createComponent(ConfirmDialogWithReasonComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });  
});
