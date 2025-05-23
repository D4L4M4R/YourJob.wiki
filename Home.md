Aver... en mi componente ya lo tengo así:

import { Component, Input, OnDestroy, OnInit } from '@angular/core';
import { FormBuilder, FormGroup, Validators } from '@angular/forms';
import { MatDialog } from '@angular/material/dialog';
import { NoteDetail } from '../../campaign-detail';
import { NoteModificationService } from '../note-modification.service';
import { FormStatus } from 'src/app/images-modification/ImagesModificationEntity';
import { Subscription } from 'rxjs';
import { AuthService } from 'src/app/core/auth.service';
import { CampaignModificationSectionBase } from '../../campaign-modification-sections/campaign-modification-section-base';
import { DatePipe } from '@angular/common';
import { CampaignModificationFormStatusService, TabType } from '../../campaign-modification-form-status.service';
import { CampaignModificationService } from '../../campaign-modification.service';
import { CampaignModificationMapperService } from '../../campaign-modification-mapper.service';
import { ActivatedRoute } from '@angular/router';
import { MapperCampaignDataService } from '../../mapper-campaign-data-service';

@Component({
  selector: 'pm-notes-orchestrator',
  templateUrl: './notes-orchestrator.component.html',
  styleUrls: ['./notes-orchestrator.component.css']
})
export class NotesOrchestratorComponent extends CampaignModificationSectionBase implements OnInit, OnDestroy {
  notes: NoteDetail[] = [];
  form!: FormGroup;
  status: FormStatus = FormStatus.Read;
  disabled = false;

  private sub1: Subscription | undefined;

  constructor(
    private fb: FormBuilder,
    private noteModificationService: NoteModificationService,
    route: ActivatedRoute,
    undoService: MapperCampaignDataService,
    authService: AuthService,
    campaignModificationFormStatusService: CampaignModificationFormStatusService,
    campaignModificationService: CampaignModificationService,
    campaignModificationMapperService: CampaignModificationMapperService,
    dialog: MatDialog,
    datePipe: DatePipe
  ) {
    super(dialog, campaignModificationFormStatusService, campaignModificationService, campaignModificationMapperService, route, undoService, datePipe, TabType.Metadata, authService);
    this.initForm();
  }

  override ngOnInit(): void {
    super.ngOnInit();
    
    if (!this.hasModificationPermission()) {
      this.disabled = true;
    }

    this.sub1 = this.noteModificationService.formStatusAction$.subscribe(
      (status: FormStatus) => {
        this.status = status;
      }
    );

    console.log("ngOnInit...");
  }

  override ngOnDestroy(): void {
    if (this.sub1)
      this.sub1.unsubscribe();
  }

  protected override initForm(): void {
    this.form = this.fb.group({
      id: [null],
      date: [null],
      isPersonal: [false, [Validators.required]],
      content: [null, [Validators.required]]
    });

    console.log("initForm...");

    this.checkManagementPolicy()
  }

  protected override loadInitialInformation(): void {

    console.log("loadInitialInformation...");
    // let data = this.campaignDetailResolved?.campaignModificationEntity?.customAttributes;
    // if (data) {
    //   this.parentForm.setControl('customAttributes', this.fb.array(this.buildCAFromList(data)));
    // }
    this.notes = [
      {
        id: 1,
        date: new Date(),
        isPersonal: true,
        content: `
            Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.
    
    Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.
    
    Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.
            `
      },
      {
        id: 2,
        date: new Date(),
        isPersonal: true,
        content: `
            Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.
    
    Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.
    
    Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.
            `
      },
      {
        id: 3,
        date: new Date(),
        isPersonal: false,
        content: `
            Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.
    
    Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.
    
    Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.
            `
      },

    ];

    this.checkManagementPolicy()
  }

  protected override onSubmit(): boolean {
    console.log("onSubmit...");

    if (this.parentForm?.valid) {
      // if (this.campaignDetailResolved?.campaignModificationEntity) {
      //   this.campaignDetailResolved.campaignModificationEntity.customAttributes = [...this.parentForm.value.customAttributes];
      //   this.markPristine(false);
      //   return true;
      // }
      // else {
      //   console.error('No custom attributes to store');
      // }
    }
    else {
      this.markAllAsTouched();
    }
    return false;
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

    console.log('noteData:');
    console.log(noteData);

    if (this.status === FormStatus.New) {
      this.form.setValue(noteData);
    }
    else if (this.status === FormStatus.Edit) {
      this.form.setValue(noteData);
    }
    this.noteModificationService.setFormStatus(FormStatus.Read);
    this.noteModificationService.setCurrentNote(undefined);
  }

  editItem(index: number): void {
    const editingNote = this.notes[index];

    this.form.setValue(editingNote);

    this.noteModificationService.setFormStatus(FormStatus.Edit);
    this.noteModificationService.setCurrentNote({ index: index, data: editingNote });
  }

  deleteItem(index: number): void {
    this.notes.splice(index, 1);
    this.noteModificationService.setFormStatus(FormStatus.Read);
    this.noteModificationService.setCurrentNote(undefined);
  }
}

Pero me está dando estos errores:

core.mjs:7404  ERROR TypeError: Cannot read properties of undefined (reading 'statusChanges')
    at NotesOrchestratorComponent.ngOnInit (campaign-modification-section-base.ts:41:37)
    at NotesOrchestratorComponent.ngOnInit (notes-orchestrator.component.ts:47:11)
    at callHookInternal (core.mjs:5154:14)
    at callHook (core.mjs:5181:13)
    at callHooks (core.mjs:5135:17)
    at executeInitAndCheckHooks (core.mjs:5085:9)
    at refreshView (core.mjs:13792:21)
    at detectChangesInView (core.mjs:13993:9)
    at detectChangesInViewIfAttached (core.mjs:13953:5)
    at detectChangesInEmbeddedViews (core.mjs:13912:13)
handleError @ core.mjs:7404
(anonymous) @ core.mjs:7429
invoke @ zone.js:369
run @ zone.js:111
runOutsideAngular @ core.mjs:7142
(anonymous) @ core.mjs:7429
_tick @ core.mjs:32789
tick @ core.mjs:32769
(anonymous) @ core.mjs:33195
invoke @ zone.js:369
onInvoke @ core.mjs:7251
invoke @ zone.js:368
run @ zone.js:111
run @ core.mjs:7097
next @ core.mjs:33194
next @ Subscriber.js:91
_next @ Subscriber.js:60
next @ Subscriber.js:31
(anonymous) @ Subject.js:34
errorContext @ errorContext.js:19
next @ Subject.js:27
emit @ core.mjs:6789
checkStable @ core.mjs:7165
onHasTask @ core.mjs:7279
hasTask @ zone.js:422
_updateTaskCount @ zone.js:443
_updateTaskCount @ zone.js:264
runTask @ zone.js:177
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
XMLHttpRequest.send
scheduleTask @ zone.js:2183
scheduleTask @ zone.js:388
onScheduleTask @ core.mjs:6911
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMacroTask @ zone.js:228
scheduleMacroTaskWithCurrentZone @ zone.js:691
(anonymous) @ zone.js:2222
proto.<computed> @ zone.js:1003
(anonymous) @ http.mjs:2313
_trySubscribe @ Observable.js:37
(anonymous) @ Observable.js:31
errorContext @ errorContext.js:19
subscribe @ Observable.js:22
source.subscribe.isComplete @ switchMap.js:14
OperatorSubscriber._next @ OperatorSubscriber.js:13
next @ Subscriber.js:31
(anonymous) @ innerFrom.js:51
_trySubscribe @ Observable.js:37
(anonymous) @ Observable.js:31
errorContext @ errorContext.js:19
subscribe @ Observable.js:22
(anonymous) @ switchMap.js:10
(anonymous) @ lift.js:10
(anonymous) @ Observable.js:26
errorContext @ errorContext.js:19
subscribe @ Observable.js:22
source.subscribe.isComplete @ switchMap.js:14
OperatorSubscriber._next @ OperatorSubscriber.js:13
next @ Subscriber.js:31
subscribe.innerSubscriber @ switchMap.js:14
OperatorSubscriber._next @ OperatorSubscriber.js:13
next @ Subscriber.js:31
(anonymous) @ innerFrom.js:51
_trySubscribe @ Observable.js:37
(anonymous) @ Observable.js:31
errorContext @ errorContext.js:19
subscribe @ Observable.js:22
source.subscribe.isComplete @ switchMap.js:14
OperatorSubscriber._next @ OperatorSubscriber.js:13
next @ Subscriber.js:31
_next @ Subscriber.js:60
next @ Subscriber.js:31
(anonymous) @ innerFrom.js:61
invoke @ zone.js:369
onInvoke @ core.mjs:7251
invoke @ zone.js:368
run @ zone.js:111
(anonymous) @ zone.js:2538
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2370
(anonymous) @ zone.js:2386
asyncGeneratorStep @ asyncToGenerator.js:8
_next @ asyncToGenerator.js:17
invoke @ zone.js:369
onInvoke @ core.mjs:7251
invoke @ zone.js:368
run @ zone.js:111
(anonymous) @ zone.js:2538
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2541
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2541
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2541
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2541
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2370
(anonymous) @ zone.js:2386
invoke @ zone.js:369
onInvoke @ core.mjs:7251
invoke @ zone.js:368
run @ zone.js:111
(anonymous) @ zone.js:2538
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2541
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2541
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2541
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2541
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2370
(anonymous) @ zone.js:2386
invoke @ zone.js:369
onInvoke @ core.mjs:7251
invoke @ zone.js:368
run @ zone.js:111
(anonymous) @ zone.js:2538
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2541
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2541
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2541
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2370
(anonymous) @ zone.js:2386
invoke @ zone.js:369
onInvoke @ core.mjs:7251
invoke @ zone.js:368
run @ zone.js:111
(anonymous) @ zone.js:2538
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2541
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2541
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2370
(anonymous) @ zone.js:2386
asyncGeneratorStep @ asyncToGenerator.js:8
_next @ asyncToGenerator.js:17
invoke @ zone.js:369
onInvoke @ core.mjs:7251
invoke @ zone.js:368
run @ zone.js:111
(anonymous) @ zone.js:2538
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2541
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2541
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2370
(anonymous) @ zone.js:2386
asyncGeneratorStep @ asyncToGenerator.js:8
_next @ asyncToGenerator.js:17
invoke @ zone.js:369
onInvoke @ core.mjs:7251
invoke @ zone.js:368
run @ zone.js:111
(anonymous) @ zone.js:2538
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2541
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2541
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
then @ zone.js:2733
(anonymous) @ FunctionWrappers.mjs:75
(anonymous) @ SilentFlowClient.mjs:115
asyncGeneratorStep @ asyncToGenerator.js:3
_next @ asyncToGenerator.js:17
(anonymous) @ asyncToGenerator.js:22
ZoneAwarePromise @ zone.js:2702
(anonymous) @ asyncToGenerator.js:14
acquireCachedToken @ SilentFlowClient.mjs:117
(anonymous) @ FunctionWrappers.mjs:74
(anonymous) @ SilentCacheClient.mjs:31
asyncGeneratorStep @ asyncToGenerator.js:3
_next @ asyncToGenerator.js:17
invoke @ zone.js:369
onInvoke @ core.mjs:7251
invoke @ zone.js:368
run @ zone.js:111
(anonymous) @ zone.js:2538
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2541
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2541
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2370
(anonymous) @ zone.js:2386
asyncGeneratorStep @ asyncToGenerator.js:8
_next @ asyncToGenerator.js:17
invoke @ zone.js:369
onInvoke @ core.mjs:7251
invoke @ zone.js:368
run @ zone.js:111
(anonymous) @ zone.js:2538
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2541
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2541
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2370
(anonymous) @ zone.js:2386
asyncGeneratorStep @ asyncToGenerator.js:8
_next @ asyncToGenerator.js:17
invoke @ zone.js:369
onInvoke @ core.mjs:7251
invoke @ zone.js:368
run @ zone.js:111
(anonymous) @ zone.js:2538
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
Zone - Promise.then
onScheduleTask @ core.mjs:6910
scheduleTask @ zone.js:382
onScheduleTask @ zone.js:271
scheduleTask @ zone.js:382
scheduleTask @ zone.js:205
scheduleMicroTask @ zone.js:225
scheduleResolveOrReject @ zone.js:2528
resolvePromise @ zone.js:2462
(anonymous) @ zone.js:2541
invokeTask @ zone.js:402
(anonymous) @ core.mjs:6916
onInvokeTask @ core.mjs:6916
invokeTask @ zone.js:401
onInvokeTask @ core.mjs:7238
invokeTask @ zone.js:401
runTask @ zone.js:159
drainMicroTaskQueue @ zone.js:581
invokeTask @ zone.js:487
invokeTask @ zone.js:1138
globalCallback @ zone.js:1181
globalZoneAwareCallback @ zone.js:1202
campaign-modification-global-section-base.ts:102  ERROR TypeError: Cannot read properties of undefined (reading 'markAsPristine')
    at NotesOrchestratorComponent.markPristine (campaign-modification-section-base.ts:64:23)