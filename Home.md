          <a (click)="editNote()"
             *ngIf="!disabled"
             [ngClass]="{'disabled-link': disabled}"
             title="Edit note"
             aria-label="Edit"
             class="btn btn-sm btn-outline-secondary">
            <i class="bi bi-pencil-fill"></i>
          </a>