<div class="row">
  <div class="col-12">
    <mat-form-field appearance="outline" class="w-100">
      <mat-label>Content</mat-label>

      <textarea matInput
                formControlName="content"
                cdkTextareaAutosize
                cdkAutosizeMinRows="3"
                cdkAutosizeMaxRows="10"
                class="textarea-padding">
      </textarea>

      <mat-error *ngIf="form.get('content')?.hasError('required')">
        * Content is required
      </mat-error>
      <mat-error *ngIf="form.get('content')?.hasError('maxlength')">
        * Maximum length exceeded
      </mat-error>
    </mat-form-field>
  </div>
</div>
