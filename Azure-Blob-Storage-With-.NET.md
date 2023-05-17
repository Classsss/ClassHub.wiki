https://learn.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-dotnet?tabs=visual-studio%2Cmanaged-identity%2Croles-azure-portal%2Csign-in-azure-cli%2Cidentity-visual-studio

## Nuget Package 설치
`Azure.Storage.Blobs`

서버 측에서만 필요할 것으로 예상이 되어 ClassHub.Server에 설치

![image](https://github.com/Classsss/ClassHub/assets/37506142/ef8e30b3-9ff3-4a34-b3bd-6330dd7c4224)

## 세팅
주의 : Visual Studio 에 로그인 한 계정이 Azure 상에서 권한 부여가 되어있어야 함.

```cs
using Azure.Storage.Blobs;
using Azure.Storage.Blobs.Models;
using System;
using System.IO;
using Azure.Identity;

// TODO: Replace <storage-account-name> with your actual storage account name
var blobServiceClient = new BlobServiceClient(
        new Uri("https://<storage-account-name>.blob.core.windows.net"),
        new DefaultAzureCredential());
```