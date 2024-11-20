# Getting Started
## Prerequisites
- [Node.js 18.x LTS](https://nodejs.org/en/download) or later
- [Go 1.23.x](https://go.dev/dl/) or later

## Repo Setup
- Fork and clone the `SDK` ([azure-sdk-for-go](https://github.com/Azure/azure-sdk-for-go)) repo.
- Create a branch in the `SDK` repo to work on.
- Make sure your TypeSpec definition is merged into `main` branch of the `REST` ([azure-rest-api-specs](https://github.com/Azure/azure-rest-api-specs)) repo.

## Project Service Name and Package Name
- **Service Name**: The short name of the Azure service, consistent across all SDK language repos. It is also, the name of the parent directory under the specifications directory of the `REST` repo that contains the API definitions.

## Project Folder Structure

## Generating SDK Code with MPG

### 1. Configure Python Emitter in tspconfig.yaml
Identify the `tspconfig.yaml` file for your package in the `REST` repo and ensure there is a configuration for the Go SDK.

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

### 2. Install Autorest
```cmd
npm install -g autorest@latest
```

### 3. Install TypeSpec Client Generator
```cmd
npm install -g @azure-tools/typespec-client-generator-cli
```









