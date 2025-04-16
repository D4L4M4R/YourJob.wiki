En:
    var request = fixture.Build<RequestSQL>()
        .With(x => x.Id, 1)
        .Create();

Me da el error:

System.ArgumentException: 'The property "Id" is read-only. (Parameter 'propertyPicker')'