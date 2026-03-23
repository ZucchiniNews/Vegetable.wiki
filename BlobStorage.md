## BlobStorage handles our interaction between Azure blobstorage and our Service and/or Control layer. 


### How does it connect to Azure?
**_containerClient** is our object holding information for the function, we're creating it with IConfiguration to pass into it our keypair containing our azure storage secret key + container("AzureblobStorage"),"zucchiniimages"


_The secret key is held inside a connection string in **Azure portal > App environment > connection string**_\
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
- **ContentType** is for identifying type so we can limit types e.g jpeg, png etc.
- **fileStream** is the actual byte data that we'll transfer over.

When uploading the files I'm just making sure they're publicly available so we by default can access them without manual intervention in Azure.


**PublicAccessType.Blob** is making the object public.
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
