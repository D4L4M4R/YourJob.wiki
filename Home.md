El fichero de tests está así:

import { FormControl, FormGroup } from '@angular/forms';
import { of, Subject } from 'rxjs';
import { DatePipe } from '@angular/common';
import { MatDialog } from '@angular/material/dialog';
import { ActivatedRoute } from '@angular/router';

import { CampaignModificationSectionBase } from './campaign-modification-section-base';
import { CampaignModificationFormStatusService, TabType } from '../campaign-modification-form-status.service';

// Minimal subclass to instantiate the abstract class
class TestSection extends CampaignModificationSectionBase {
    protected override initForm(): void {
        throw new Error('Method not implemented.');
    }
    protected override onSubmit(): boolean {
        throw new Error('Method not implemented.');
    }
    protected override loadInitialInformation(): void {
        throw new Error('Method not implemented.');
    }
    private _canModify = true;
    setCanModify(v: boolean) { this._canModify = v; }
    protected override hasModificationPermission(): boolean { return this._canModify; }

    public exposeCheckPolicy() { (this as any).checkManagementPolicy(); }
    public _markDirty(t: boolean) { (this as any).markDirty(t); }
    public _markPristine(t: boolean) { (this as any).markPristine(t); }
    public _markAllAsTouched() { (this as any).markAllAsTouched(); }
    public _onUndoChanges() { (this as any).onUndoChanges(); }
}

fdescribe('CampaignModificationSectionBase', () => {
    let cmService: any;
    let formStatusSvc: any;
    let mapperSvc: any;
    let undoSvc: any;

    let comp: TestSection;
    let compNotes: TestSection;

    beforeEach(() => {
        const dialog = jasmine.createSpyObj<MatDialog>('MatDialog', ['open']);

        formStatusSvc = jasmine.createSpyObj<CampaignModificationFormStatusService>(
            'CampaignModificationFormStatusService',
            ['setFormStatuses', 'getAllFormStatuses']
        );
        formStatusSvc.getAllFormStatuses.and.returnValue(new Map());

        formStatusSvc = jasmine.createSpyObj<CampaignModificationFormStatusService>('FormStatus', ['setFormStatuses']);
        cmService = { loadInfoTrigger: new Subject<void>() };
        mapperSvc = {};
        undoSvc = jasmine.createSpyObj('MapperCampaignDataService', ['UndoSecondaryInfo']);
        const route = {} as ActivatedRoute;
        const datePipe = new DatePipe('es-ES');
        const auth = {} as any;

        comp = new TestSection(
            dialog as any,
            formStatusSvc as any,
            cmService as any,
            mapperSvc as any,
            route,
            undoSvc as any,
            datePipe,
            (TabType as any).General ?? 999,
            auth
        );
        compNotes = new TestSection(
            dialog as any,
            formStatusSvc as any,
            cmService as any,
            mapperSvc as any,
            route,
            undoSvc as any,
            datePipe,
            TabType.Notes,
            auth
        );

        comp.parentForm = new FormGroup({ a: new FormControl('x'), b: new FormControl(1) });
        compNotes.parentForm = new FormGroup({ a: new FormControl('x'), b: new FormControl(1) });

        spyOn<any>(comp, 'loadInitialInformation');
        spyOn<any>(compNotes, 'loadInitialInformation');
    });

    it('should subscribe to statusChanges and loadInfoTrigger in ngOnInit', () => {
        const md = spyOn<any>(comp, 'markDirty').and.callThrough();
        comp.ngOnInit();
        comp.parentForm.get('a')?.setValue('y');
        expect(md).toHaveBeenCalledWith(true);
        cmService.loadInfoTrigger.next();
        expect((comp as any).loadInitialInformation).toHaveBeenCalled();
    });

    it('should unsubscribe subscriptions in ngOnDestroy', () => {
        comp.ngOnInit();
        const s = cmService.loadInfoTrigger.subscribe();
        (comp as any).sub2 = s;
        (comp as any).subLoadInfoTrigger = s;
        spyOn(s, 'unsubscribe').and.callThrough();
        comp.ngOnDestroy();
        expect(s.unsubscribe).toHaveBeenCalledTimes(2);
    });

    it('should set returnValue in unloadNotification if form is dirty', () => {
        const ev: any = {};
        comp.parentForm.markAsDirty();
        comp.unloadNotification(ev);
        expect(ev.returnValue).toBeTrue();
    });

    it('should mark form dirty and notify service when markDirty(true)', () => {
        comp.parentForm.markAsPristine();
        comp._markDirty(true);
        expect(comp.parentForm.dirty).toBeTrue();
        expect(formStatusSvc.setFormStatuses).toHaveBeenCalledWith((comp as any).tabType, true);
    });

    it('should mark form pristine and notify service when markPristine(true)', () => {
        comp.parentForm.markAsDirty();
        comp._markPristine(true);
        expect(comp.parentForm.pristine).toBeTrue();
        expect(formStatusSvc.setFormStatuses).toHaveBeenCalledWith((comp as any).tabType, false);
    });

    it('should mark all controls as touched in markAllAsTouched', () => {
        (comp as any).unitOfMeasureControls = [new FormControl()];
        (comp as any).listControls = [new FormControl()];
        (comp as any).listCommaControls = [new FormControl()];
        (comp as any).listTextWithMaster = [new FormControl()];
        (comp as any).maintenance = [new FormControl()];
        (comp as any).ca = [new FormControl()];
        (comp as any).options = [new FormControl()];
        (comp as any).bp = [new FormControl()];
        (comp as any).bp2 = [new FormControl()];

        comp._markAllAsTouched();
        expect(comp.parentForm.get('a')?.touched).toBeTrue();
        expect((comp as any).unitOfMeasureControls[0].touched).toBeTrue();
    });

    it('should undo changes and mark form pristine in onUndoChanges', () => {
        (comp as any).campaignDetailResolved = { id: 1 };
        const mp = spyOn<any>(comp, 'markPristine').and.callThrough();
        comp._onUndoChanges();
        expect(undoSvc.UndoSecondaryInfo).toHaveBeenCalled();
        expect((comp as any).loadInitialInformation).toHaveBeenCalled();
        expect(mp).toHaveBeenCalledWith(true);
    });

    it('should return true in canDeactivate when tabType is Notes', (done) => {
        compNotes.setCanModify(true);
        compNotes.canDeactivate().subscribe(v => { expect(v).toBeTrue(); done(); });
    });

    it('should call canDeactivateBase when tabType is not Notes', (done) => {
        comp.setCanModify(true);
        (comp as any).tabType = 123;
        spyOn<any>(comp, 'canDeactivateBase').and.returnValue(of(false));
        comp.canDeactivate().subscribe(v => {
            expect((comp as any).canDeactivateBase).toHaveBeenCalledWith(true, true);
            expect(v).toBeFalse();
            done();
        });
    });

    it('should return true in canDeactivate when no modification permission', (done) => {
        comp.setCanModify(false);
        comp.canDeactivate().subscribe(v => { expect(v).toBeTrue(); done(); });
    });

    it('should disable form in checkManagementPolicy when no modification permission', () => {
        expect(comp.parentForm.enabled).toBeTrue();
        comp.setCanModify(false);
        comp.exposeCheckPolicy();
        expect(comp.parentForm.disabled).toBeTrue();
    });
});


Y me da estos errores:

[CampaignModificationSectionBase](http://localhost:9876/context.html?spec=CampaignModificationSectionBase) > [should unsubscribe subscriptions in ngOnDestroy](http://localhost:9876/context.html?spec=CampaignModificationSectionBase%20should%20unsubscribe%20subscriptions%20in%20ngOnDestroy)
TypeError: this.campaignModificationFormStatusService.getAllFormStatuses is not a function
    at TestSection.ngOnInit (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/campaign-modification-sections/campaign-modification-global-section-base.ts:81:69)
    at TestSection.ngOnInit (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/campaign-modification-sections/campaign-modification-section-base.ts:38:13)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/campaign-modification-sections/campaign-modification-section-base.spec.ts:98:14)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)
    at <Jasmine>
[CampaignModificationSectionBase](http://localhost:9876/context.html?spec=CampaignModificationSectionBase) > [should subscribe to statusChanges and loadInfoTrigger in ngOnInit](http://localhost:9876/context.html?spec=CampaignModificationSectionBase%20should%20subscribe%20to%20statusChanges%20and%20loadInfoTrigger%20in%20ngOnInit)
TypeError: this.campaignModificationFormStatusService.getAllFormStatuses is not a function
    at TestSection.ngOnInit (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/campaign-modification-sections/campaign-modification-global-section-base.ts:81:69)
    at TestSection.ngOnInit (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/campaign-modification-sections/campaign-modification-section-base.ts:38:13)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/campaign-modification-sections/campaign-modification-section-base.spec.ts:90:14)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)
    at <Jasmine>