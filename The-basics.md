To start using the Xablu.WebApiClient, simply create a new instance of the WebApiClient class. To make full use of the priority and rate limiting features of the Xablu.WebApiClient it is important that you reuse the instance of the WebApiClient class for all HTTP requests sent to the same base address. Common practice would be to create a singleton factory or if you use an inversion of control framework, to register the WebApiClient class with the inversion of control container as singleton. Below is a simple example using the [Swagger Petstore server](https://petstore.swagger.io) to show how to make a simple GET request.

> **NOTE:** the `Pet` object used in the example is simple class that was generated using the _Paste JSON as classes_ feature from Visual Studio. 

```cs
/// <summary>
/// An example service using the Swagger Petstore server (https://petstore.swagger.io), 
/// to demonstrate how to make a simple GET request using the Xablu.WebApiClient.
/// </summary>
internal class PetService
{
    private readonly IWebApiClient _webApiClient;

    public PetService(IWebApiClient webApiClient)
    {
        _webApiClient = webApiClient;
    }

    public async Task<IList<Pet>> GetSoldPets()
    {
        // Execute the GET request to https://petstore.swagger.io/v2/pet/findByStatus?status=sold,
        // the result will automatically be parsed into a list of inventory objects.
        var result = await _webApiClient.GetAsync<IList<Pet>>(
                Priority.UserInitiated,
                "/v2/pet/findByStatus?status=sold")
        .ConfigureAwait(false);

        return result;
    }
}
```
Calling the `PetService` could be as simple as:
```cs
// Normally you keep this instance around, preferably using a factory method that keeps it
// as a Singleton. 
var webApiClient = new WebApiClient("https://petstore.swagger.io");

var petService = new PetService(webApiClient);
var soldPets = await petService.GetSoldPets();
```

