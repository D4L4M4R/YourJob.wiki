  describe('SetStep', () => {

    it('should activate step1 and finish others when SetStep(1)', () => {
      component.SetStep(1);
      expect(component.step1).toBe('active');
      expect(component.step2).toBe('finish');
      expect(component.step3).toBe('finish');
      expect(component.step4).toBe('finish');
    });

    it('should activate step2 and finish others when SetStep(2)', () => {
      component.SetStep(2);
      expect(component.step1).toBe('finish');
      expect(component.step2).toBe('active');
      expect(component.step3).toBe('finish');
      expect(component.step4).toBe('finish');
    });

    it('should activate step3 and finish others when SetStep(3)', () => {
      component.SetStep(3);
      expect(component.step1).toBe('finish');
      expect(component.step2).toBe('finish');
      expect(component.step3).toBe('active');
      expect(component.step4).toBe('finish');
    });

    it('should activate step4 and finish others when SetStep(4)', () => {
      component.SetStep(4);
      expect(component.step1).toBe('finish');
      expect(component.step2).toBe('finish');
      expect(component.step3).toBe('finish');
      expect(component.step4).toBe('active');
    });

    it('should set all steps to disabled on invalid step', () => {
      component.SetStep(99);
      expect(component.step1).toBe('disabled');
      expect(component.step2).toBe('disabled');
      expect(component.step3).toBe('disabled');
      expect(component.step4).toBe('disabled');
    });

  });
