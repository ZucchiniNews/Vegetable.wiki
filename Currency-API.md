**step 1 : Creating DTO (Data Transfer Objects)**
- Dtos act as contracts between different layers of our application. They ensure that when when we fetch data from the external CurrencyFreaks API, we only receive and send the data  that our application actually needs and not other stuff un wanted.
* CurrencyRateDto
<img width="896" height="319" alt="image" src="https://github.com/user-attachments/assets/a040f409-af6c-471e-8d3e-88b9844a233d" />

* ExchangeRateDto
<img width="816" height="234" alt="image" src="https://github.com/user-attachments/assets/585e55e8-7f49-4aa9-907f-99531c8a3ae5" />

* CurrencyConversionDto
<img width="852" height="314" alt="image" src="https://github.com/user-attachments/assets/2b028c5b-eabb-4129-820a-ed84ce704a87" />




**Step 2 : Creating API Client**

Creating an API Client to encapsulates all communication logic with the external API. This is important, why ? because  if the external API changes its endpoints, response format, or authentication method, you only need to update the API client, not every place in your application that uses currency data.




