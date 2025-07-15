En:

  it('should build and assign variables correctly in CopyFormToAllDataModel', () => {
    component.manageForm.setControl('variablesFields', component.fb.array([
      component.fb.group({
        text: ['VAR1'],
        value: ['VAL1'],
        replaces: ['XXX'],
        typeDataTemplate: [TemplateDataType.Text]
      })
    ]));

    const result = component.CopyFormToAllDataModel();
    expect(result.variableList.length).toBe(1);
    expect(result.variables).toContain('VAR1');
  });

Me dice esto:

      component.fb.group({

En:

  it('should return email type description if code exists', () => {
    component.emailTypesList = [{ code: 'SHIPPING', description: 'Shipping mail' }];
    const desc = component.getEmailTypeDescription('SHIPPING');
    expect(desc).toBe('Shipping mail');
  });

me dice esto:

    expect(desc).toBe('Shipping mail');


Y en:

  it('should return empty string if code is not found', () => {
    const desc = component.getEmailTypeDescription('NON_EXISTENT');
    expect(desc).toBe('');
  });

me dice esto:

Argument of type '"NON_EXISTENT"' is not assignable to parameter of type 'MailTypes | undefined'.ts(2345)


Este es el tipo MailTypes:

export enum MailTypes {
    ConfirmOrder = 1,
    ReminderOrder,
    RequestError,
    CustomizationBuyerTemplate,
    CancelOrder,
    OrderReportFile,
    TestMail,
    WrongMails,
    CustomerServiceReport,
    ReportDeepDive,
    AmazonPayDailyTransactions,
    AmzPayNextChargeNotification,
    AmzPaySoftDecline,
    AmzPayHardDecline,
    AmzPayInternalCommunication,
    AmzPayInternalCommunication2,
    CustomerFeedbackReview,
    LogErrorEmail,
    BatchResultEmail,
    Booking,
    BookingExtension,
    BookingReduction,
    ALDFlexOrdersReport,
    ALDFlexCampaignReport
}