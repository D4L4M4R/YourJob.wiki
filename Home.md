Lo he puesto así según tus indicaciones:

            <div class="nav-buttons"
                 *ngIf="marketplaceId && !mainForm.disabled">
                <a (click)="onSubmit()"
                   title="Persist"
                   class="btn btn-info btn-sm float-right report-button"><i class="float-left bi bi-send"></i>&nbsp;
                    <span class="float-left d-none d-lg-block d-xl-block">
                        &nbsp;
                        <ng-container *ngIf="draft; else noDraftText">
                            Save customization for {{marketplaceId}}
                        </ng-container>
                        <ng-container #noDraftText>
                            Send Changes to {{marketplaceId}}
                        </ng-container>
                    </span>
                </a>
            </div>

Pero me da este error:

ERROR
src/app/images-modification/per-channel/marketplace-images/marketplace-images.component.html:32:53 - error TS2322: Type 'HTMLElement' is not assignable to type 'TemplateRef<NgIfContext<boolean>>'.

32                         <ng-container *ngIf="draft; else noDraftText">