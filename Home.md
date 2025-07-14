import { ComponentFixture, TestBed, fakeAsync, tick } from '@angular/core/testing';
import { FormsModule, ReactiveFormsModule, FormArray } from '@angular/forms';
import { ActivatedRoute, Router } from '@angular/router';
import { of, throwError } from 'rxjs';
import { MatDialogModule } from '@angular/material/dialog';
import { ResourcesService } from '../resources.service';
import { ResourceComponent } from './resource.component';
import { Resource, I18nModel } from '../resource';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';

describe('ResourceComponent', () => {
  let component: ResourceComponent;
  let fixture: ComponentFixture<ResourceComponent>;
  let mockService: jasmine.SpyObj<ResourcesService>;
  let mockRouter: jasmine.SpyObj<Router>;

  beforeEach(async () => {
    mockService = jasmine.createSpyObj('ResourcesService', ['getResourceDetail', 'saveResource', 'updateResource']);
    mockRouter = jasmine.createSpyObj('Router', ['navigate']);

    await TestBed.configureTestingModule({
      imports: [FormsModule, ReactiveFormsModule, MatDialogModule],
      declarations: [ResourceComponent],
      providers: [
        { provide: ResourcesService, useValue: mockService },
        { provide: Router, useValue: mockRouter },
        {
          provide: ActivatedRoute,
          useValue: {
            paramMap: of({ get: () => '0' }) // simulate new resource
          }
        }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(ResourceComponent);
    component = fixture.componentInstance;

    spyOn(component as any, 'openDialog');
    mockService.getResourceDetail.and.returnValue(of(new Resource('0', [])));
    fixture.detectChanges(); // triggers ngOnInit
  });

  it('should create component', () => {
    expect(component).toBeTruthy();
  });

  it('should initialize form with default values', () => {
    expect(component.resourceForm).toBeDefined();
    expect(component.resourceLanguages.length).toBe(1); // one default language form group
  });

  it('should add and remove languages in the form', () => {
    component.addLanguage();
    expect(component.resourceLanguages.length).toBe(2);

    component.onLanguageDeleted(1);
    expect(component.resourceLanguages.length).toBe(1);
  });

  it('should call saveResource if form is valid and id is 0', () => {
    component.resource = new Resource('0', []);
    component.resourceForm.get('id')?.setValue('abc123');
    component.resourceLanguages.at(0).patchValue({ description: 'desc', locale: 'en', extendedDescription: '' });

    mockService.saveResource.and.returnValue(of(new Resource('abc123', [])));

    component.onSubmit();

    expect(mockService.saveResource).toHaveBeenCalled();
    expect(component['openDialog']).toHaveBeenCalledWith('Resource abc123 saved correctly');
    expect(mockRouter.navigate).toHaveBeenCalledWith(['/resources']);
  });

  it('should call updateResource if form is valid and id is not 0', () => {
    component.resource = new Resource('abc123', []);
    component.resourceForm.get('id')?.setValue('abc123');
    component.resourceLanguages.at(0).patchValue({ description: 'desc', locale: 'en', extendedDescription: '' });

    mockService.updateResource.and.returnValue(of(new Resource('abc123', [])));

    component.onSubmit();

    expect(mockService.updateResource).toHaveBeenCalled();
    expect(component['openDialog']).toHaveBeenCalledWith('Resource abc123 saved correctly');
    expect(mockRouter.navigate).toHaveBeenCalledWith(['/resources']);
  });

  it('should show dialog if form is invalid', () => {
    component.resourceForm.get('id')?.setValue('');
    component.onSubmit();
    expect(component['openDialog']).toHaveBeenCalledWith('Review the required parameters');
  });

  it('should handle error on save', () => {
    component.resource = new Resource('0', []);
    component.resourceForm.get('id')?.setValue('abc123');
    component.resourceLanguages.at(0).patchValue({ description: 'desc', locale: 'en', extendedDescription: '' });

    const error = new EntityTrackerError();
    error.friendlyMessage = 'Save failed';
    mockService.saveResource.and.returnValue(throwError(() => error));

    component.onSubmit();

    expect(component['openDialog']).toHaveBeenCalledWith('Save failed');
  });
});
