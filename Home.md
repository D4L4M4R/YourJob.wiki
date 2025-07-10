let mockRouter: jasmine.SpyObj<Router>;

mockRouter = jasmine.createSpyObj('Router', ['navigate']);

{
  provide: Router,
  useValue: mockRouter
},


describe('navigateToNextScreen', () => {
  it('should navigate to manage page if goToManage is true', () => {
    component.navigateToNextScreen(true);
    expect(mockRouter.navigate).toHaveBeenCalledWith(['/specialOffersWizard/manage']);
  });

  it('should navigate to create page if goToManage is false', () => {
    component.navigateToNextScreen(false);
    expect(mockRouter.navigate).toHaveBeenCalledWith(['/specialOffersWizard/create']);
  });
});
