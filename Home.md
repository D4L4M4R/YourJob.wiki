            var restrictions = new List<RestrictionView>() {
                    new RestrictionView {
                        Code = 1,
                        Name = FieldTypeRestrictionValuesEnum.MaximumCompatibleNumberSeats.ToString(), Required = true
                    },
                };

            var newRestriction = new RestrictionView
            {
                Code = 2,
                Name = FieldTypeRestrictionValuesEnum.NumberOfDoors.ToString(),
                Required = false
            };

foreach (var originalRestriction in marketplaceDelegationDetailAPI.Restrictions){
}