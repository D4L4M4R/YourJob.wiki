Ahora este:

import { Component, OnDestroy, OnInit } from '@angular/core';
import { PartnersService } from '../partners.service';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { Partner, PartnerResolved, Setting } from '../partner';
import { SimpleDialogComponent } from 'src/app/shared/simple-dialog/simple-dialog.component';
import { ActivatedRoute, Router } from '@angular/router';
import { MatDialog } from '@angular/material/dialog';
import { Subscription } from 'rxjs';
import { ComponentBase } from "src/app/core/componentBase";

@Component({
  selector: 'pm-partners-detail',
  templateUrl: './partners-detail.component.html'
})
export class PartnersDetailComponent extends ComponentBase implements OnInit, OnDestroy {

  partner : Partner | undefined;
  partnerSettings: Setting[] = [];
  sub: Subscription | undefined;
  sub2: Subscription | undefined;
  constructor(private route: ActivatedRoute,private router: Router, dialog: MatDialog,private partnerService:PartnersService) { super(dialog);}
  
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
            const partnerResolved: PartnerResolved = data['partnersDataResolver'];
            if(partnerResolved.error)
            {
                this.openDialog(partnerResolved.error);
                this.onBack();
            }
            if(partnerResolved.partner)
            {
                this.partner = partnerResolved.partner;
            }
        }
    );
}
  getPartner(partnerCode:string) {
    this.sub2 = this.partnerService.getPartner(partnerCode).subscribe(
      {
        next : partner => 
        {
            this.partner = <Partner>partner;
            console.log(this.partner);
            if(this.partner.settings)
            {
              for (let key in this.partner.settings) {
                let value = this.partner.settings[key];
                this.partnerSettings?.push({name : key, value: value});
              }    
            } 
        },
        error : (error : EntityTrackerError) => this.onSaveError(error)
      }
    );
  }   
  onBack(): void {
    this.router.navigate(['/partners'], 
    {
        queryParamsHandling : "preserve"
    });
}

}

Tengo esto:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { RouterTestingModule } from "@angular/router/testing";
import { PartnersDetailComponent } from './partners-detail.component';
import { MatDialogModule } from '@angular/material/dialog';
import { FormsModule } from '@angular/forms';
import { PartnersService } from '../partners.service';
import { of } from 'rxjs';

describe('PartnersDetailComponent', () => {
  let component: PartnersDetailComponent;
  let fixture: ComponentFixture<PartnersDetailComponent>;
  let mockService;
  
  beforeEach(async () => {
    mockService = jasmine.createSpyObj(['getPartner']);
    await TestBed.configureTestingModule({
      imports : [ MatDialogModule, FormsModule, RouterTestingModule],
      declarations: [ PartnersDetailComponent ],
      providers: [
        { provide: PartnersService, useValue: mockService }
      ]
    })
    .compileComponents();

    fixture = TestBed.createComponent(PartnersDetailComponent);
    component = fixture.componentInstance;
    mockService.getPartner.and.returnValue(of({}));
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });
});
