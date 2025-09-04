var memCache = new MemoryCache(new MemoryCacheOptions());
var service = new ModelsService(memCache, TimeSpan.FromMinutes(10));
