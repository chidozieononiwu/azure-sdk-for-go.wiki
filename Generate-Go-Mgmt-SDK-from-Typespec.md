# Getting Started
## Prerequisites
- [Node.js 18.x LTS](https://nodejs.org/en/download) or later
- [Go 1.23.x](https://go.dev/doc/install) or later
- Identify the `tspconfig.yaml` file for your package in the `REST` repo and ensure there is a configuration for the Go SDK similar to that shown below.

     ```yaml
     options:
       "@azure-tools/typespec-go":
         service-dir: "SERVICE_DIRECTORY_NAME"
         package-dir: "PACKAGE_DIRECTORY_NAME"
         module: "github.com/Azure/azure-sdk-for-go/{service-dir}/{package-dir}"
         fix-const-stuttering: true
         flavor: "azure"
         generate-examples: true
         generate-fakes: true
         head-as-boolean: true
         inject-spans: true
         remove-unreferenced-types: true
    ```
- Local Clone of Rest Spec Repo Fork

  ```
    git clone https://github.com/{YOUR_GITHUB_USERNAME}/azure-rest-api-specs.git
  ```
- Local Clone of Go Language Repo Fork

  ```
    git clone https://github.com/{YOUR_GITHUB_USERNAME}/azure-sdk-for-go.git
  ```

## Steps
1. Complete the prerequisites listed above
2. Run [automation_init.sh](https://github.com/Azure/azure-sdk-for-go/blob/main/eng/scripts/automation_init.sh)

   ```
     ./automation_init.sh output.json
   ```
3. Create a `generatedInput.json` file locally similar to that shown below

   ```json
      {
        "dryRun": false,
        "specFolder": "../../../../../azure-rest-api-specs",
        "headSha": "02fd905efd0d7a6bc1ccfb5398de65d7391f709d",
        "headRef": "refs/pull/31640/merge",
        "repoHttpsUrl": "https://github.com/Azure/azure-rest-api-specs",
        "trigger": "pullRequest",
        "changedFiles": [
           "specification/storage/resource-manager/Microsoft.Storage/stable/2024-01-01/examples/StorageAccountCreateObjectReplicationPolicyOnDestination.json",
           "specification/storage/resource-manager/Microsoft.Storage/stable/2024-01-01/examples/StorageAccountCreateObjectReplicationPolicyOnSource.json",
           "specification/storage/resource-manager/Microsoft.Storage/stable/2024-01-01/examples/StorageAccountGetObjectReplicationPolicy.json",
           "specification/storage/resource-manager/Microsoft.Storage/stable/2024-01-01/examples/StorageAccountListObjectReplicationPolicies.json",
           "specification/storage/resource-manager/Microsoft.Storage/stable/2024-01-01/examples/StorageAccountUpdateObjectReplicationPolicyOnDestination.json",
           "specification/storage/resource-manager/Microsoft.Storage/stable/2024-01-01/examples/StorageAccountUpdateObjectReplicationPolicyOnSource.json",
           "specification/storage/resource-manager/Microsoft.Storage/stable/2024-01-01/storage.json"
        ],
        "installInstructionInput": {
          "isPublic": false,
          "downloadUrlPrefix": "Azure/31640/azure-sdk-for-go/",
          "downloadCommandTemplate": "curl -L \"{URL}\" -o {FILENAME}",
          "trigger": "pullRequest"
        },
        "relatedReadmeMdFiles": [
          "specification/storage/resource-manager/readme.md"
        ]
      }
   ```
4. Run 








