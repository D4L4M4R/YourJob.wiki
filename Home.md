    protected openDialog(message: string): MatDialogRef<SimpleDialogComponent,any> {
        var dialogRef = this.dialog.open(SimpleDialogComponent, {
            data: message
        });
        return dialogRef;
    }