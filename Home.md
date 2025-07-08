Ahora este componente:

import { Component, Inject } from '@angular/core';
import { MatDialogRef, MAT_DIALOG_DATA, MatDialogModule } from '@angular/material/dialog';
import { SimpleDialogComponent } from '../simple-dialog/simple-dialog.component';
import { MatButtonModule } from '@angular/material/button';
import { ResumeApiCallsDialogEntity } from './resume-api-calls-dialog-entity';
import { CommonModule } from '@angular/common';
import { EnumStatusApiCall } from 'src/app/enums/enumStatusApiCall';

@Component({
  selector: 'pm-resume-api-calls-dialog',
  templateUrl: './resume-api-calls-dialog.component.html',
  styleUrls: ['./resume-api-calls-dialog.component.css'],
  standalone: true,
  imports: [MatDialogModule, MatButtonModule, CommonModule],
})
export class ResumeApiCallsDialogComponent {
  constructor(public dialogRef: MatDialogRef<SimpleDialogComponent>,
    @Inject(MAT_DIALOG_DATA) public data: ResumeApiCallsDialogEntity) { }

  EnumStatusApiCall = EnumStatusApiCall;
}


Esto es lo que tengo:

import { ComponentFixture, TestBed } from '@angular/core/testing';

import { ResumeApiCallsDialogComponent } from './resume-api-calls-dialog.component';
import { MAT_DIALOG_DATA,  MatDialogRef } from '@angular/material/dialog';

describe('ResumeApiCallsDialogComponent', () => {
  let component: ResumeApiCallsDialogComponent;
  let fixture: ComponentFixture<ResumeApiCallsDialogComponent>;

  beforeEach(() => {
    TestBed.configureTestingModule({
      declarations: [],
      providers: [
        {
          provide: MatDialogRef,
          useValue:{close: jasmine.createSpy('close')}
        },
        {
          provide: MAT_DIALOG_DATA,
          useValue:{}
        }
      ],
    });
    fixture = TestBed.createComponent(ResumeApiCallsDialogComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });
});
