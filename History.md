## History handles our interaction between Azure Tablestorage and our Service and/or Control layer.

### How does it connect to Azure?
**_tableClient** is our object holding information for the function, we're creating it with IConfiguration to pass into it our keypair containing our azure storage secret key + container("AzureStorage"),"tableName"


_The secret key is held inside a connection string in **Azure portal > App environment > connection string**_\
Added Ilogger for debugging purposes, they're silent inside Azure without them.
```csharp 
private readonly TableClient _tableClient;
    private readonly ILogger<HistoryRepository<T>> _logger;
    public HistoryRepository(IConfiguration configuration, ILogger<HistoryRepository<T>> logger, string tableName)
    {
        _logger = logger;
        _tableClient = new TableClient(
            configuration.GetConnectionString("AzureStorage"), tableName
            );
    }
```


### We're using .Upsert to upload, it's a combination of insert & update 

## How is it retrieved?
- **partitionKey** is our identifier e.g. weather-Stockholm, currency-sek
- **days** gives us a range e.g.  ```csharp days = 20``` we'd get all matches from the last 20 days
```csharp
  public async Task<IEnumerable<T>> GetDailyHistoryAsync(string partitionKey, int days)
    {
        try
        {
            var from = DateTime.UtcNow.AddDays(-days).ToString("yyyy-MM-dd");
            var results = new List<T>();
            await foreach (var entity in _tableClient.QueryAsync<T>(
                e => e.PartitionKey == partitionKey && e.RowKey.CompareTo(from) >= 0))
            {
                results.Add(entity);
            }
            return results;
        }
```


## Generic repository because we're storing two sets of historic data
Nothing too new, except the **new()**, apparently c# doesn't allow parameterless construction of generic types like normaly for generic types. The solution is to use **new()** to only allow parameterless construction.
```csharp
public class HistoryRepository<T> : IHistoryRepository<T> where T : class, ITableEntity, new()
```


## Middleware
Here you can see we give tableName it's proper init.
```csharp
builder.Services.AddSingleton<IHistoryRepository<WeatherHistoryEntity>>(sp =>
    new HistoryRepository<WeatherHistoryEntity>(
        sp.GetRequiredService<IConfiguration>(),
        sp.GetRequiredService<ILogger<HistoryRepository<WeatherHistoryEntity>>>(),
        "ExternalApiHistory"
    ));
```