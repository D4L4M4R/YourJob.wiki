Ahora este componente:

import { AfterViewInit, Component, OnDestroy, OnInit } from '@angular/core';
import { AuthService } from 'src/app/core/auth.service';
import { PolicyTypes } from 'src/app/core/common';
import { LogCountVM } from './logCountVM';
import { HomeLogsService } from '../home-logs/home-logs.service';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { Subscription } from 'rxjs';

@Component({
  selector: 'pm-errors-counter',
  templateUrl: './errors-counter.component.html',
  styleUrls: ['./errors-counter.component.css']
})
export class ErrorsCounterComponent implements OnInit,OnDestroy,AfterViewInit {
  sub:Subscription | undefined;
  policyTypesEnum = PolicyTypes;
  logCounter:LogCountVM;
  constructor(private authService: AuthService,private homeLogsService: HomeLogsService) { 
    this.logCounter = <LogCountVM>{
      errors : 0,
      warnings : 0
    }
  }
  interval : any;
  ngOnDestroy(): void {
    if(this.sub)
      this.sub.unsubscribe();
    if(this.interval)
    {
      clearInterval(this.interval);
    }
  }
  ngAfterViewInit(): void {
    if(this.authService.isAdmin())
    {
      this.interval = setInterval(() => {
        this.homeLogsService.checkErrors();
      }, 60000);
    }
  }
  
  ngOnInit(): void {
    let sub = this.homeLogsService.errorsCounter$.subscribe(
      {
        next: (logCounter) => {
         this.logCounter = logCounter;
        },
        error: (err) => {
          var error = (<EntityTrackerError>err).friendlyMessage ?? 'Some error';
          console.log(error);
          return;
        }
      }
    )
    if(this.authorize(PolicyTypes.GlobalAdmin))
      this.homeLogsService.checkErrors();
  }
  authorize(policy: PolicyTypes): boolean {
    return this.authService.authorize(policy);
  }
}


Esto es lo que tengo:

import { ComponentFixture, TestBed, discardPeriodicTasks, fakeAsync } from '@angular/core/testing';

import { ErrorsCounterComponent } from './errors-counter.component';
import { HomeLogsService } from '../home-logs/home-logs.service';
import { LogCountVM } from './logCountVM';
import { Observable, of } from 'rxjs';
import { DatePipe } from '@angular/common';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { MSALInstanceFactory, MSALGuardConfigFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { LogsHome } from '../home-logs/log';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';
import { MatNativeDateModule } from '@angular/material/core';
import { MatDatepickerModule } from '@angular/material/datepicker';
import { MatDialogModule } from '@angular/material/dialog';
import { MatFormFieldModule } from '@angular/material/form-field';
import { MatIconModule } from '@angular/material/icon';
import { MatPaginatorModule } from '@angular/material/paginator';
import { MatTableModule } from '@angular/material/table';
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
import { RouterTestingModule } from '@angular/router/testing';
import { By } from '@angular/platform-browser';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';

describe('ErrorsCounterComponent', () => {
  let component: ErrorsCounterComponent;
  let fixture: ComponentFixture<ErrorsCounterComponent>;
  let mockService: { errorsCounter$: Observable<LogCountVM>; };
  beforeEach(async () => {
    mockService = jasmine.createSpyObj(['checkLastLog','searchCriteriaChanged','deleteLogs','checkErrors']);  
    mockService.errorsCounter$ = of(<LogCountVM>{
      errors : 1,
      warnings : 3
    });
    await TestBed.configureTestingModule({
    declarations: [ErrorsCounterComponent],
    imports: [BrowserAnimationsModule,
        MatDialogModule, MatTableModule, MatPaginatorModule, MatDatepickerModule, MatFormFieldModule, MatNativeDateModule, MatIconModule,
        FormsModule, ReactiveFormsModule, RouterTestingModule],
    providers: [
        {
            provide: HomeLogsService, useValue: mockService
        },
        //HomeLogsService,
        MsalService,
        DatePipe,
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
});
    
  });

  it('should create', () => {
    TestBed.compileComponents();
    fixture = TestBed.createComponent(ErrorsCounterComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
    expect(component).toBeTruthy();
  });
  it('should have the links with the data there', fakeAsync(() => {
    //Arrange  
    let currentService:HomeLogsService = TestBed.inject(HomeLogsService); 
    mockService.errorsCounter$ = of(<LogCountVM>{
      errors : 1,
      warnings : 3
    });   
    TestBed.compileComponents();
    fixture = TestBed.createComponent(ErrorsCounterComponent);
    component = fixture.componentInstance;
    
    //Act
    fixture.detectChanges();
     //Assert
    expect(currentService.checkErrors).toHaveBeenCalledTimes(1);   
    let lnkWarnings = fixture.debugElement.query(By.css('#lnkWarnings'));
    let lnkErrors = fixture.debugElement.query(By.css('#lnkErrors'));
    if (lnkWarnings) {
      const span = lnkWarnings.nativeElement.children[1];
      expect(span.innerText).toBe('3');
    }
    if (lnkErrors) {
      const span = lnkErrors.nativeElement.children[1];
      expect(span.innerText).toBe('1');
    }   
    discardPeriodicTasks();
  })); 
  it('should have the links disabled with 0 value', fakeAsync(() => {
    //Arrange  
    let currentService:HomeLogsService = TestBed.inject(HomeLogsService);
    mockService.errorsCounter$ = of(<LogCountVM>{
      errors : 0,
      warnings : 0
    });  
    TestBed.compileComponents();
    fixture = TestBed.createComponent(ErrorsCounterComponent);
    component = fixture.componentInstance;
    
    //Act
    fixture.detectChanges();
     //Assert
    expect(currentService.checkErrors).toHaveBeenCalledTimes(1);   
    let lnkWarnings = fixture.debugElement.query(By.css('#lnkWarnings'));
    let lnkErrors = fixture.debugElement.query(By.css('#lnkErrors'));
    if (lnkWarnings) {     
      const span = lnkWarnings.nativeElement.children[1];
      expect(span.innerText).toBe('0');
      expect(lnkWarnings.nativeElement.disabled).toBeTrue()
    }
    if (lnkErrors) {    
      const span = lnkErrors.nativeElement.children[1];
      expect(span.innerText).toBe('0'); 
      expect(lnkErrors.nativeElement.disabled).toBeTrue()
    }   
    discardPeriodicTasks();
  })); 
});

Faltaría:
- el ngOnDestroy
- ngAfterViewInit
- y el error del ngOnInit