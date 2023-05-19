https://learn.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-dotnet?tabs=visual-studio%2Cmanaged-identity%2Croles-azure-portal%2Csign-in-azure-cli%2Cidentity-visual-studio

# 세팅
## Nuget Package 설치
`Azure.Storage.Blobs` : BlobStorage 작업에 필요한 패키지  
  
`Azure.Identity` : 로컬에서 Azure에 접근하기 위해 필요한 인증 관련 패키지  
  
`Azure.Security.KeyVault.Secrets` : StorageKey 등 중요한 비밀 키들을 저장하는 저장소에 접근하기 위해 필요한 패키지  
  
서버 측에서만 필요할 것으로 예상이 되어 ClassHub.Server에 설치  
  
![image](https://github.com/Classsss/ClassHub/assets/37506142/ef8e30b3-9ff3-4a34-b3bd-6330dd7c4224)

## Azure Blob Storage의 구조
![image](https://github.com/Classsss/ClassHub/assets/37506142/5cee2451-49f5-4938-8de3-9a8dd73b4c10)
1. 파일 하나하나가 Blob이라는 단위로 불린다.
2. Blob은 Container에 의해서 분류된다. (강의 컨테이너, 강의자료 컨테이너)
3. Container는 Storage Account에 속해있다.

**각각의 요소가 .NET에선 어떻게 불리는가?**
* The storage account <-> BlobServiceClient
* A container in the storage account <-> BlobContainerClient
* A blob in the container <-> BlobClient

## Azure Storage Account를 불러오는 코드 추가
주의 : 로컬에서 ClassHub 테스트를 하려면 Visual Studio 에 로그인 한 계정이 Azure 상에서 권한 부여가 되어있어야 함. (문의 바람)
```cs
using Azure.Identity;
using Azure.Storage.Blobs;
using Azure.Storage.Blobs.Models;

var blobServiceClient = new BlobServiceClient(
                new Uri("https://classhubfilestorage.blob.core.windows.net"),
                new DefaultAzureCredential()
);
```
![image](https://github.com/Classsss/ClassHub/assets/37506142/537a06c0-0a42-4158-ba84-49e6e0c07a42)

아래 Blob Storage 관련 작업 수행 시 인증 오류가 뜨면 위 사진과 같이 자격 증명을 갱신 할 것

## Create a container
```cs
// Create a unique name for the container
// 고유한 컨테이너 이름 생성
string containerName = "byungmeo" + Guid.NewGuid().ToString();

// Create the container and return a container client object
// 컨테이너를 생성함과 동시에 컨테이너 객체를 반환받음
BlobContainerClient containerClient = await blobServiceClient.CreateBlobContainerAsync(containerName);
```
![image](https://github.com/Classsss/ClassHub/assets/37506142/637c0fc9-f8e7-4667-93b4-274659c59e43)

## Upload a blob to a container
```cs
// Create a local file in the ./data/ directory for uploading and downloading
// 로컬에 임의의 파일 생성
string localPath = "data";
Directory.CreateDirectory(localPath);
string fileName = "quickstart" + Guid.NewGuid().ToString() + ".txt";
string localFilePath = Path.Combine(localPath, fileName);

// Write text to the file
await File.WriteAllTextAsync(localFilePath, "Hello, World!");

// Get a reference to a blob
// Blob 컨테이너로부터 filename에 해당하는 Blob의 참조를 가져옴 (빈 껍데기일 것이다)
BlobClient blobClient = containerClient.GetBlobClient(fileName);

Console.WriteLine("Uploading to Blob storage as blob:\n\t {0}\n", blobClient.Uri);

// Upload data from the local file
// 로컬에 있는 파일을 Blob에 업로드
await blobClient.UploadAsync(localFilePath, true);
```

## List blobs in a container
```cs
// List all blobs in the container
await foreach (BlobItem blobItem in containerClient.GetBlobsAsync()) {
    Console.WriteLine(blobItem.Name);
}
```

## Download a blob
Blob을 로컬에 다운로드 받는 것인데,
아마 우리 프로젝트에선 필요 없을 것이다
```cs
// 로컬(ClassHub Web Server를 구동 중인 컴퓨터) 바탕화면의 경로를 알아냄
string downloadFilePath = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) + "/DOWNLOADED.txt";
await Console.Out.WriteLineAsync($"\nDownloading blob to\n\t{downloadFilePath}");

// 다운로드 후 응답을 확인 (200번대면 다운로드가 잘 되었다는 뜻)
var response = await blobClient1.DownloadToAsync(downloadFilePath);
await Console.Out.WriteLineAsync($"\tResponse Status: {response.Status}\n");
```

## Delete a blob
```cs
await Console.Out.WriteLineAsync("Deleting blob...");
response = await blobClient1.DeleteAsync();
await Console.Out.WriteLineAsync($"\tResponse Status: {response.Status}\n");
```

## Delete a container
```cs
// Container를 삭제하면 내부 blob도 함께 정리된다.
await Console.Out.WriteLineAsync("Deleting blob container...");
response = await containerClient.DeleteAsync();
await Console.Out.WriteLineAsync($"\tResponse Status: {response.Status}\n");
```

## Generage SAS Uri
SAS Uri란 쉽게 말하자면 파일 다운로드 링크 같은 것  
하지만, 절대적인 것이 아니고, 유효 기간이 있는 링크이다.  
링크 유효 기간을 설정 후 해당 기간이 지나면 다운로드 링크가 무효화 되는 개념  
  
SAS Uri를 생성하기 위해서는 Blob Storage의 Account Key(일종의 만능 키)가 필요하다.  
이러한 만능 키를 코드에 노출 시키면 보안에 취약하기 때문에  
비밀 키를 Azure Key Vault 라는 곳에 저장 후 불러오게 된다.  
  
Azure Key Vault에 접근하기 위해서는 BlobServiceClinet를 불러왔던 때와 마찬가지로  
Visual Studio에 로그인 되어있는 계정을 보고 접근 권한이 있는지 확인 후 비밀 키를 건네준다.  
(클라우드에 배포된 우리 앱에서는 다르게 동작하는데 어쨋든 될 것이다)  
```cs
await Console.Out.WriteLineAsync("Load Secret Key...");

// Key Vault 인스턴스를 받아온다. (인증은 로컬 기준으로 Visual Studio 계정을 보고 이루어진다)
string keyVaultUrl = "https://azureblobsecret.vault.azure.net/";
var secretClient = new SecretClient(vaultUri: new Uri(keyVaultUrl), credential: new DefaultAzureCredential());

// Key Vault에 저장된 비밀 키 인스터스를 받아온다.
string secretName = "StorageAccountKey";
KeyVaultSecret secret = secretClient.GetSecret(secretName);

// 비밀 키 인스턴스로부터 Value를 뽑아낸다 (Storage Account Key, 만능 키)
// 예시로써 비밀 키를 출력하도록 하였지만 절대 이 Key를 외부에 노출해서는 안된다.
var storageAccountKey = secret.Value;
await Console.Out.WriteLineAsync($"\tstorageAccountKey: {storageAccountKey}\n");

// SAS Uri를 생성하기 위해 필요한 SAS Token이 필요하다.
// SAS Token에는 생성되는 SAS Uri의 유효기간 등 다양한 정보가 담긴다.
// SAS Token 생성을 위한 Builder를 선언한다.
await Console.Out.WriteLineAsync($"Generating SAS Uri...");
BlobSasBuilder sasBuilder = new BlobSasBuilder() {
    BlobContainerName = containerClient.Name,
    BlobName = blobClient1.Name,
    Resource = "b", // 공유 리소스를 뜻함 (공식 문서 참고)
    StartsOn = DateTime.UtcNow, // 시작 날짜는 현재
    ExpiresOn = DateTime.UtcNow.AddHours(1) // 종료 날짜는 1시간 뒤
};

// SAS Token에는 읽기, 쓰기 등 다양한 권한을 부여할 수 있다.
// 읽기(다운로드) 권한만 부여 해주도록 하자.
sasBuilder.SetPermissions(BlobSasPermissions.Read);

// 앞서 선언한 Builder를 통해 SAS Token을 생성한다.
// 이 때 필요한 정보가 Account Name과 Account Key다. 이는 철저히 보호되어야 함을 유의
string sasToken = sasBuilder.ToSasQueryParameters(new StorageSharedKeyCredential(containerClient.AccountName, storageAccountKey)).ToString();

// 각 Blob에는 고유한 Uri가 있는데, Query String으로 SAS Token을 주면 다운로드 가능한 SAS Uri가 된다.
UriBuilder sasUri = new UriBuilder(blobClient1.Uri) {
    Query = sasToken
};

// 이제 이 downloadLink를 ClassHub Web Client측에 넘겨 다운로드 되도록 유도하면 된다.
string downloadLink = sasUri.ToString();
await Console.Out.WriteLineAsync($"\tSAS Uri: {downloadLink}\n");
```

## 전체 코드
```cs
using Azure.Identity;
using Azure.Security.KeyVault.Secrets;
using Azure.Storage;
using Azure.Storage.Blobs;
using Azure.Storage.Blobs.Models;
using Azure.Storage.Sas;
using Microsoft.AspNetCore.Mvc;

// POST api/<BlobController>
[HttpPost]
public async void Post() {
    await Console.Out.WriteLineAsync("Load Secret Key...");
    string keyVaultUrl = "https://azureblobsecret.vault.azure.net/";
    var secretClient = new SecretClient(vaultUri: new Uri(keyVaultUrl), credential: new DefaultAzureCredential());
    string secretName = "StorageAccountKey";
    KeyVaultSecret secret = secretClient.GetSecret(secretName);
    var storageAccountKey = secret.Value;
    await Console.Out.WriteLineAsync($"\tstorageAccountKey: {storageAccountKey}\n");

    string storageUri = "https://classhubfilestorage.blob.core.windows.net/";
    var blobServiceClient = new BlobServiceClient(
        new Uri(storageUri),
        new DefaultAzureCredential()
    );
    await Console.Out.WriteLineAsync($"StorageAccount Name: {blobServiceClient.AccountName}\n");

    // Create a unique name for the container
    // 고유한 컨테이너 이름 생성
    string containerName = "byungmeo" + Guid.NewGuid().ToString();

    // Create the container and return a container client object
    // 컨테이너를 생성함과 동시에 컨테이너 객체를 반환받음
    await Console.Out.WriteLineAsync("Creating Blob Container...");
    BlobContainerClient containerClient = await blobServiceClient.CreateBlobContainerAsync(containerName);
    await Console.Out.WriteLineAsync($"\tBlobContainer Name: {containerClient.Name}\n");

    // Get a reference to a blob
    BlobClient blobClient1 = containerClient.GetBlobClient("test1.txt");
    {
        await Console.Out.WriteLineAsync($"BlobClient Name: {blobClient1.Name}\n");

        // Upload data from the local file
        await Console.Out.WriteLineAsync("Uploading a blob to a Container...");
        var uploadResponse = await blobClient1.UploadAsync(new MemoryStream(System.Text.Encoding.UTF8.GetBytes("Hello, World!")), overwrite: true);
        await Console.Out.WriteLineAsync($"\tResponse: {uploadResponse.ToString()}\n");
    }

    // Get a reference to a blob
    BlobClient blobClient2 = containerClient.GetBlobClient("test2.txt");
    {
        await Console.Out.WriteLineAsync($"BlobClient Name: {blobClient2.Name}\n");

        // Upload data from the local file
        await Console.Out.WriteLineAsync("Uploading a blob to a Container...");
        var uploadResponse = await blobClient2.UploadAsync(new MemoryStream(System.Text.Encoding.UTF8.GetBytes("Hello, World!")), overwrite: true);
        await Console.Out.WriteLineAsync($"\tResponse: {uploadResponse.ToString()}\n");
    }

    await Console.Out.WriteLineAsync($"Generating SAS Uri...");
    // Create a SAS token that's valid for one hour.
    BlobSasBuilder sasBuilder = new BlobSasBuilder() {
        BlobContainerName = containerClient.Name,
        BlobName = blobClient1.Name,
        Resource = "b",
        StartsOn = DateTime.UtcNow,
        ExpiresOn = DateTime.UtcNow.AddHours(1)
    };

    sasBuilder.SetPermissions(BlobSasPermissions.Read);

    string sasToken = sasBuilder.ToSasQueryParameters(new StorageSharedKeyCredential(containerClient.AccountName, storageAccountKey)).ToString();

    // Now you can use the SAS token to create a download link
    UriBuilder sasUri = new UriBuilder(blobClient1.Uri) {
        Query = sasToken
    };
    string downloadLink = sasUri.ToString();
    await Console.Out.WriteLineAsync($"\tSAS Uri: {downloadLink}\n");

    // List all blobs in the container
    await Console.Out.WriteLineAsync("Listing blobs...");
    await foreach(BlobItem blobItem in containerClient.GetBlobsAsync()) {
        await Console.Out.WriteLineAsync($"\t{blobItem.Name}");
    }

    // Download the blob's contents and save it to a file
    string downloadFilePath = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) + "/DOWNLOADED.txt";
    await Console.Out.WriteLineAsync($"\nDownloading blob to\n\t{downloadFilePath}");
    var response = await blobClient1.DownloadToAsync(downloadFilePath);
    await Console.Out.WriteLineAsync($"\tResponse Status: {response.Status}\n");

    // Clean up
    await Console.Out.WriteLineAsync("Press any key to begin clean up");
    Console.ReadLine();

    await Console.Out.WriteLineAsync("Deleting blob...");
    response = await blobClient1.DeleteAsync();
    await Console.Out.WriteLineAsync($"\tResponse Status: {response.Status}\n");

    // Container를 삭제하면 내부 blob도 함께 정리된다.
    await Console.Out.WriteLineAsync("Deleting blob container...");
    response = await containerClient.DeleteAsync();
    await Console.Out.WriteLineAsync($"\tResponse Status: {response.Status}\n");

    await Console.Out.WriteLineAsync("Done");
}
```