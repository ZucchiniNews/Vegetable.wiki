**step 1 : Creating DTO (Data Transfer Objects)**
- Dtos act as contracts between different layers of our application. They ensure that when when we fetch data from the external CurrencyFreaks API, we only receive and send the data  that our application actually needs and not other stuff un wanted.
* CurrencyRateDto
```Csharp
namespace Zucchinimvc.Models.DTOs.CurrencyDTOs
{
    public class CurrencyRateDto
    {
        public Dictionary<string, decimal> Rates { get; set; } = new Dictionary<string, decimal>();
        public string Base { get; set; } = string.Empty;
        public DateTime Date { get; set; }
        public bool Success { get; set; }

    }
}
```

* ExchangeRateDto
```Csharp
namespace Zucchinimvc.Models.DTOs.CurrencyDTOs
{
    public class ExchangeRateDto
    {
        public string CurrencyCode { get; set; } = string.Empty;
        public decimal Rate { get; set; }
        public DateTime LastUpdated { get; set; }
    }
}
```


* CurrencyConversionDto
```Csharp
namespace Zucchinimvc.Models.DTOs.CurrencyDTOs
{
    public class CurrencyConversionDtos
    {
        public decimal Amount { get; set; }
        public string FromCurrency { get; set; } = string.Empty;
        public string ToCurrency { get; set; } = string.Empty;
        public decimal ConvertedAmount { get; set; }
        public decimal Rate { get; set; }
    }
}
```




**Step 2 : Creating API Client**

Creating an API Client to encapsulates all communication logic with the external API. This is important, why ? because  if the external API changes its endpoints, response format, or authentication method, you only need to update the API client, not every place in your application that uses currency data.




