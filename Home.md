import { of } from 'rxjs';
import { FormBuilder } from '@angular/forms';
import { Router } from '@angular/router';
import { CountryDelegationEmail } from './countryDelegationEmail';

describe('CountryDelegationEmailComponent logic', () => {
  let component: CountryDelegationEmailComponent;
  let mockRouter: any;
  let mockService: any;

  beforeEach(() => {
    mockRouter = jasmine.createSpyObj(['navigate']);
    mockService = jasmine.createSpyObj(['deleteTemplate', 'createCountryDelegation', 'getEmailTypes']);
    mockService.getEmailTypes.and.returnValue(of([]));

    component = new CountryDelegationEmailComponent(
      {} as any, // route
      mockRouter,
      mockService,
      {} as any, // ownersService
      {} as any // dialog
    );
    component.ownerCode = 'ES';
    component.countryDelegationId = '5';
    component.emailTypesList = [{ code: 'CONFIRM', description: 'Confirm Email' }];
  });

  it('should navigate back on onClickBack', () => {
    component.onClickBack();
    expect(mockRouter.navigate).toHaveBeenCalledWith(['owners', 'ES', 'countryDelegations', '5']);
  });

  it('should return email type description', () => {
    const result = component.getEmailTypeDescription('CONFIRM');
    expect(result).toBe('Confirm Email');
  });

  it('should return empty string if code not found in getEmailTypeDescription', () => {
    const result = component.getEmailTypeDescription('NOTFOUND');
    expect(result).toBe('');
  });

  it('should show dialog when template not found in onTemplateDelete', () => {
    spyOn(window, 'confirm').and.returnValue(true);
    spyOn(component as any, 'openDialog');
    component.model = { emailTemplateConfig: { results: [] } } as CountryDelegationEmail;
    mockService.deleteTemplate.and.returnValue(of({}));

    component.onTemplateDelete(99);

    expect((component as any).openDialog).toHaveBeenCalledWith('Element was not found');
  });

  it('should call createCountryDelegation on submit if no model.id', () => {
    component.model = new CountryDelegationEmail('ES');
    spyOn(component as any, 'onSaveComplete');
    spyOn(component as any, 'loadInfo');
    mockService.createCountryDelegation.and.returnValue(of(new CountryDelegationEmail('ES')));

    component.onSubmit();

    expect(mockService.createCountryDelegation).toHaveBeenCalled();
    expect((component as any).onSaveComplete).toHaveBeenCalled();
    expect((component as any).loadInfo).toHaveBeenCalled();
  });
});
