En:

var request = fixture.Build<RequestSQL>()
    .With(r => r.Id, 1)
    .Create();

Sigo recibiendo este error:

System.ArgumentException: 'The property "Id" is read-only. (Parameter 'propertyPicker')'