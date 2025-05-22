          <mat-icon matTooltip="{{note.isPersonal ? 'Personal' : 'Public' }}"
                    matTooltipPosition="above">
            {{note.isPersonal ? 'lock' : 'lock_open'}}
          </mat-icon>