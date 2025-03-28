        public void SetCarMarketplaceFieldTypeRestrictions(IEnumerable<CarMarketplaceFieldTypeRestrictionSQL> fieldTypeRestrictions)
        {
            if (!(fieldTypeRestrictions?.Any() ?? false))
                throw new ArgumentNullException(nameof(fieldTypeRestrictions));

            // first create instances to avoid partial state update
            var instances = fieldTypeRestrictions.Select(t => new CarMarketplaceFieldTypeRestrictionSQL(t.FieldTypeRestriction, t.Required)).ToList();

            // update collection
            CarMarketplaceFieldTypeRestrictions.Clear();
            CarMarketplaceFieldTypeRestrictions.AddRange(instances);
        }



FieldTypeRestriction