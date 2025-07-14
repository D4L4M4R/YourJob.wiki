import { throwError } from 'rxjs'; // Asegúrate de importar esto arriba

it('should call onSaveError if getPartner fails', () => {
  const errorMock = { friendlyMessage: 'Some error' };
  const onSaveErrorSpy = spyOn<any>(component, 'onSaveError');

  mockService.getPartner.and.returnValue(throwError(() => errorMock));

  component.getPartner('FAIL');

  expect(onSaveErrorSpy).toHaveBeenCalledWith(errorMock);
});
