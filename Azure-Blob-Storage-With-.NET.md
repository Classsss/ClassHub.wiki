https://learn.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-dotnet?tabs=visual-studio%2Cmanaged-identity%2Croles-azure-portal%2Csign-in-azure-cli%2Cidentity-visual-studio

# 세팅
## Nuget Packaage 설치
`Azure.Storage.Blobs`

`Azure.Identity`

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
주의 : Visual Studio 에 로그인 한 계정이 Azure 상에서 권한 부여가 되어있어야 함.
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
var blobServiceClient = new BlobServiceClient(
        new Uri("https://classhubfilestorage.blob.core.windows.net"),
        new DefaultAzureCredential());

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
string localPath = "data";
Directory.CreateDirectory(localPath);
string fileName = "quickstart" + Guid.NewGuid().ToString() + ".txt";
string localFilePath = Path.Combine(localPath, fileName);

// Write text to the file
await File.WriteAllTextAsync(localFilePath, "Hello, World!");

// Get a reference to a blob
BlobClient blobClient = containerClient.GetBlobClient(fileName);

Console.WriteLine("Uploading to Blob storage as blob:\n\t {0}\n", blobClient.Uri);

// Upload data from the local file
await blobClient.UploadAsync(localFilePath, true);
```