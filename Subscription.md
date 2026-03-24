## Subscription handles our connection to our database and Serivices/Controllers

Primary functions are to fetch, add and update without delete functionality. _Can't imagine we'd delete rather than inactivate._


Used include so we can use SubsciptionType inside service layer.

```csharp
	public async Task<Subscription?> GetByIdAsync(int id)
	{
		try
        {
            return await _context.Subscriptions
                .Include(s => s.SubscriptionType)
                .FirstOrDefaultAsync(s => s.Id == id);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex.ToString());
            throw;
        }
	}
```
