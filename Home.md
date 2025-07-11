Ahora de este componente:

import { Component, OnDestroy, OnInit } from '@angular/core';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { MatDialog } from '@angular/material/dialog';
import { Subscription } from 'rxjs';
import { ComponentBase } from 'src/app/core/componentBase';
import { ResourcesService } from '../resources.service';
import { Resource } from '../resource';

@Component({
  selector: 'pm-resources-list',
  templateUrl: './resources-list.component.html'
})
export class ResourcesListComponent extends ComponentBase implements OnInit, OnDestroy {
  resources: Resource[] | undefined;
  sub: Subscription | undefined;
  sub2: Subscription | undefined;
  
  constructor(dialog: MatDialog, 
    private service: ResourcesService) {
      super(dialog);
  }
  
  ngOnDestroy(): void {
    if (this.sub)
      this.sub.unsubscribe();
    if (this.sub2)
      this.sub2.unsubscribe();
  }

  ngOnInit(): void {
    
    this.getResources();
  }

  getResources() {
    this.sub = this.service.getResources().subscribe(
      {
        next: resources => {
          this.resources = <Resource[]>resources;
        },
        error: (error: EntityTrackerError) => this.onSaveError(error)
      }
    );
  }
  deleteResource(id: string) {
    if (id === '' || id === undefined) {
      // Don't delete, it was never saved.
      this.getResources();
    } else {
      if (confirm(`Really delete the resource: ${id}?`)) {
        this.sub2 = this.service.deleteResource(id).subscribe(
          {
            next: () => { this.getResources(); this.openDialog(`Resource ${id} deleted correctly`) },
            error: (error: EntityTrackerError) => this.onSaveError(error)
          }
        );
      }
    }
  }

}



El método deleteResource.

Esto es lo que tengo:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { MatDialogModule } from '@angular/material/dialog';
import { FormsModule } from '@angular/forms';
import { of } from 'rxjs';
import { RouterTestingModule } from '@angular/router/testing';
import { ResourcesListComponent } from './resources-list.component';
import { ResourcesService } from '../resources.service';

describe('ResourcesListComponent', () => {
  let component: ResourcesListComponent;
  let fixture: ComponentFixture<ResourcesListComponent>;
  let mockService;

  beforeEach(async () => {
    mockService = jasmine.createSpyObj(['getResources']);

    await TestBed.configureTestingModule({
      imports : [ MatDialogModule, FormsModule,RouterTestingModule],
      declarations: [ ResourcesListComponent],
      providers: [
        { provide: ResourcesService, useValue: mockService }
      ]
    })
    .compileComponents();
    
    fixture = TestBed.createComponent(ResourcesListComponent);
    component = fixture.componentInstance;
    mockService.getResources.and.returnValue(of([]));
    //OnInit
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });
});
