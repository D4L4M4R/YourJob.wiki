            <div class="nav-buttons"
                 *ngIf="marketplaceId && !mainForm.disabled">
                <a (click)="onSubmit()"
                   title="Persist"
                   class="btn btn-info btn-sm float-right report-button"><i
                       class="float-left bi bi-send"></i>&nbsp;<span
                          class="float-left d-none d-lg-block d-xl-block">&nbsp;Send Changes to {{marketplaceId}}</span></a>
            </div>

draft

With draft, change text "Send changes to "CMS"" by Save Customization for "CMS"