<mat-form-field appearance="outline" class="w-100">
  <mat-label>Content</mat-label>
  <textarea matInput
            formControlName="content"
            cdkTextareaAutosize
            #autosize="cdkTextareaAutosize"
            cdkAutosizeMinRows="3"
            cdkAutosizeMaxRows="10">
  </textarea>
</mat-form-field>
