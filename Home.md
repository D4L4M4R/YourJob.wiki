import { ComponentFixture, TestBed } from '@angular/core/testing';
import { NotesOrchestratorComponent } from './notes-orchestrator.component';
import { NO_ERRORS_SCHEMA } from '@angular/core';
import { ReactiveFormsModule } from '@angular/forms';
import { MatDialog } from '@angular/material/dialog';
import { of, Subject } from 'rxjs';
import { ActivatedRoute } from '@angular/router';
import { FormStatus } from 'src/app/images-modification/ImagesModificationEntity';
import { NoteDetail } from '../../campaign-detail';

// ==== DUMMY SERVICE (spy) ====
class NoteModificationServiceSpy {
  // métodos espiados
  getCampaignNotes = jasmine.createSpy('getCampaignNotes');
  addNote = jasmine.createSpy('addNote');
  updateNote = jasmine.createSpy('updateNote');
  deleteNote = jasmine.createSpy('deleteNote');
  getNote = jasmine.createSpy('getNote');
  setFormStatus = jasmine.createSpy('setFormStatus');
  setCurrentNote = jasmine.createSpy('setCurrentNote');

  // observable de estado
  private _formStatus$ = new Subject<FormStatus>();
  formStatusAction$ = this._formStatus$.asObservable();
  emitStatus(s: FormStatus) { this._formStatus$.next(s); }
}

// ==== UTILES DE DATOS ====
const sampleNotes: NoteDetail[] = [
  { id: 1, date: new Date(), isPersonal: false, user: 'u1', content: 'n1' },
  { id: 2, date: new Date(), isPersonal: true, user: 'u2', content: 'n2' },
];

describe('NotesOrchestratorComponent', () => {
  let component: NotesOrchestratorComponent;
  let fixture: ComponentFixture<NotesOrchestratorComponent>;

  let dialogSpy: jasmine.SpyObj<MatDialog>;
  let noteServiceSpy: NoteModificationServiceSpy;

  // ActivatedRoute con parent.data -> resolvedData con id/country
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

  beforeEach(async () => {
    dialogSpy = jasmine.createSpyObj('MatDialog', ['open']);
    // por defecto, cualquier confirmación devuelve "aceptar"
    dialogSpy.open.and.returnValue({ afterClosed: () => of(true) } as any);

    noteServiceSpy = new NoteModificationServiceSpy();
    // respuestas por defecto
    noteServiceSpy.getCampaignNotes.and.returnValue(of(sampleNotes));
    noteServiceSpy.addNote.and.callFake((_cid: string, _own: string, n: NoteDetail) =>
      of({ ...n, id: 999 })
    );
    noteServiceSpy.updateNote.and.returnValue(of(void 0));
    noteServiceSpy.deleteNote.and.returnValue(of(void 0));
    noteServiceSpy.getNote.and.callFake((_cid: string, id: number) =>
      of({ id, date: new Date(), isPersonal: false, user: 'detail-user', content: 'detail' } as NoteDetail)
    );

    await TestBed.configureTestingModule({
      declarations: [NotesOrchestratorComponent],
      imports: [ReactiveFormsModule],
      providers: [
        { provide: MatDialog, useValue: dialogSpy },
        { provide: ActivatedRoute, useValue: routeMock },
        { provide: (NotesOrchestratorComponent as any).ɵprov?.token ?? 'NoteModificationService', useValue: noteServiceSpy },
        // En Angular clásico, exporta el servicio real. Si lo tienes en ruta relativa:
        { provide: (require('../note-modification.service') as any).NoteModificationService, useValue: noteServiceSpy },
      ],
      schemas: [NO_ERRORS_SCHEMA],
    }).compileComponents();

    fixture = TestBed.createComponent(NotesOrchestratorComponent);
    component = fixture.componentInstance;
    fixture.detectChanges(); // ejecuta ngOnInit
  });

  it('should create and initialize form + route data + notes', () => {
    expect(component).toBeTruthy();
    expect(component.parentForm).toBeDefined();
    expect(component.campaignId).toBe('CID-1');
    expect(component.ownerCountryCode).toBe('ES');
    expect(noteServiceSpy.getCampaignNotes).toHaveBeenCalledWith('CID-1', 'ES');
    expect(component.notes.length).toBe(2);
  });

  it('should react to formStatusAction$ emissions', () => {
    expect(component.status).toBe(FormStatus.Read); // valor inicial
    noteServiceSpy.emitStatus(FormStatus.Edit);
    expect(component.status).toBe(FormStatus.Edit);
    noteServiceSpy.emitStatus(FormStatus.New);
    expect(component.status).toBe(FormStatus.New);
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
    component.campaignId = 'CID-1';
    component.ownerCountryCode = 'ES';
    component.status = FormStatus.New;

    const newNote: NoteDetail = {
      id: 0,
      date: new Date(),
      isPersonal: false,
      user: 'new',
      content: 'content'
    };

    expect(component.notes.length).toBe(2);
    component.saveItem(newNote);

    expect(noteServiceSpy.addNote).toHaveBeenCalledWith('CID-1', 'ES', newNote);
    // se empuja el devuelto (id 999)
    expect(component.notes.some(n => n.id === 999)).toBeTrue();
    expect(noteServiceSpy.setFormStatus).toHaveBeenCalledWith(FormStatus.Read);
    expect(noteServiceSpy.setCurrentNote).toHaveBeenCalledWith(undefined);
  });

  it('saveItem() in Edit status updates note and resets status', () => {
    component.campaignId = 'CID-1';
    component.ownerCountryCode = 'ES';
    component.notes = JSON.parse(JSON.stringify(sampleNotes)); // copia
    component.status = FormStatus.Edit;

    const edited: NoteDetail = { ...component.notes[1], content: 'UPDATED!' };

    component.saveItem(edited);

    expect(noteServiceSpy.updateNote).toHaveBeenCalledWith('CID-1', edited.id!, 'ES', edited);
    const updated = component.notes.find(n => n.id === edited.id)!;
    expect(updated.content).toBe('UPDATED!');
    expect(noteServiceSpy.setFormStatus).toHaveBeenCalledWith(FormStatus.Read);
    expect(noteServiceSpy.setCurrentNote).toHaveBeenCalledWith(undefined);
  });

  it('editItem() enters edit mode directly when not New/Edit', () => {
    component.notes = JSON.parse(JSON.stringify(sampleNotes));
    component.status = FormStatus.Read;

    component.editItem(1);

    expect(noteServiceSpy.setFormStatus).toHaveBeenCalledWith(FormStatus.Edit);
    expect(noteServiceSpy.setCurrentNote).toHaveBeenCalledWith({ index: 1, data: component.notes[1] });
  });

  it('editItem() when already in Edit and different index asks confirm and sets editing on accept', () => {
    component.notes = JSON.parse(JSON.stringify(sampleNotes));
    component.status = FormStatus.Edit;
    (component as any).current_index = 0;

    dialogSpy.open.calls.reset();
    component.editItem(1);

    expect(dialogSpy.open).toHaveBeenCalled(); // se abrió confirm
    expect(noteServiceSpy.setFormStatus).toHaveBeenCalledWith(FormStatus.Edit);
    expect(noteServiceSpy.setCurrentNote).toHaveBeenCalledWith({ index: 1, data: component.notes[1] });
  });

  it('viewNote() fetches note and sets it as current (when in Read)', () => {
    component.campaignId = 'CID-1';
    component.ownerCountryCode = 'ES';
    component.notes = JSON.parse(JSON.stringify(sampleNotes));
    component.status = FormStatus.Read;

    component.viewNote(0);

    expect(noteServiceSpy.getNote).toHaveBeenCalledWith('CID-1', 1, 'ES');
    expect(noteServiceSpy.setFormStatus).toHaveBeenCalledWith(FormStatus.Read);
    expect(noteServiceSpy.setCurrentNote).toHaveBeenCalledWith({
      index: 0,
      data: jasmine.objectContaining({ id: 1 })
    });
  });

  it('viewNote() when in Edit asks confirm and proceeds on accept', () => {
    component.campaignId = 'CID-1';
    component.ownerCountryCode = 'ES';
    component.notes = JSON.parse(JSON.stringify(sampleNotes));
    component.status = FormStatus.Edit;

    dialogSpy.open.calls.reset();
    component.viewNote(1);

    expect(dialogSpy.open).toHaveBeenCalled();
    expect(noteServiceSpy.getNote).toHaveBeenCalledWith('CID-1', 2, 'ES');
    expect(noteServiceSpy.setFormStatus).toHaveBeenCalledWith(FormStatus.Read);
    expect(noteServiceSpy.setCurrentNote).toHaveBeenCalledWith({
      index: 1,
      data: jasmine.objectContaining({ id: 2 })
    });
  });

  it('deleteItem() removes note and resets status', () => {
    component.campaignId = 'CID-1';
    component.ownerCountryCode = 'ES';
    component.notes = JSON.parse(JSON.stringify(sampleNotes));

    component.deleteItem(0);

    expect(noteServiceSpy.deleteNote).toHaveBeenCalledWith('CID-1', 1, 'ES', true);
    expect(component.notes.find(n => n.id === 1)).toBeUndefined();
    expect(noteServiceSpy.setFormStatus).toHaveBeenCalledWith(FormStatus.Read);
    expect(noteServiceSpy.setCurrentNote).toHaveBeenCalledWith(undefined);
  });

  it('ngOnDestroy() unsubscribes all existing subs safely', () => {
    const mkSub = { unsubscribe: jasmine.createSpy('unsubscribe') } as any;
    component['sub1'] = mkSub;
    component['subGet'] = mkSub;
    component['subAdd'] = mkSub;
    component['subDelete'] = mkSub;
    component['subUpdate'] = mkSub;
    component['subResolved'] = mkSub;

    component.ngOnDestroy();
    expect(mkSub.unsubscribe).toHaveBeenCalledTimes(6);
  });
});
