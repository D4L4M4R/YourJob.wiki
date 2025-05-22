<ng-container *ngIf="status !== formStatus.Read">
    <div class="justify-content-center mt-4">
        <div class="row">
            <mat-card appearance="outlined">
                <mat-card-header>
                    <mat-card-title>
                        <h3>
                            <span *ngIf="status == formStatus.New">Adding new note</span>
                            <span *ngIf="status === formStatus.Edit">Editing note</span>
                        </h3>
                    </mat-card-title>
                </mat-card-header>
                <mat-card-content>
                    <div class="wrapper mt-3">
                        <form [formGroup]="form">
                            <div class="row">
                                <div class="col-auto">
                                    <label>Note Id: {{form.get('id')?.value}}</label>
                                </div>
                            </div>
                            <div class="row">
                                <div class="col-auto mt-3">
                                    <div class="form-check">
                                        <input class="form-check-input"
                                               type="checkbox"
                                               formControlName="isPersonal"
                                               id="isPersonalCheckbox">
                                        <label class="form-check-label"
                                               for="isPersonalCheckbox">
                                            Is Personal
                                        </label>
                                        <mat-icon [matTooltip]="form.get('isPersonal')?.value ? 'This note is only visible for you' : 'This note is public'"
                                                  matTooltipPosition="above">
                                            {{ form.get('isPersonal')?.value ? 'lock' : 'lock_open' }}
                                        </mat-icon>
                                    </div>
                                </div>
                            </div>
                            <div class="row">
                                <div class="col-auto">
                                    <label>Content</label>
                                </div>
                            </div>
                            <div class="row">
                                <div class="col-auto">
                                    <textarea matInput formControlName="content"></textarea>
                                </div>
                            </div>
                            <div class="mt-2 mb-2">
                                <mat-divider></mat-divider>
                            </div>
                            <div class="row mt-2 text-right">
                                <div class="col-12">
                                    <button class="btn btn-outline-danger mr-3"
                                            [disabled]="disabled"
                                            (click)="cancel()">
                                        Cancel
                                    </button>

                                    <button class="btn btn-secondary"
                                            title="Add to the list"
                                            [disabled]="disabled"
                                            (click)="saveNote()">
                                        {{(this.status === formStatus.New) ? "Add to the list": "Save Changes"}}
                                    </button>
                                </div>
                            </div>
                        </form>
                    </div>
                </mat-card-content>
            </mat-card>
        </div>
    </div>
</ng-container>

<ng-container *ngIf="!((status !== formStatus.Read))">
    <div style="max-height:350px;height: 100%;"
         class="d-flex justify-content-center align-items-center">
        <h3 class="text-center">
            <div><a (click)="onNoteAdding()"
                   [ngClass]="{'disabled-link': disabled}"
                   class="btn btn-link-in-text">Add</a> or edit a note.</div>
            <div>The data to modify will appear here.</div>
        </h3>
    </div>
</ng-container>