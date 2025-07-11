  describe('deleteResource', () => {
    beforeEach(() => {
      spyOn(window, 'confirm').and.returnValue(true); // simular confirmación positiva
      spyOn(component, 'openDialog'); // evitar mostrar diálogo real
      mockService.deleteResource = jasmine.createSpy().and.returnValue(of({}));
    });

    it('should NOT call deleteResource if id is empty', () => {
      const spyGetResources = spyOn(component, 'getResources');
      component.deleteResource('');
      expect(mockService.deleteResource).not.toHaveBeenCalled();
      expect(spyGetResources).toHaveBeenCalled(); // solo recarga
    });

    it('should NOT call deleteResource if id is undefined', () => {
      const spyGetResources = spyOn(component, 'getResources');
      component.deleteResource(undefined as any);
      expect(mockService.deleteResource).not.toHaveBeenCalled();
      expect(spyGetResources).toHaveBeenCalled(); // solo recarga
    });

    it('should call deleteResource and refresh list on confirmation', () => {
      const spyGetResources = spyOn(component, 'getResources');
      component.deleteResource('abc123');
      expect(mockService.deleteResource).toHaveBeenCalledWith('abc123');
      expect(spyGetResources).toHaveBeenCalled();
      expect(component.openDialog).toHaveBeenCalledWith('Resource abc123 deleted correctly');
    });

    it('should NOT call deleteResource if user cancels confirm', () => {
      (window.confirm as jasmine.Spy).and.returnValue(false);
      const spyGetResources = spyOn(component, 'getResources');
      component.deleteResource('abc123');
      expect(mockService.deleteResource).not.toHaveBeenCalled();
      expect(spyGetResources).not.toHaveBeenCalled();
    });
  });
