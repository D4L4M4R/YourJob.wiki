var groupedRequests = data
    .GroupBy(x => x.Request.EntityId)
    .Select(g => g.MaxBy(x => x.Request.Date))
    .ToList();
