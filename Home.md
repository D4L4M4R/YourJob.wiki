if (fieldTypeRestrictions.Select(r => r.FieldTypeRestriction).Distinct().Count() != fieldTypeRestrictions.Count())
	throw new InvalidOperationException("Duplicate FieldTypeRestriction found");
