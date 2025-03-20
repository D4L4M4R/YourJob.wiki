import { AfterViewInit, Component, OnDestroy, OnInit } from '@angular/core';
import { LogHome } from './log';
import { AuthService } from "src/app/core/auth.service";
import { PolicyTypes } from 'src/app/core/common';
import { Observable, Subscription } from 'rxjs';
import { HomeLogsService } from './home-logs.service';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { ComponentBase } from 'src/app/core/componentBase';
import { MatDialog } from '@angular/material/dialog';
import { DatePipe } from '@angular/common';
import { ConfirmDialogComponent } from 'src/app/shared/confirm-dialog/confirm-dialog.component';

@Component({
  selector: 'pm-home-logs',
  templateUrl: './home-logs.component.html'
})
export class HomeLogsComponent extends ComponentBase implements OnInit, OnDestroy, AfterViewInit {

  sub: Subscription | undefined;
  sub2: Subscription | undefined;
  sub3: Subscription | undefined;
  policyTypesEnum = PolicyTypes;
  interval: any;
  constructor(private authService: AuthService, private homeLogsService: HomeLogsService, dialog: MatDialog, public datePipe: DatePipe) {
    super(dialog);
  }
  ngAfterViewInit(): void {
    this.interval = setInterval(() => {
      this.homeLogsService.checkLastLog();
    }, 30000);
  }
  logs: LogHome[] | undefined;
  ngOnInit(): void {
    this.sub = this.homeLogsService.logsFromHome$.subscribe(
      {
        next: (logsData) => {
          if (logsData.newData) {
            this.logs = logsData.logs;
            console.log('New Data!');
          }
          else {
            console.log('No new data');
          }
        },
        error: (err) => {
          var error = (<EntityTrackerError>err).friendlyMessage ?? 'Some error';
          console.log(error);
          return;
        }
      }
    );
    this.homeLogsService.checkLastLog();
  }
  authorize(policy: PolicyTypes): boolean {
    return this.authService.authorize(policy);
  }
  onDeleteLogs($event: MouseEvent) {   
    this.sub3 = this.openConfirmDialog().subscribe(result => {
      if (result === true) {
        this.sub3 = this.deleteLogs();
      }
    });
  }
  openConfirmDialog(): Observable<boolean> {
    const dialogRef = this.dialog.open(ConfirmDialogComponent, {
      width: '250px',
      data: { title: 'Confirm', message: 'Confirm the deletion' }
    });
    return dialogRef.afterClosed();

  }
  deleteLogs() {
    return this.homeLogsService.deleteLogs().subscribe(
      {
        next: (result) => {
          if (result)
            this.homeLogsService.checkLastLog();
        },
        error: (err) => {
          var error = (<EntityTrackerError>err).friendlyMessage ?? 'Some error';
          this.openDialog(error);
          return;
        }
      });
  }

  ngOnDestroy(): void {
    if (this.sub)
      this.sub.unsubscribe();
    if (this.sub2)
      this.sub2.unsubscribe();
    if (this.sub3)
      this.sub3.unsubscribe();
    if (this.interval) {
      clearInterval(this.interval);
    }
    this.homeLogsService.currentId = 0;

  }
}
