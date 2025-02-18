constructor(private fb: FormBuilder, private cdRef: ChangeDetectorRef) {}

this.customAttributes.push(this.fb.group({ attribute: [this.selectedValue], value: ['', validators] }));
this.cdRef.detectChanges();
