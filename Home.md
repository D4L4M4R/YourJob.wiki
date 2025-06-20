El método GetViewEntitiesEvolutionExtended lo he cambiado para que quede así:

[ExcludeFromCodeCoverage]
public List<EvolutionExtendedSQL> GetViewEntitiesEvolutionExtended(string country, DateTime lastUpdate)
{
    using (var _dbContext = new SQLContext(connectionString))
    {
        return GetViewEntitiesEvolutionExtendedWithContext(_dbContext, country, lastUpdate);
    }
}

Cambiamos el test para que testee este método:

        internal virtual List<EvolutionExtendedSQL> GetViewEntitiesEvolutionExtendedWithContext(SQLContext _dbContext, string country, DateTime lastUpdate)
        {
            List<EvolutionExtendedSQL> results;

            if (country != string.Empty)
            {
                results = _dbContext.EntitiesEvolutionExtended.Where(x => x.Locale == country && x.LastUpdateOmega >= lastUpdate).ToList();
            }
            else
            {
                results = _dbContext.EntitiesEvolutionExtended.Where(x => x.LastUpdateOmega >= lastUpdate).ToList();
            }

            return results;
        }

Pero no cambies el nombre. Se seguirá llamando GetEntitiesEvolutionExtended_ShouldReturnAllResults