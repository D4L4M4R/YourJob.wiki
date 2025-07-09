  it('should close the dialog with success true and reason when onConfirmClose is called', () => {
    const mockClose = spyOn(component.dialogRef, 'close');
    component.reason = 'Some valid reason';
    component.onConfirmClose();
    expect(mockClose).toHaveBeenCalledWith({ success: true, reason: 'Some valid reason' });
  });

  it('should close the dialog with success false and empty reason when onCancelClose is called', () => {
    const mockClose = spyOn(component.dialogRef, 'close');
    component.reason = 'Some valid reason'; // even if set
    component.onCancelClose();
    expect(mockClose).toHaveBeenCalledWith({ success: false, reason: '' });
  });
