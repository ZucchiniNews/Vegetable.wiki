_Missing Azure environment variable atm, I'm lazy sue me._
## BlobStorage handles our interaction between Azure blobstorage and our Service and/or Control layer. 


### How does it connect to Azure?
_containerClient is our object holding information for the function, we're creating it with Iconfiguration to pass into it our key containing our azure storage secretkey + container("AzureblobStorage"),"zucchiniimages"

Added Ilogger because I hate debugging without it.
``` csharp
    private readonly BlobContainerClient _containerClient;
    private readonly ILogger<BlobStorageRepository> _logger;

    public BlobStorageRepository(IConfiguration configuration, ILogger<BlobStorageRepository> logger)
    {
        _logger = logger;
        _containerClient = new BlobContainerClient(
            configuration.GetConnectionString("AzureBlobStorage"),"zucchiniimages"
        );
    }
```

### How does the upload work?
- ContentType is for identifying type so we can limit types e.g jpeg, png etc.
- fileStream is the actual byte data that we'll transfer over.

when uploading the files I'm just making sure they're publicly available so we by default can access them without manual intervention.
``` csharp
 public async Task<string> UploadFileAsync(string fileName, string contentType, Stream fileStream)
    {
        try
        {
            await _containerClient.CreateIfNotExistsAsync(PublicAccessType.Blob);
            var blobClient = _containerClient.GetBlobClient(fileName);
            await blobClient.UploadAsync(fileStream, new BlobHttpHeaders { ContentType = contentType });
            return blobClient.Uri.ToString();
        }
        catch (Exception ex)
        {
            _logger?.LogError(ex.ToString());
            throw;
        }
    }
```
