Necesito cubrir el 80% de este:

import { Component, OnDestroy, OnInit } from '@angular/core';
import { FormBuilder, FormGroup, Validators } from '@angular/forms';
import { MatDialog } from '@angular/material/dialog';
import { NoteDetail } from '../../campaign-detail';
import { NoteModificationService } from '../note-modification.service';
import { FormStatus } from 'src/app/images-modification/ImagesModificationEntity';
import { Observable, Subscription } from 'rxjs';
import { ComponentBase } from 'src/app/core/componentBase';
import { ActivatedRoute } from '@angular/router';
import { ConfirmDialogSimplyComponent } from 'src/app/shared/confirm-dialog-simply/confirm-dialog-simply.component';
import { CampaignDetailResolved } from 'src/app/campaignsSearcher/detail/CampaignDetailViewModel';

@Component({
  selector: 'pm-notes-orchestrator',
  templateUrl: './notes-orchestrator.component.html',
  styleUrls: ['./notes-orchestrator.component.css']
})
export class NotesOrchestratorComponent extends ComponentBase implements OnInit, OnDestroy {  
  status: FormStatus = FormStatus.Read;
  disabled = false;
  campaignId: string = "";
  ownerCountryCode: string = "";
  current_index: number = -1;
  notes: NoteDetail[] = [];
  private sub1: Subscription | undefined;
  private subGet: Subscription | undefined;
  private subAdd: Subscription | undefined;
  private subDelete: Subscription | undefined;
  private subUpdate: Subscription | undefined;
  private subResolved: Subscription | undefined;
  campaignDetailResolved: CampaignDetailResolved | undefined;
  parentForm!: FormGroup;
  
  constructor(
    private fb: FormBuilder,
    private route: ActivatedRoute,
    private noteModificationService: NoteModificationService,
    dialog: MatDialog) {  
      super(dialog);
    this.initForm();
  }

  ngOnDestroy(): void {
    if (this.sub1)
      this.sub1.unsubscribe();
    if (this.subGet)
      this.subGet.unsubscribe();
    if (this.subAdd)
      this.subAdd.unsubscribe();
    if (this.subDelete)
      this.subDelete.unsubscribe();
    if (this.subUpdate)
      this.subUpdate.unsubscribe();
    if (this.subResolved)
      this.subResolved.unsubscribe();
  }
 
   initForm(): void {
    this.parentForm = this.fb.group({
      id: [null],
      date: [null],
      isPersonal: false,
      user: [null],
      content: [null, [Validators.required]]
    });
  }

  ngOnInit(): void {  
      this.subResolved = this.route.parent!.data.subscribe(data => {
        this.campaignDetailResolved = data['resolvedData'] as CampaignDetailResolved;
        if (this.campaignDetailResolved.error) {
          this.openDialog(this.campaignDetailResolved.error);
        }
        else
        {
          this.campaignId = this.campaignDetailResolved?.campaignDetail?.id ?? '';
          this.ownerCountryCode = this.campaignDetailResolved?.campaignDetail?.countrySource ?? '';
        }
      });

    this.noteModificationService.formStatusAction$.subscribe({
      next: (data) => {
        this.status = data;
      },
      error: (err) => {
        console.error('Error retrieving campaign notes');
        return;
      }
    });

    this.subGet = this.noteModificationService.getCampaignNotes(this.campaignId, this.ownerCountryCode)
      .subscribe({
        next: (data) => {
          if (this.isNoteDetailArray(data))
            this.notes = data;
        },
        error: (err) => {
          console.error('Error retrieving campaign notes');
          return;
        }
      });
  } 
  addItem(): void {
    this.noteModificationService.setFormStatus(FormStatus.New);
    this.noteModificationService.setCurrentNote({ index: -1, data: undefined });
  }

  cancelEdit(): void {
    this.noteModificationService.setFormStatus(FormStatus.Read);
    this.noteModificationService.setCurrentNote(undefined);
  }

  saveItem(noteData: NoteDetail): void {
    if (this.status === FormStatus.New) {
      this.parentForm.setValue(noteData);
      this.subAdd = this.noteModificationService.addNote(this.campaignId, this.ownerCountryCode, noteData)
        .subscribe({
          next: (createdNote) => {
            //Get the note inserted in the API
            if (this.isNoteDetail(createdNote)) {
              this.notes.push(createdNote);
            }
          },
          error: (err) => {
            console.error('Error retrieving created note');
            return;
          }
        });
    }
    else if (this.status === FormStatus.Edit) {
      this.parentForm.setValue(noteData);
      const pos = this.notes.findIndex(x => x.id === noteData.id);

      if (pos > -1) {
        this.subUpdate = this.noteModificationService.updateNote(this.campaignId, noteData.id!, this.ownerCountryCode, noteData)
          .subscribe({
            next: () => {
              this.notes[pos] = noteData;
            },
            error: (err) => {
              console.error('Error retrieving created note');
              return;
            }
          });
      }
    }
    this.noteModificationService.setFormStatus(FormStatus.Read);
    this.noteModificationService.setCurrentNote(undefined);
  }

  editItem(index: number): void {
    if (this.status == FormStatus.Edit && this.current_index !== index) {
      this.openGenericConfirmDialog('There is another note under edition. Discard changes and edit this note?', "Edit this note").subscribe((response) => {
        if (response) {
          this.setEditing(index);
        }
      });
    }
    else {
      if (this.status == FormStatus.New) {
        this.openGenericConfirmDialog('You are adding a note. Discard changes and edit this note?', "Edit this note").subscribe((response) => {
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

  viewNote(index: number): void {
    if (this.status == FormStatus.Edit) {
      this.openGenericConfirmDialog('There is a note under edition. Discard changes and view this note?', "View this note").subscribe((response) => {
        if (response) {
          this.setViewNote(index);
        }
      });
    }
    else {
      if (this.status == FormStatus.New) {
        this.openGenericConfirmDialog('You are adding a note. Discard changes and view this note?', "View this note").subscribe((response) => {
          if (response) {
            this.setViewNote(index);
          }
        });
      }
      else {
        this.setViewNote(index);
      }
    }
  }

  deleteItem(index: number): void {
    const deletingNote = this.notes[index];

    if (this.campaignId && deletingNote && deletingNote.id) {
      this.subDelete = this.noteModificationService.deleteNote(this.campaignId, deletingNote.id!, this.ownerCountryCode, true)
        .subscribe({
          next: () => {
            this.notes.splice(index, 1);
          },
          error: (err) => {
            console.error('Error deleting note');
            return;
          }
        });
    }

    this.noteModificationService.setFormStatus(FormStatus.Read);
    this.noteModificationService.setCurrentNote(undefined);
  }

  private setEditing(index: number): void {
    const editingNote = this.notes[index];
    this.parentForm.setValue(editingNote);
    this.current_index = index;

    this.noteModificationService.setFormStatus(FormStatus.Edit);
    this.noteModificationService.setCurrentNote({ index: index, data: editingNote });
  }

  private setViewNote(index: number): void {
    const viewNote = this.notes[index];

    if (viewNote && viewNote.id) {
      this.subGet = this.noteModificationService.getNote(this.campaignId, viewNote.id, this.ownerCountryCode)
        .subscribe({
          next: (data) => {
            if (this.isNoteDetail(data)) {
              this.noteModificationService.setFormStatus(FormStatus.Read);
              this.noteModificationService.setCurrentNote({ index: index, data: data });
              this.current_index = -1;
            }
          },
          error: (err) => {
            console.error('Error retrieving campaign notes');
            return;
          }
        });
    }
  }
  private openGenericConfirmDialog(message: string, textButtonAccept: string): Observable<boolean> {
    const dialogRef = this.dialog.open(ConfirmDialogSimplyComponent, {
      width: '250px',
      data: { title: 'Confirm', message, textButtonAccept }
    });

    return dialogRef.afterClosed();
  }

  private isNoteDetail(obj: any): obj is NoteDetail {
    return obj &&
      typeof obj.id === 'number' &&
      typeof obj.user === 'string' &&
      (typeof obj.date === 'string' || obj.date instanceof Date) &&
      typeof obj.isPersonal === 'boolean' &&
      typeof obj.content === 'string';
  }

  private isNoteDetailArray(value: any): value is NoteDetail[] {
    return Array.isArray(value) && value.every(this.isNoteDetail);
  }
}


Y esto es lo que tengo, por si sirve de algo:

import { ComponentFixture, TestBed } from '@angular/core/testing';

import { NotesOrchestratorComponent } from './notes-orchestrator.component';
import { DatePipe } from '@angular/common';
import { FormsModule } from '@angular/forms';
import { ActivatedRoute } from '@angular/router';
import { of } from 'rxjs';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { MSALInstanceFactory, MSALGuardConfigFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';

describe('NotesOrchestratorComponent', () => {
  let component: NotesOrchestratorComponent;
  let fixture: ComponentFixture<NotesOrchestratorComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [NotesOrchestratorComponent],
      imports: [FormsModule],
      providers: [ 
        DatePipe,     
        {
          provide: ActivatedRoute,
          useValue: {
            paramMap: of({ get: () => 'mockMarketplaceId' }),
            parent: {
              data: of({ resolvedData: { campaignDetail: {}, error: null } })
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
        provideHttpClientTesting()
      ]
    })
    .compileComponents();

    fixture = TestBed.createComponent(NotesOrchestratorComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });
});
