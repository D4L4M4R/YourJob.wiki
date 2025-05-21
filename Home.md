He optado por la opción 1:

<div class="row">
    <ng-container *ngIf="notes && notes.length>0">
        <ng-container *ngFor='let note of notes, let i=index'>
            <div>
                <pm-note-edit [index]="i"
                              [editing]="i === current_index"
                              (onEditItem)="editItem(i)"
                              (onDeleteItem)="deleteItem(i)"
                              [disabled]="disabled"
                              [ngClass]="!disabled?'col-md-12 col-lg-6':'col-4'">
                </pm-note-edit>
            </div>
        </ng-container>
    </ng-container>
    <ng-container *ngIf="!notes || notes.length==0">
        <div style="height:350px;"
             class="d-flex justify-content-center align-items-center">
            <h3 class="text-center text-danger fw-bold">
                <i class="bi bi-exclamation-triangle"></i>
                <div>No notes found.</div>
            </h3>
        </div>
    </ng-container>
</div>

import { Component, EventEmitter, Input, OnDestroy, OnInit, Output } from '@angular/core';
import { FormGroup } from '@angular/forms';
import { MatDialog } from '@angular/material/dialog';
import { Observable } from 'rxjs';
import { NoteDetail } from 'src/app/campaign-modification/campaign-detail';
import { ComponentBase } from 'src/app/core/componentBase';
import { FormStatus } from 'src/app/images-modification/ImagesModificationEntity';
import { ConfirmDialogSimplyComponent } from 'src/app/shared/confirm-dialog-simply/confirm-dialog-simply.component';

@Component({
  selector: 'pm-note-edit',
  templateUrl: './note-edit.component.html',
  styleUrls: ['./note-edit.component.css']
})
export class NoteEditComponent extends ComponentBase implements OnInit, OnDestroy {
  @Input() disabled: boolean = false;
  @Input() form!: FormGroup;

  @Output() onAddItem = new EventEmitter();
  @Output() onCancelEdit = new EventEmitter();
  @Output() onSaveItem = new EventEmitter<NoteDetail>();

  currentEditingItemId: string = "";

  status: FormStatus = FormStatus.Read;
  formStatus = FormStatus;

  constructor(dialog: MatDialog) {
    super(dialog);
  }

  ngOnInit(): void {

  }

  ngOnDestroy(): void {

  }

  onNoteAdding() {
    if (this.currentEditingItemId) {
      this.openConfirmDialog('There is a note under edition. Discard changes and add new note?', "Add new note").subscribe((response) => {
        if (response) {
          this.onAddItem.next(null);
        }
      });
    }
    else {
      this.onAddItem.next(null);
    }
  }

  private openConfirmDialog(message: string, textButtonAccept: string, showNoButton: boolean = true): Observable<boolean> {
    const dialogRef = this.dialog.open(ConfirmDialogSimplyComponent, {
      width: '250px',
      data: { title: 'Confirm', message, textButtonAccept, showNoButton }
    });

    return dialogRef.afterClosed();
  }
}

Y me sigue dando los mismos errores:

Error: src/app/campaign-modification/notes-modification/notes-orchestrator/notes-list/notes-list.component.html:5:31 - error NG8002: Can't bind to 'index' since it isn't a known property of 'pm-note-edit'.
1. If 'pm-note-edit' is an Angular component and it has 'index' input, then verify that it is part of this module.
2. If 'pm-note-edit' is a Web Component then add 'CUSTOM_ELEMENTS_SCHEMA' to the '@NgModule.schemas' of this component to suppress this message.      
3. To allow any property add 'NO_ERRORS_SCHEMA' to the '@NgModule.schemas' of this component.

5                 <pm-note-edit [index]="i"
                                ~~~~~~~~~~~

  src/app/campaign-modification/notes-modification/notes-orchestrator/notes-list/notes-list.component.ts:12:16
    12   templateUrl: './notes-list.component.html',
                      ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    Error occurs in the template of component NotesListComponent.


Error: src/app/campaign-modification/notes-modification/notes-orchestrator/notes-list/notes-list.component.html:6:31 - error NG8002: Can't bind to 'editing' since it isn't a known property of 'pm-note-edit'.
1. If 'pm-note-edit' is an Angular component and it has 'editing' input, then verify that it is part of this module.
2. If 'pm-note-edit' is a Web Component then add 'CUSTOM_ELEMENTS_SCHEMA' to the '@NgModule.schemas' of this component to suppress this message.      
3. To allow any property add 'NO_ERRORS_SCHEMA' to the '@NgModule.schemas' of this component.

6                               [editing]="i === current_index"
                                ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

  src/app/campaign-modification/notes-modification/notes-orchestrator/notes-list/notes-list.component.ts:12:16
    12   templateUrl: './notes-list.component.html',
                      ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    Error occurs in the template of component NotesListComponent.




× Failed to compile.
✔ Browser application bundle generation complete.



49 unchanged chunks

Build at: 2025-05-21T11:01:44.138Z - Hash: efec9ab08afacc95 - Time: 1090ms

Error: src/app/campaign-modification/notes-modification/notes-orchestrator/notes-list/notes-list.component.html:5:31 - error NG8002: Can't bind to 'index' since it isn't a known property of 'pm-note-edit'.
1. If 'pm-note-edit' is an Angular component and it has 'index' input, then verify that it is part of this module.
2. If 'pm-note-edit' is a Web Component then add 'CUSTOM_ELEMENTS_SCHEMA' to the '@NgModule.schemas' of this component to suppress this message.      
3. To allow any property add 'NO_ERRORS_SCHEMA' to the '@NgModule.schemas' of this component.

5                 <pm-note-edit [index]="i"
                                ~~~~~~~~~~~

  src/app/campaign-modification/notes-modification/notes-orchestrator/notes-list/notes-list.component.ts:12:16
    12   templateUrl: './notes-list.component.html',
                      ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    Error occurs in the template of component NotesListComponent.


Error: src/app/campaign-modification/notes-modification/notes-orchestrator/notes-list/notes-list.component.html:6:31 - error NG8002: Can't bind to 'editing' since it isn't a known property of 'pm-note-edit'.
1. If 'pm-note-edit' is an Angular component and it has 'editing' input, then verify that it is part of this module.
2. If 'pm-note-edit' is a Web Component then add 'CUSTOM_ELEMENTS_SCHEMA' to the '@NgModule.schemas' of this component to suppress this message.      
3. To allow any property add 'NO_ERRORS_SCHEMA' to the '@NgModule.schemas' of this component.

6                               [editing]="i === current_index"
                                ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

  src/app/campaign-modification/notes-modification/notes-orchestrator/notes-list/notes-list.component.ts:12:16
    12   templateUrl: './notes-list.component.html',
                      ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    Error occurs in the template of component NotesListComponent.




× Failed to compile.