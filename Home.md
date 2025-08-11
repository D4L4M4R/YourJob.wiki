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

  [NotesOrchestratorComponent](http://localhost:9876/context.html?spec=NotesOrchestratorComponent) > [viewNote() when in Edit asks confirm and proceeds on accept](http://localhost:9876/context.html?spec=NotesOrchestratorComponent%20viewNote()%20when%20in%20Edit%20asks%20confirm%20and%20proceeds%20on%20accept)
Expected spy MatDialog.open to have been called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:240:28)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected spy NoteModificationService.getNote to have been called with:
  [ 'CID-1', 2, 'ES' ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:241:36)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[NotesOrchestratorComponent](http://localhost:9876/context.html?spec=NotesOrchestratorComponent) > [should create and initialize form + route data + notes](http://localhost:9876/context.html?spec=NotesOrchestratorComponent%20should%20create%20and%20initialize%20form%20%2B%20route%20data%20%2B%20notes)
Expected '' to be 'CID-1'.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:124:34)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected '' to be 'ES'.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:125:40)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected spy NoteModificationService.getCampaignNotes to have been called with:
  [ 'CID-1', 'ES' ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:127:45)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected 0 to be 2.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:128:36)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[NotesOrchestratorComponent](http://localhost:9876/context.html?spec=NotesOrchestratorComponent) > [viewNote() fetches note and sets it as current (when in Read)](http://localhost:9876/context.html?spec=NotesOrchestratorComponent%20viewNote()%20fetches%20note%20and%20sets%20it%20as%20current%20(when%20in%20Read))
Expected spy NoteModificationService.getNote to have been called with:
  [ 'CID-1', 1, 'ES' ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:226:36)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected spy NoteModificationService.setFormStatus to have been called with:
  [ 0 ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:227:42)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected spy NoteModificationService.setCurrentNote to have been called with:
  [ Object({ index: 0, data: <jasmine.objectContaining(Object({ id: 1 }))> }) ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:228:43)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[NotesOrchestratorComponent](http://localhost:9876/context.html?spec=NotesOrchestratorComponent) > [should react to formStatusAction$ emissions](http://localhost:9876/context.html?spec=NotesOrchestratorComponent%20should%20react%20to%20formStatusAction%24%20emissions)
Expected 0 to be 1.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:134:30)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected 0 to be 2.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:136:30)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[NotesOrchestratorComponent](http://localhost:9876/context.html?spec=NotesOrchestratorComponent) > [addItem() sets New status and current note index -1](http://localhost:9876/context.html?spec=NotesOrchestratorComponent%20addItem()%20sets%20New%20status%20and%20current%20note%20index%20-1)
Expected spy NoteModificationService.setFormStatus to have been called with:
  [ 1 ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:141:42)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected spy NoteModificationService.setCurrentNote to have been called with:
  [ Object({ index: -1, data: undefined }) ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:142:43)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[NotesOrchestratorComponent](http://localhost:9876/context.html?spec=NotesOrchestratorComponent) > [editItem() when already in Edit and different index asks confirm and sets editing on accept](http://localhost:9876/context.html?spec=NotesOrchestratorComponent%20editItem()%20when%20already%20in%20Edit%20and%20different%20index%20asks%20confirm%20and%20sets%20editing%20on%20accept)
Expected spy MatDialog.open to have been called with:
  [ Function, <jasmine.any(Object)> ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:204:28)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected 0 to be 1.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:205:40)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected spy NoteModificationService.setFormStatus to have been called with:
  [ 2 ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:206:42)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected spy NoteModificationService.setCurrentNote to have been called with:
  [ Object({ index: 1, data: Object({ id: 2, date: Date(Mon Aug 11 2025 12:57:14 GMT+0200 (hora de verano de Europa central)), isPersonal: true, user: 'u2', content: 'n2' }) }) ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:207:43)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[NotesOrchestratorComponent](http://localhost:9876/context.html?spec=NotesOrchestratorComponent) > [deleteItem() removes note and resets status](http://localhost:9876/context.html?spec=NotesOrchestratorComponent%20deleteItem()%20removes%20note%20and%20resets%20status)
Expected spy NoteModificationService.deleteNote to have been called with:
  [ 'CID-1', 1, 'ES', true ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:251:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected Object({ id: 1, date: Date(Mon Aug 11 2025 12:57:14 GMT+0200 (hora de verano de Europa central)), isPersonal: false, user: 'u1', content: 'n1' }) to be undefined.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:252:51)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected spy NoteModificationService.setFormStatus to have been called with:
  [ 0 ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:253:42)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected spy NoteModificationService.setCurrentNote to have been called with:
  [ undefined ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:254:43)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[NotesOrchestratorComponent](http://localhost:9876/context.html?spec=NotesOrchestratorComponent) > [cancelEdit() sets Read status and clears current note](http://localhost:9876/context.html?spec=NotesOrchestratorComponent%20cancelEdit()%20sets%20Read%20status%20and%20clears%20current%20note)
Expected spy NoteModificationService.setFormStatus to have been called with:
  [ 0 ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:147:42)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected spy NoteModificationService.setCurrentNote to have been called with:
  [ undefined ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:148:43)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[NotesOrchestratorComponent](http://localhost:9876/context.html?spec=NotesOrchestratorComponent) > [saveItem() in New status pushes created note and resets status](http://localhost:9876/context.html?spec=NotesOrchestratorComponent%20saveItem()%20in%20New%20status%20pushes%20created%20note%20and%20resets%20status)
Expected spy NoteModificationService.addNote to have been called with:
  [ 'CID-1', 'ES', Object({ id: 0, date: Date(Mon Aug 11 2025 12:57:15 GMT+0200 (hora de verano de Europa central)), isPersonal: false, user: 'new', content: 'content' }) ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:164:36)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected 0 to be 1.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:165:36)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected spy NoteModificationService.setFormStatus to have been called with:
  [ 0 ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:167:42)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected spy NoteModificationService.setCurrentNote to have been called with:
  [ undefined ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:168:43)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[NotesOrchestratorComponent](http://localhost:9876/context.html?spec=NotesOrchestratorComponent) > [saveItem() in Edit status updates note and resets status](http://localhost:9876/context.html?spec=NotesOrchestratorComponent%20saveItem()%20in%20Edit%20status%20updates%20note%20and%20resets%20status)
Expected spy NoteModificationService.updateNote to have been called with:
  [ 'CID-1', 2, 'ES', Object({ id: 2, date: Date(Mon Aug 11 2025 12:57:15 GMT+0200 (hora de verano de Europa central)), isPersonal: true, user: 'u2', content: 'UPDATED!' }) ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:180:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected 'n2' to be 'UPDATED!'.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:181:40)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected spy NoteModificationService.setFormStatus to have been called with:
  [ 0 ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:182:42)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected spy NoteModificationService.setCurrentNote to have been called with:
  [ undefined ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:183:43)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[NotesOrchestratorComponent](http://localhost:9876/context.html?spec=NotesOrchestratorComponent) > [editItem() enters edit mode directly when not New/Edit](http://localhost:9876/context.html?spec=NotesOrchestratorComponent%20editItem()%20enters%20edit%20mode%20directly%20when%20not%20New%2FEdit)
Expected spy NoteModificationService.setFormStatus to have been called with:
  [ 2 ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:192:42)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected spy NoteModificationService.setCurrentNote to have been called with:
  [ Object({ index: 1, data: Object({ id: 2, date: Date(Mon Aug 11 2025 12:57:14 GMT+0200 (hora de verano de Europa central)), isPersonal: true, user: 'u2', content: 'n2' }) }) ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/notes-modification/notes-orchestrator/notes-orchestrator.component.spec.ts:193:43)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
});
