Ahora necesito cubrir el 80% de este:

import { Component, OnDestroy, OnInit } from '@angular/core';
import { FormBuilder, FormGroup, Validators } from '@angular/forms';
import { Subscription, map } from 'rxjs';
import { MatDialog } from '@angular/material/dialog';
import { OwnerService } from './owner.service';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { ActivatedRoute, Router } from '@angular/router';
import { OwnerModel } from '../model/ownerModel';
import { ComponentBase } from "src/app/core/componentBase";
import { MatChipInputEvent } from '@angular/material/chips';
import { COMMA, ENTER } from '@angular/cdk/keycodes';

@Component({
  selector: 'pm-owners',
  templateUrl: './owners.component.html'
})
export class OwnersComponent extends ComponentBase implements OnInit, OnDestroy {
  pageTitle: string = 'Owner Management';
  owner: OwnerModel | undefined;
  sub: Subscription | undefined;
  sub2: Subscription | undefined;
  sub3: Subscription | undefined;
  sub4: Subscription | undefined;
  ownersForm!: FormGroup;
  errorMessage: any;
  readonly separatorKeysCodes: number[] = [ENTER, COMMA];
  private formCAKeysName: string = 'customAttributesKeys';
  customAttributesKeysArray:string[] = [];
  constructor(dialog: MatDialog, private fb: FormBuilder, private ownerService: OwnerService,
    private route: ActivatedRoute, private router: Router) { super(dialog); }


  ngOnInit(): void {
    this.initReactiveForm();
    this.sub = this.route.paramMap.subscribe(
      params => {
        const code = params.get('code');
        //Guard in place never null
        this.getOwner(code!);
      }
    );
  }
  ngOnDestroy(): void {
    if (this.sub)
      this.sub.unsubscribe();
    if (this.sub2)
      this.sub2.unsubscribe();
    if (this.sub3)
      this.sub3.unsubscribe();
    if (this.sub4)
      this.sub4.unsubscribe();
  }
  initReactiveForm() {
    this.ownersForm = this.fb.group(
      {
        id: '',
        countryCode: ['', [Validators.required, Validators.maxLength(5)]],
        countryModelName: ['', [Validators.required, Validators.maxLength(15)]],
        locale: ['', [Validators.required, Validators.maxLength(5)]],
        tenant: ['', [Validators.required, Validators.maxLength(5)]],
        subscription: ['', Validators.required],
        lightCancellation: false,
        customAttributesKeys: ['']
      }
    )
  }
  onSubmit() {
    if (this.ownersForm.valid) {
      let newOwner = new OwnerModel(
        this.owner ? this.owner.Id : 0,
        this.ownersForm.value['countryCode'],
        this.ownersForm.value['countryModelName'],
        this.ownersForm.value['locale'],
        this.ownersForm.value['tenant'],
        this.ownersForm.value['subscription'],
        this.ownersForm.value[this.formCAKeysName],
        this.ownersForm.value['lightCancellation']
      );
      let data:OwnerModel | undefined = undefined;
      if(this.owner){
        data = { ...this.owner, ...newOwner };
      }
      else {
        data = {...newOwner};
      }
      if (!this.owner || this.owner.Id === 0) {
        console.log(data);
        this.sub2 = this.ownerService.saveOwner(data).subscribe(
          {
            next: (data: OwnerModel | EntityTrackerError) => this.onSaveComplete(<OwnerModel>data),
            error: (error: EntityTrackerError) => this.onSaveError(error)
          }
        );
      }
      else {
        //Original Code
        console.log(data);
        data.countryCode = this.owner!.countryCode;
        this.sub3 = this.ownerService.updateOwner(data).subscribe(
          {
            next: (data: OwnerModel | EntityTrackerError) => this.onSaveComplete(<OwnerModel>data),
            error: (error: EntityTrackerError) => this.onSaveError(error)
          }
        );
      }
    }
    else {
      this.openDialog('Review the required parameters');
    }

  }
  getOwner(ownerCode: string) {
    this.sub4 = this.ownerService.getOwner(ownerCode)
      .subscribe(
        {
          next: (owner) => this.displayOwner(<OwnerModel>owner),
          error: (error: EntityTrackerError) => this.onSaveError(error)
        }
      );
  }
  displayOwner(owner: OwnerModel): void {
    if (this.ownersForm) {
      this.ownersForm.reset();
    }
    this.owner = owner;

    if (this.owner.Id === 0) {
      this.pageTitle = 'Add Owner';
    } else {
      this.pageTitle = `Edit Owner: ${this.owner.countryModelName}`;
    }

    // Update the data on the form -> reset to manage the disabled
    this.ownersForm.reset({
      id: this.owner.Id,
      countryCode: this.owner.Id === 0 ? { value: this.owner.countryCode, disabled: false } : { value: this.owner.countryCode, disabled: true },
      countryModelName: this.owner.countryModelName,
      locale: this.owner.locale,
      tenant: this.owner.tenant,
      subscription: this.owner.subscription,
      lightCancellation: this.owner.lightCancellation,
      customAttributesKeys: this.owner.customAttributesKeys
    });
    this.updateArray();
  }

  protected onAddCA(event: MatChipInputEvent): void {
    const value = (event.value || '').trim();
    if (value && value !== '') {
      let array = [...this.customAttributesKeysArray];
      if (array.find(p => p === value) === undefined) {
        array.push(value);
        this.ownersForm.patchValue(
          {
            customAttributesKeys: array.join(',')
          }
        );
        this.updateArray();
      }
    }
    // Clear the input value
    event.chipInput!.clear();
  }
  
  protected onRemoveCA(index: number): void {
    if (index >= 0) {
      let newArray = [...this.customAttributesKeysArray];
      newArray.splice(index, 1);
      let newValue = newArray.join(',');
      this.ownersForm.patchValue(
        {
          customAttributesKeys: newValue
        }
      );
      this.updateArray();
    }
  }
  updateArray() {
    if (this.ownersForm.get(this.formCAKeysName)?.value)
     this.customAttributesKeysArray = this.splitCustomAttributes(this.ownersForm.get(this.formCAKeysName)?.value);
    else
      this.customAttributesKeysArray =  [];
  }
  splitCustomAttributes(customAttributes: string): string[] {
    const result: string[] = [];
    if (customAttributes) {
      let parts = customAttributes.split(',');
      parts.forEach((p) => {
        if (p && p !== '')
          result.push(p);
      });
    }
    return result;
  }
  onSaveComplete(data: OwnerModel) {
    this.ownersForm.reset();
    this.router.navigate(['/owners']);
    this.openDialog(`Owner ${this.owner?.countryModelName} saved correctly`);
  }
  get isDirty(): boolean {
    return this.ownersForm.dirty;
  }

}


Tengo esto:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute } from '@angular/router';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { of } from 'rxjs';
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { OwnersComponent } from './owners.component';

describe('OwnersComponent', () => {
  let component: OwnersComponent;
  let fixture: ComponentFixture<OwnersComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [ OwnersComponent ],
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
    })
    .compileComponents();

    fixture = TestBed.createComponent(OwnersComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });  
});
