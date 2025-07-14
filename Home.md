Ahora este:

import { Component, OnDestroy, OnInit } from '@angular/core';
import { Partner } from '../partner';
import { PaginationInfo } from 'src/app/core/common';
import { PartnersService } from '../partners.service';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { SimpleDialogComponent } from 'src/app/shared/simple-dialog/simple-dialog.component';
import { MatDialog } from '@angular/material/dialog';
import { Subscription } from 'rxjs';
import { ComponentBase } from 'src/app/core/componentBase';

@Component({
  selector: 'pm-partners-list',
  templateUrl: './partners-list.component.html'
})
export class PartnersListComponent extends ComponentBase implements OnInit, OnDestroy {

  partners: Partner[] | undefined;
  paginatedInfo: PaginationInfo | undefined;
  sub: Subscription | undefined;
  sub2: Subscription | undefined;

  constructor(dialog: MatDialog, private partnerService: PartnersService) {
    super(dialog);
  }
  
  ngOnDestroy(): void {
    if (this.sub)
      this.sub.unsubscribe();
    if (this.sub2)
      this.sub2.unsubscribe();
  }

  ngOnInit(): void {
    this.getPartners();
  }

  getPartners() {
    this.sub = this.partnerService.getPartners().subscribe(
      {
        next: partners => {
          this.partners = <Partner[]>partners;
        },
        error: (error: EntityTrackerError) => this.onSaveError(error)
      }
    );
  }
  deletePartner(name: string, code: string) {
    if (code === '' || code === undefined) {
      // Don't delete, it was never saved.
      this.getPartners();
    } else {
      if (confirm(`Really delete the partner: ${name}?`)) {
        this.sub2 = this.partnerService.deletePartner(code).subscribe(
          {
            next: () => { this.getPartners(); this.openDialog(`Partner ${name} deleted correctly`) },
            error: (error: EntityTrackerError) => this.onSaveError(error)
          }
        );
      }
    }
  }

}

De aquí sólo el método deletePartner.

Ya tengo esto:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { PartnersListComponent } from './partners-list.component';
import { MatDialogModule } from '@angular/material/dialog';
import { FormsModule } from '@angular/forms';
import { PartnersService } from '../partners.service';
import { of } from 'rxjs';
import { RouterTestingModule } from '@angular/router/testing';

describe('PartnersListComponent', () => {
  let component: PartnersListComponent;
  let fixture: ComponentFixture<PartnersListComponent>;
  let mockService;

  beforeEach(async () => {
    mockService = jasmine.createSpyObj(['getPartners']);

    await TestBed.configureTestingModule({
      imports : [ MatDialogModule, FormsModule,RouterTestingModule],
      declarations: [ PartnersListComponent],
      providers: [
        { provide: PartnersService, useValue: mockService }
      ]
    })
    .compileComponents();
    
    fixture = TestBed.createComponent(PartnersListComponent);
    component = fixture.componentInstance;
    mockService.getPartners.and.returnValue(of([]));
    //OnInit
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });
});
