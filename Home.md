<mat-icon
      [matTooltip]="form.get('isPersonal')?.value ? 'Personal' : 'Public'"
      matTooltipPosition="above">
      {{ form.get('isPersonal')?.value ? 'lock' : 'lock_open' }}
    </mat-icon>