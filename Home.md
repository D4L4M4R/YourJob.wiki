public static class LogFactory
{
    public static PlasmaLogSQL NewLog(int id = 1)
    {
        return new PlasmaLogSQL
        {
            Id = id,
            ActionType = 101,
            Date = DateTime.UtcNow,
            Message = $"Log {id}",
            Environment = "DEV",
            CampaignId = $"CAMP-{id:000}"
        };
    }
}


context.PlasmaLogs.Add(LogFactory.NewLog(1));
