import { ComponentFixture, TestBed } from '@angular/core/testing';
import { ResourceDetailComponent } from './resource-detail.component';
import { ActivatedRoute, Router } from '@angular/router';
import { MatDialogModule } from '@angular/material/dialog';
import { of } from 'rxjs';
import { ResourcesService } from '../resources.service';
import { I18nModel, Resource, ResourceResolved } from '../resource';

describe('ResourceDetailComponent', () => {
  let component: ResourceDetailComponent;
  let fixture: ComponentFixture<ResourceDetailComponent>;
  let mockActivatedRoute: any;
  let mockRouter: any;
  let mockService: any;

  const dummyResource: Resource = {
    id: '1',
    i18nitems: [
      { extendedDescription: 'Ext1', description: 'Desc1', locale: 'en' }
    ]
  };

  beforeEach(async () => {
    mockActivatedRoute = {
      data: of({
        resourceDataResolver: {
          resource: dummyResource
        } as ResourceResolved
      })
    };

    mockRouter = jasmine.createSpyObj(['navigate']);
    mockService = jasmine.createSpyObj(['getResourceDetail']);

    await TestBed.configureTestingModule({
      declarations: [ResourceDetailComponent],
      imports: [MatDialogModule],
      providers: [
        { provide: ActivatedRoute, useValue: mockActivatedRoute },
        { provide: Router, useValue: mockRouter },
        { provide: ResourcesService, useValue: mockService }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(ResourceDetailComponent);
    component = fixture.componentInstance;
    fixture.detectChanges(); // ngOnInit
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should load resource from route data on init', () => {
    expect(component.resource).toEqual(dummyResource);
    expect(component.resourceLanguages.length).toBe(1);
    expect(component.resourceLanguages[0].description).toBe('Desc1');
  });

  it('should show dialog and navigate on error in resolver', () => {
    const errorResolved: ResourceResolved = { error: 'Error message' } as any;
    mockActivatedRoute.data = of({ resourceDataResolver: errorResolved });

    const dialogSpy = spyOn(component as any, 'openDialog');
    fixture = TestBed.createComponent(ResourceDetailComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();

    expect(dialogSpy).toHaveBeenCalledWith('Error message');
    expect(mockRouter.navigate).toHaveBeenCalledWith(['resources'], {
      queryParamsHandling: 'preserve'
    });
  });

  it('should get resource and map i18nitems in getResource', () => {
    mockService.getResourceDetail.and.returnValue(of(dummyResource));
    component.getResource('1');
    expect(component.resource).toEqual(dummyResource);
    expect(component.resourceLanguages.length).toBe(1);
    expect(component.resourceLanguages[0].locale).toBe('en');
  });
});
