import { ComponentFixture, TestBed } from '@angular/core/testing';
import { NotesOrchestratorComponent } from './notes-orchestrator.component';
import { ReactiveFormsModule } from '@angular/forms';
import { MatDialog } from '@angular/material/dialog';
import { ActivatedRoute } from '@angular/router';
import { of, Subject, Subscription } from 'rxjs';
import { NO_ERRORS_SCHEMA } from '@angular/core';
import { FormStatus } from 'src/app/images-modification/ImagesModificationEntity';
import { NoteModificationService } from '../note-modification.service';
import { ConfirmDialogSimplyComponent } from 'src/app/shared/confirm-dialog-simply/confirm-dialog-simply.component';

// Un NoteDetail mínimo para pruebas
type NoteDetail = {
  id: number;
  date: string | Date;
  isPersonal: boolean;
  user: string;
  content: string;
};

describe('NotesOrchestratorComponent', () => {
  let component: NotesOrchestratorComponent;
  let fixture: ComponentFixture<NotesOrchestratorComponent>;

  // Spies
  let dialogSpy: jasmine.SpyObj<MatDialog>;
  let noteServiceSpy: jasmine.SpyObj<NoteModificationService>;

  // Sujeto para emular formStatusAction$
  let formStatus$: Subject<FormStatus>;

  const routeMock = {
    parent: {
      data: of({
        resolvedData: {
          campaignDetail: { id: 'CID-1', countrySource: 'ES' },
          error: null
        }
      })
    }
  };

  const sampleNotes: NoteDetail[] = [
    { id: 1, date: new Date(), isPersonal: false, user: 'u1', content: 'n1' },
    { id: 2, date: new Date(), isPersonal: true, user: 'u2', content: 'n2' }
  ];

  beforeEach(async () => {
    formStatus$ = new Subject<FormStatus>();

    dialogSpy = jasmine.createSpyObj('MatDialog', ['open']);
    // por defecto, cualquier confirm => true
    dialogSpy.open.and.returnValue({
      afterClosed: () => of(true)
    } as any);

    noteServiceSpy = jasmine.createSpyObj(
      'NoteModificationService',
      [
        'getCampaignNotes',
        'addNote',
        'updateNote',
        'deleteNote',
        'getNote',
        'setFormStatus',
        'setCurrentNote'
      ],
      {
        formStatusAction$: formStatus$.asObservable()
      }
    );

    // valores por defecto de peticiones del servicio
    noteServiceSpy.getCampaignNotes.and.returnValue(of(sampleNotes));
    noteServiceSpy.addNote.and.callFake((_cid, _owner, note: NoteDetail) => of({ ...note, id: 999 }));
    noteServiceSpy.updateNote.and.returnValue(of(void 0));
    noteServiceSpy.deleteNote.and.returnValue(of(void 0));
    noteServiceSpy.getNote.and.callFake((_cid, id: number) =>
      of({ id, date: new Date(), isPersonal: false, user: 'ux', content: 'detail' })
    );

    await TestBed.configureTestingModule({
      declarations: [NotesOrchestratorComponent],
      imports: [ReactiveFormsModule],
      providers: [
        { provide: MatDialog, useValue: dialogSpy },
        { provide: NoteModificationService, useValue: noteServiceSpy },
        { provide: ActivatedRoute, useValue: routeMock }
      ],
      // Evita errores de template por componentes/directivas ajenas
      schemas: [NO_ERRORS_SCHEMA]
    }).compileComponents();

    fixture = TestBed.createComponent(NotesOrchestratorComponent);
    component = fixture.componentInstance;
    fixture.detectChanges(); // dispara ngOnInit
  });

  it('should create and initialize form + route data + notes', () => {
    expect(component).toBeTruthy();
    // initForm
    expect(component.parentForm).toBeDefined();
    expect(component.parentForm.get('content')?.validator).toBeTruthy();

    // ngOnInit => campaignId y ownerCountryCode
    expect(component.campaignId).toBe('CID-1');
    expect(component.ownerCountryCode).toBe('ES');

    // getCampaignNotes suscrito y aplicado
    expect(noteServiceSpy.getCampaignNotes).toHaveBeenCalledWith('CID-1', 'ES');
    expect(component.notes.length).toBe(2);
  });

  it('should react to formStatusAction$ emissions', () => {
    expect(component.status).toBe(FormStatus.Read); // estado inicial
    formStatus$.next(FormStatus.New);
    expect(component.status).toBe(FormStatus.New);
    formStatus$.next(FormStatus.Edit);
    expect(component.status).toBe(FormStatus.Edit);
  });

  it('addItem() sets New status and current note index -1', () => {
    component.addItem();
    expect(noteServiceSpy.setFormStatus).toHaveBeenCalledWith(FormStatus.New);
    expect(noteServiceSpy.setCurrentNote).toHaveBeenCalledWith({ index: -1, data: undefined });
  });

  it('cancelEdit() sets Read status and clears current note', () => {
    component.cancelEdit();
    expect(noteServiceSpy.setFormStatus).toHaveBeenCalledWith(FormStatus.Read);
    expect(noteServiceSpy.setCurrentNote).toHaveBeenCalledWith(undefined);
  });

  it('saveItem() in New status pushes created note and resets status', () => {
    component.status = FormStatus.New;
    const newNote: NoteDetail = {
      id: 0,
      date: new Date(),
      isPersonal: false,
      user: 'new',
      content: 'content'
    };

    const prevLen = component.notes.length;
    component.saveItem(newNote);

    expect(noteServiceSpy.addNote).toHaveBeenCalledWith('CID-1', 'ES', newNote);
    expect(component.notes.length).toBe(prevLen + 1);
    // Se fuerza a Read y borra selección
    expect(noteServiceSpy.setFormStatus).toHaveBeenCalledWith(FormStatus.Read);
    expect(noteServiceSpy.setCurrentNote).toHaveBeenCalledWith(undefined);
  });

  it('saveItem() in Edit status updates note and resets status', () => {
    // Prepara listado con una nota a actualizar
    const toUpdate: NoteDetail = { id: 2, date: new Date(), isPersonal: true, user: 'u2', content: 'n2' };
    component.notes = [sampleNotes[0], toUpdate];
    component.status = FormStatus.Edit;

    const updated: NoteDetail = { ...toUpdate, content: 'UPDATED!' };
    component.saveItem(updated);

    expect(noteServiceSpy.updateNote).toHaveBeenCalledWith('CID-1', 2, 'ES', updated);
    expect(component.notes[1].content).toBe('UPDATED!');
    expect(noteServiceSpy.setFormStatus).toHaveBeenCalledWith(FormStatus.Read);
    expect(noteServiceSpy.setCurrentNote).toHaveBeenCalledWith(undefined);
  });

  it('editItem() enters edit mode directly when not New/Edit', () => {
    component.status = FormStatus.Read;
    component.notes = [...sampleNotes];

    component.editItem(1);
    expect(component['current_index']).toBe(1);
    expect(noteServiceSpy.setFormStatus).toHaveBeenCalledWith(FormStatus.Edit);
    expect(noteServiceSpy.setCurrentNote).toHaveBeenCalledWith({ index: 1, data: sampleNotes[1] });
  });

  it('editItem() when already in Edit and different index asks confirm and sets editing on accept', () => {
    component.status = FormStatus.Edit;
    component['current_index'] = 0;
    component.notes = [...sampleNotes];

    // confirm = true (por defecto en beforeEach)
    component.editItem(1);

    expect(dialogSpy.open).toHaveBeenCalledWith(ConfirmDialogSimplyComponent, jasmine.any(Object));
    expect(component['current_index']).toBe(1);
    expect(noteServiceSpy.setFormStatus).toHaveBeenCalledWith(FormStatus.Edit);
    expect(noteServiceSpy.setCurrentNote).toHaveBeenCalledWith({ index: 1, data: sampleNotes[1] });
  });

  it('editItem() when New asks confirm and does NOT change on cancel', () => {
    component.status = FormStatus.New;
    component.notes = [...sampleNotes];

    // Simula cancelar
    (dialogSpy.open as jasmine.Spy).and.returnValue({ afterClosed: () => of(false) } as any);

    component.editItem(0);
    expect(component['current_index']).not.toBe(0);
  });

  it('viewNote() fetches note and sets it as current (when in Read)', () => {
    component.status = FormStatus.Read;
    component.notes = [...sampleNotes];

    component.viewNote(0);

    expect(noteServiceSpy.getNote).toHaveBeenCalledWith('CID-1', 1, 'ES');
    expect(noteServiceSpy.setFormStatus).toHaveBeenCalledWith(FormStatus.Read);
    expect(noteServiceSpy.setCurrentNote).toHaveBeenCalledWith({
      index: 0,
      data: jasmine.objectContaining({ id: 1 })
    });
    expect(component['current_index']).toBe(-1);
  });

  it('viewNote() when in Edit asks confirm and proceeds on accept', () => {
    component.status = FormStatus.Edit;
    component.notes = [...sampleNotes];

    component.viewNote(1);
    expect(dialogSpy.open).toHaveBeenCalled();
    expect(noteServiceSpy.getNote).toHaveBeenCalledWith('CID-1', 2, 'ES');
  });

  it('deleteItem() removes note and resets status', () => {
    component.campaignId = 'CID-1';
    component.ownerCountryCode = 'ES';
    component.notes = [...sampleNotes];

    component.deleteItem(0);

    expect(noteServiceSpy.deleteNote).toHaveBeenCalledWith('CID-1', 1, 'ES', true);
    expect(component.notes.find(n => n.id === 1)).toBeUndefined();
    expect(noteServiceSpy.setFormStatus).toHaveBeenCalledWith(FormStatus.Read);
    expect(noteServiceSpy.setCurrentNote).toHaveBeenCalledWith(undefined);
  });

  it('ngOnDestroy() unsubscribes all if present', () => {
    const mockSub = jasmine.createSpyObj<Subscription>('Subscription', ['unsubscribe']) as any;

    // Fuerza todas las suscripciones
    component['sub1'] = mockSub;
    component['subGet'] = mockSub;
    component['subAdd'] = mockSub;
    component['subDelete'] = mockSub;
    component['subUpdate'] = mockSub;
    component['subResolved'] = mockSub;

    component.ngOnDestroy();

    expect(mockSub.unsubscribe).toHaveBeenCalledTimes(6);
  });
});
