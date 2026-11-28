# Phase 10 — Azure Infrastructure Automation

## Smakonnect Tech Innovation | Azure Infrastructure Administration

**Focus:** Azure PowerShell, Azure CLI, Infrastructure as Code, Azure Bicep, reusable infrastructure design, deployment validation and automation.

---

**Navigation:** [1](#1-executive-summary) · [2](#2-azure-automation-and-resource-manager) · [3](#3-administration-environment-and-authentication) · [4](#4-azure-powershell-inventory-automation) · [5](#5-azure-cli-inventory-automation) · [6](#6-infrastructure-as-code-and-bicep-fundamentals) · [7](#7-storage-account-provisioning) · [8](#8-reusable-modules-and-dependencies) · [9](#9-compilation-validation-what-if-and-deployment) · [10](#10-advanced-bicep-variables-functions-and-decorators) · [11](#11-secure-parameters) · [12](#12-arrays-objects-conditions-and-loops) · [13](#13-integrated-infrastructure-automation) · [14](#14-automated-compilation-and-cicd-foundations) · [15](#15-troubleshooting-and-technical-lessons) · [16](#16-security-governance-and-cost-management) · [17](#17-validation-results-and-professional-skills) · [18](#18-technical-references-and-conclusion)

## 1. Executive summary

As cloud environments grow, manually creating, configuring and monitoring resources becomes increasingly difficult. Manual administration introduces inconsistencies, configuration errors, security risks and unnecessary operational overhead.

In this phase, I developed an infrastructure automation framework for Smakonnect Tech Innovation using Azure PowerShell, Azure CLI and Azure Bicep.

The implementation progressed from basic administrative scripting and automated resource inventory to declarative infrastructure provisioning, reusable modules, dynamic resource naming, parameter validation, conditional deployments and resource loops.

Rather than simply deploying resources, I focused on understanding how Azure processes infrastructure configurations, manages resource dependencies, validates deployment requests and protects sensitive information.

### Key accomplishments

- Developed reusable Azure PowerShell and Azure CLI inventory scripts.
- Automated virtual machine reporting in CSV and JSON formats.
- Deployed and verified a Bicep-managed test storage account.
- Developed reusable storage and networking modules.
- Implemented parameter validation and secure parameter handling.
- Designed dynamic infrastructure templates using arrays, objects, conditions and loops.
- Implemented implicit resource dependencies.
- Used Azure validation and What-If to assess deployment changes.
- Developed an automated Bicep compilation workflow.
- Troubleshot Cloud Shell persistence, authentication and command execution issues.

The project demonstrates practical infrastructure administration skills applicable to Azure administration, systems administration, managed service providers (MSPs) and cloud infrastructure engineering.

---

## 2. Azure automation and Resource Manager

Infrastructure automation uses scripts and templates to perform repeatable tasks. Instead of opening 100 VMs individually in the portal, an administrator can retrieve their names, sizes and power states with one script. Infrastructure as Code (IaC) extends this approach to provisioning resources consistently.

```text
Azure Portal    Azure CLI    Azure PowerShell
     |              |               |
     +--------------+---------------+
                    |
          Azure Resource Manager
                    |
        Azure Resource Providers
                    |
     +--------------+---------------+
     |              |               |
   Compute       Networking       Storage
```

A resource provider is an Azure service responsible for managing particular resource types.

| Resource provider | Resources managed |
|---|---|
| Microsoft.Compute | Virtual machines and managed disks |
| Microsoft.Network | Virtual networks, NSGs and network interfaces |
| Microsoft.Storage | Storage accounts |
| Microsoft.Resources | Resource groups and deployments |
| Microsoft.OperationalInsights | Log Analytics workspaces |

For example:

```bicep
resource storageAccount 'Microsoft.Storage/storageAccounts@2023-05-01'
```

This declaration identifies the Microsoft.Storage resource provider, the storageAccounts resource type and the API version used to describe the resource.

Azure operations can be divided into two major categories.

The **management plane** controls the infrastructure itself. Examples include creating storage accounts, resizing virtual machines and modifying virtual networks.

The **data plane** interacts with the data or functionality provided by a resource. Examples include uploading blobs, accessing Azure Files and reading application data.

The automation exercises in this phase primarily focused on management-plane operations.

Understanding this distinction is important because permission to manage a resource does not automatically grant permission to access all data stored within that resource.

| Feature | Azure PowerShell | Azure CLI |
|---|---|---|
| Command structure | Verb-Noun cmdlets | Command groups and subcommands |
| Example | Get-AzVM | az vm list |
| Data handling | PowerShell objects | Structured command output |
| Filtering | PowerShell expressions | JMESPath queries |
| Automation | PowerShell scripts | Shell scripts and automation pipelines |
| Typical use | Microsoft infrastructure administration | Cross-platform cloud administration |

Both tools are valuable. The appropriate choice depends on the administrator's environment, scripting requirements and operational workflow.

---

## 3. Administration environment and authentication

| Configuration | Details |
|---|---|
| Organization | Smakonnect Tech Innovation |
| Resource group | rg-smakonnect-lab-01 |
| Primary Azure region | Canada Central |
| Subscription | Visual Studio Professional |
| Administration workstation | MacBook |
| Operating system | macOS |
| Development environment | Visual Studio Code |
| PowerShell version | 7.4.6 |
| Azure CLI version | 2.93.0 |
| Bicep CLI version | 0.49.2 |
| Deployment scope | Resource group |

The initial automation exercises were performed using Azure Cloud Shell.

Azure Cloud Shell provides a browser-based administration environment containing Azure management tools. However, file persistence and Bicep availability issues interrupted the development workflow.

To improve reliability, I migrated the project to a local macOS development environment using Visual Studio Code.

The local environment provides:

- Persistent project files.
- Greater control over installed tools.
- Integrated source-code editing.
- PowerShell and Azure CLI execution.
- Bicep syntax highlighting and IntelliSense.
- Easier access to generated reports and documentation.

```powershell
az login
```

This command authenticates the administrator to Azure through an interactive sign-in process.

The active subscription was verified using:

```powershell
az account show --output table
```

Verifying the active subscription is important because administrators may have access to multiple subscriptions. Executing deployment or deletion commands against the wrong subscription could affect unrelated infrastructure.

```powershell
Connect-AzAccount
```

The active PowerShell context was verified using:

```powershell
Get-AzContext
```

The resource group was subsequently retrieved using:

```powershell
Get-AzResourceGroup -Name "rg-smakonnect-lab-01"
```

Successful execution confirmed that the authenticated account could retrieve information about the intended resource group.

Azure CLI and Azure PowerShell maintain separate authentication contexts. Authenticating successfully with one does not necessarily authenticate the other.

During the migration to macOS, Azure PowerShell encountered an authentication broker error.

Device-code authentication was also blocked by an organizational authentication restriction.

The issue was resolved by modifying the current user's Azure PowerShell authentication configuration:

```powershell
Update-AzConfig -EnableLoginByWam $false -Scope CurrentUser
```

Interactive browser authentication was then completed successfully.

This changed the local authentication method; it did not disable organizational authentication policies or MFA requirements.

The MacBook sends authenticated management requests to Azure; the VMs remain hosted in Azure. Authentication establishes identity; Azure RBAC determines permitted actions.

---

## 4. Azure PowerShell inventory automation

**Source:** `scripts/Get-SmakonnectVMInventory.ps1`

```powershell
$ResourceGroup = "rg-smakonnect-lab-01"
$ProjectRoot = Split-Path -Parent $PSScriptRoot
$ReportPath = "$ProjectRoot/reports/VMInventory.csv"

$VMs = Get-AzVM -ResourceGroupName $ResourceGroup -Status

$Inventory = foreach ($VM in $VMs) {
    [PSCustomObject]@{
        VMName = $VM.Name
        ResourceGroup = $VM.ResourceGroupName
        Location = $VM.Location
        VMSize = $VM.HardwareProfile.VmSize
        OSType = $VM.StorageProfile.OsDisk.OsType
        PowerState = $VM.PowerState
    }
}

$Inventory | Export-Csv -Path $ReportPath
$Inventory | Format-Table -AutoSize

Write-Host "Inventory exported to $ReportPath"
```

| Component | Explanation |
|---|---|
| $ResourceGroup | Stores the target resource group name |
| $PSScriptRoot | Identifies the directory containing the running script |
| Split-Path -Parent | Retrieves the parent directory |
| $ProjectRoot | Stores the main project directory |
| $ReportPath | Defines the CSV report destination |
| Get-AzVM | Retrieves Azure virtual machine objects |
| -Status | Includes runtime status information |
| foreach | Processes each virtual machine individually |
| [PSCustomObject] | Creates a structured PowerShell object |
| Export-Csv | Writes structured information into a CSV file |
| Format-Table | Displays information in a readable table |
| Write-Host | Displays an execution confirmation |

Hardcoding a complete local path makes a script dependent on a particular computer or user account.

For example:

```powershell
$ReportPath = "/Users/example/Projects/Smakonnect/reports/VMInventory.csv"
```

This path may not exist on another administrator's workstation.

Using `$PSScriptRoot` allows the script to determine its own location dynamically.

This improves portability, provided the expected project directory structure is maintained.

| Power state | Meaning |
|---|---|
| Running | Virtual machine is operating |
| Stopped | Virtual machine is stopped but may remain allocated |
| Deallocated | Azure has released the allocated compute capacity |

A deallocated virtual machine generally stops incurring VM compute charges. However, associated resources such as managed disks and certain networking resources may continue to incur charges.

This makes automated power-state reporting useful for cloud cost management.

The script was successfully executed against the existing Windows and Linux virtual machines.

The generated inventory included:

- VM names.
- Resource groups.
- Azure regions.
- VM sizes.
- Operating system types.
- Power states.

The CSV report was successfully generated and its contents were inspected.

**Generated report:** `reports/VMInventory.csv`

![Azure PowerShell VM Inventory](/phase-10-infrastructure-automation/screenshots/01-azure-powershell-inventory.png)

In an enterprise environment, a similar script could support infrastructure audits, asset management, capacity planning, cost reviews and scheduled operational reporting.

---

## 5. Azure CLI inventory automation

**Source:** `scripts/Get-SmakonnectVMInventory-CLI.ps1`

```powershell
$ResourceGroup = "rg-smakonnect-lab-01"
$ProjectRoot = Split-Path -Parent $PSScriptRoot
$ReportPath = "$ProjectRoot/reports/VMInventory-CLI.json"

$Inventory = az vm list `
    --resource-group $ResourceGroup `
    --show-details `
    --query "[].{VMName:name,ResourceGroup:resourceGroup,Location:location,VMSize:hardwareProfile.vmSize,OSType:storageProfile.osDisk.osType,PowerState:powerState}" `
    --output json

if ($LASTEXITCODE -ne 0) {
    throw "Azure CLI inventory collection failed."
}

$Inventory | Set-Content $ReportPath -ErrorAction Stop

Get-Content $ReportPath

Write-Host "Inventory exported to $ReportPath"
```

| Component | Purpose |
|---|---|
| az vm list | Retrieves Azure virtual machines |
| --resource-group | Limits the query to a specific resource group |
| --show-details | Retrieves additional VM information |
| --query | Filters and transforms returned information |
| --output json | Formats the results as JSON |

JMESPath is a query language used to extract and transform information from JSON data.

Azure CLI uses JMESPath through the `--query` argument.

For example:

```powershell
az vm list --query "[].name" --output table
```

The expression `[].name` retrieves the name property from every item in the returned array.

A more advanced expression is:

```text
[].{VMName:name,Location:location}
```

This retrieves the original name and location properties and returns them using the customized labels VMName and Location.

JMESPath is useful because administrators frequently need only a small portion of the information returned by Azure APIs.

```powershell
if ($LASTEXITCODE -ne 0) {
    throw "Azure CLI inventory collection failed."
}
```

`$LASTEXITCODE` contains the exit code returned by the most recently executed native command.

An exit code of zero normally indicates successful execution.

A nonzero exit code indicates an error or unsuccessful execution.

The `throw` statement terminates the script rather than continuing to export potentially invalid results.

Error handling is important because automation should not silently report success when an operation has failed.

CSV represents information in rows and columns.

```csv
VMName,Location,OSType
vm-smakonnect-win-01,canadacentral,Windows
```

JSON represents structured information using named properties and values.

```json
{
  "VMName": "vm-smakonnect-win-01",
  "Location": "canadacentral",
  "OSType": "Windows"
}
```

| CSV | JSON |
|---|---|
| Suitable for spreadsheets | Suitable for applications and APIs |
| Simple tabular structure | Supports nested data structures |
| Easy for business reporting | Easy for programmatic processing |
| Limited representation of complex objects | Flexible representation of complex objects |

Both formats were incorporated into the project. CLI execution was reported completed; the full JSON output remains to be reviewed.

**Generated report:** `reports/VMInventory-CLI.json`

![Azure CLI VM Inventory](/phase-10-infrastructure-automation/screenshots/02-azure-cli-inventory.png)

---

## 6. Infrastructure as Code and Bicep fundamentals

IaC defines infrastructure in reusable files rather than relying on manual portal configuration. Development, test and production can share the same template with different inputs.

There are two major approaches to infrastructure automation.

**Imperative automation** describes the instructions required to perform a task.

For example:

```powershell
az storage account create --name stsmakonnectbicep01 --resource-group rg-smakonnect-lab-01 --location canadacentral --sku Standard_LRS
```

The command instructs Azure to perform a specific operation.

**Declarative automation** describes the desired infrastructure configuration.

For example:

```bicep
resource storageAccount 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: 'stsmakonnectbicep01'
  location: 'canadacentral'
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
}
```

The template describes what the storage account should look like.

Azure Resource Manager determines the operations required to process the deployment.

| Imperative | Declarative |
|---|---|
| Describes how to perform operations | Describes the desired configuration |
| Commonly implemented using scripts | Commonly implemented using templates |
| Useful for operational tasks | Useful for repeatable provisioning |
| Administrator controls command sequence | Deployment engine manages dependencies |

The two approaches complement each other.

In this project, PowerShell and Azure CLI were used for administrative automation, while Bicep was used for declarative infrastructure provisioning.

Idempotency describes the ability to repeatedly apply a configuration without unnecessarily duplicating the intended resources.

For example, repeatedly deploying the same storage account template with the same resource name and scope generally updates or maintains the existing resource rather than creating another storage account.

However, redeployment can still modify resource properties, and some changes may be restricted or disruptive.

Validation and What-If remain important before redeploying infrastructure.

Bicep is a domain-specific declarative language for Azure. It compiles into ARM JSON; it is not a separate deployment engine.

Bicep is the source language used by the administrator.

ARM JSON is the deployment template representation processed by Azure Resource Manager.

```text
Bicep Source File
        |
        | Bicep compilation
        v
ARM JSON Template
        |
        | Deployment request
        v
Azure Resource Manager
        |
        v
Azure Resources
```

Bicep does not introduce a separate Azure deployment engine. It compiles into the ARM template format used by Azure Resource Manager.

| File | Purpose |
|---|---|
| main.bicep | Human-readable infrastructure source code |
| main.json | Compiled ARM deployment template |
| main.bicepparam | Environment-specific parameter values |
| storage.bicep | Reusable storage resource module |
| networking.bicep | Reusable networking resource module |

```text
Smakonnect/
├── bicep/
│   ├── advanced/
│   │   ├── arrays.bicep
│   │   ├── conditions-loops.bicep
│   │   ├── decorators.bicep
│   │   ├── functions.bicep
│   │   ├── infrastructure.bicep
│   │   ├── objects.bicep
│   │   ├── secure-parameters.bicep
│   │   └── variables.bicep
│   ├── modules/
│   │   ├── networking.bicep
│   │   ├── storage.bicep
│   │   └── subnet-reference.bicep
│   ├── main.bicep
│   ├── main.bicepparam
│   └── main.json
├── documentation/
├── reports/
├── screenshots/
│   └── phase-10/
└── scripts/
    ├── Get-SmakonnectVMInventory.ps1
    └── Get-SmakonnectVMInventory-CLI.ps1
```

Additional compiled JSON files are generated alongside their corresponding Bicep source files.

Separating scripts, templates, modules, reports and documentation improves maintainability and makes the project easier for another administrator to understand.

![Bicep Project Structure](/phase-10-infrastructure-automation/screenshots/03-bicep-project-structure.png)

The tree above represents the local development workspace, not the GitHub documentation layout.

Deployment scope determines the Azure management level at which a template is executed.

```bicep
targetScope = 'resourceGroup'
```

Azure Bicep supports four major deployment scopes.

| Scope | Purpose |
|---|---|
| Resource group | Deploy resources into a resource group |
| Subscription | Perform subscription-level deployments |
| Management group | Perform management group-level deployments |
| Tenant | Perform tenant-level deployments |

Resource group scope was selected for this project because the infrastructure was managed within an existing resource group.

Higher-level deployments require appropriate permissions at their respective scopes.

Parameters are input values supplied to a template.

```bicep
param location string = 'canadacentral'
```

This declaration defines:

- `param`: A deployment input.
- `location`: The parameter name.
- `string`: The expected data type.
- `'canadacentral'`: The default value.

Parameters allow the same template to be reused with different configuration values.

For example, an administrator can override the location:

```powershell
--parameters location=canadaeast
```

The source template does not need to be rewritten.

Variables store reusable values or expressions within a template.

```bicep
var resourcePrefix = 'smakonnect-dev'
```

Variables reduce repetition and improve readability.

Unlike parameters, variables cannot be directly overridden through deployment parameter inputs.

They can, however, calculate their values from parameters.

```bicep
param environment string = 'dev'

var resourcePrefix = 'smakonnect-${environment}'
```

Changing the environment parameter changes the calculated variable.

A resource declaration describes an Azure infrastructure component.

```bicep
resource storageAccount 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: 'stsmakonnectbicep01'
  location: 'canadacentral'
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
}
```

| Component | Meaning |
|---|---|
| resource | Declares an Azure resource |
| storageAccount | Symbolic name used within Bicep |
| Microsoft.Storage | Azure resource provider |
| storageAccounts | Resource type |
| 2023-05-01 | API version |
| name | Actual Azure resource name |
| location | Deployment region |
| sku | Service configuration or pricing-related tier |
| kind | Storage account classification |

The symbolic name and actual Azure resource name serve different purposes.

The symbolic name allows other parts of the Bicep template to reference the resource.

The actual name identifies the resource within Azure.

Outputs return information after a deployment.

```bicep
output storageAccountId string = storageAccount.id
```

This returns the Azure resource identifier associated with the storage account.

Outputs are useful when one deployment needs to provide information to another deployment, script or module.

Passwords and other secrets should not be returned through ordinary deployment outputs.

A parameter file separates deployment-specific values from infrastructure source code.

```bicep
using './main.bicep'

param location = 'canadacentral'
param storageAccountName = 'stsmakonnectbicep01'
```

The `using` statement associates the parameter file with its Bicep template.

This separation allows administrators to maintain different parameter files for development, testing and production while reusing the same infrastructure definition.

| Syntax | Meaning |
|---|---|
| `=` | Assign a value |
| `:` | Separate object property and value |
| `{ }` | Object or declaration body |
| `[ ]` | Array or index |
| `${expression}` | Insert a value into text |
| `.` | Access a property |
| `@` | Decorator |

---

## 7. Storage account provisioning

**File:** `bicep/modules/storage.bicep`

```bicep
param storageAccountName string
param location string = 'canadacentral'

resource storageAccount 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageAccountName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    supportsHttpsTrafficOnly: true
    minimumTlsVersion: 'TLS1_2'
    allowBlobPublicAccess: false
  }
}

output storageAccountId string = storageAccount.id
output storageAccountName string = storageAccount.name
```

| Configuration | Reason for implementation |
|---|---|
| Standard_LRS | Provides locally redundant storage suitable for the lab's cost requirements |
| StorageV2 | Provides general-purpose v2 storage capabilities |
| HTTPS-only traffic | Prevents ordinary insecure HTTP requests |
| TLS 1.2 minimum | Rejects connections using older TLS versions |
| Anonymous blob access disabled | Prevents anonymous public access to blob data |
| Parameterized name | Allows the template to be reused |
| Parameterized location | Allows deployment to different supported regions |
| Resource ID output | Allows other components to reference the storage account |

LRS stands for Locally Redundant Storage. It maintains multiple copies of data within a single physical location in the primary Azure region.

It provides protection against certain local hardware failures but does not provide geographic disaster recovery.

Disabling anonymous blob access is not the same as disabling public network access.

Anonymous blob access controls whether unauthenticated users can access blob data.

Public network access controls whether the storage account can be reached through its public network endpoint.

Both settings address different security requirements.

A production storage architecture may additionally require private endpoints, network restrictions, appropriate RBAC permissions and data protection controls.

The standalone test storage account `stsmakonnectbicep01` was successfully deployed and inspected.

The configured storage type, redundancy, location and security properties were verified.

After completing the exercise, the temporary storage account was deleted.

Resource removal was verified using Azure resource queries and storage account name availability checks.

The original Smakonnect storage account was preserved.

![Bicep Storage Template](/phase-10-infrastructure-automation/screenshots/04-bicep-storage-template.png)

---

## 8. Reusable modules and dependencies

Modules are reusable templates. A parent template passes parameters to each module and consumes its outputs, reducing duplication and separating networking from storage responsibilities.

**File:** `bicep/modules/networking.bicep`

```bicep
param location string = 'canadacentral'
param virtualNetworkName string = 'vnet-smakonnect-bicep-test'
param addressPrefix string = '10.20.0.0/16'
param subnetName string = 'snet-test-servers'
param subnetPrefix string = '10.20.1.0/24'

resource virtualNetwork 'Microsoft.Network/virtualNetworks@2024-05-01' = {
  name: virtualNetworkName
  location: location
  properties: {
    addressSpace: {
      addressPrefixes: [
        addressPrefix
      ]
    }
    subnets: [
      {
        name: subnetName
        properties: {
          addressPrefix: subnetPrefix
        }
      }
    ]
  }
}

output virtualNetworkId string = virtualNetwork.id
output virtualNetworkName string = virtualNetwork.name
output subnetId string = resourceId('Microsoft.Network/virtualNetworks/subnets', virtualNetwork.name, subnetName)
```

A virtual network provides a logical networking boundary for Azure resources.

Its address space defines the overall IP address range available within the network.

A subnet divides that address space into smaller network segments.

| Configuration | Purpose |
|---|---|
| 10.20.0.0/16 | Overall virtual network address space |
| 10.20.1.0/24 | Server subnet address range |
| virtualNetworkName | Identifies the virtual network |
| subnetName | Identifies the subnet |
| virtualNetworkId | Returns the VNet resource identifier |
| subnetId | Returns the subnet resource identifier |

The subnet address range must exist within the virtual network address space.

```bicep
module storageModule './modules/storage.bicep' = {
  name: 'smakonnect-storage-module'
  params: {
    storageAccountName: storageAccountName
    location: location
  }
}
```

| Component | Purpose |
|---|---|
| module | Declares a module reference |
| storageModule | Symbolic module name |
| ./modules/storage.bicep | Location of the reusable template |
| name | Nested deployment name |
| params | Values passed into the module |

The parent template supplies input values, while the module defines how the infrastructure is configured.

A module can return resource information to its parent template.

```bicep
output storageAccountId string = storageModule.outputs.storageAccountId
```

This retrieves the storageAccountId output produced by the storage module.

Outputs allow independently defined infrastructure components to exchange information.

![Reusable Bicep Modules](/phase-10-infrastructure-automation/screenshots/05-bicep-modules.png)

An implicit dependency is automatically identified through resource or module references.

```bicep
module subnetReferenceModule './modules/subnet-reference.bicep' = {
  name: 'smakonnect-subnet-reference-module'
  params: {
    subnetId: networkingModule.outputs.subnetId
  }
}
```

The subnet reference module consumes an output from the networking module.

Bicep recognizes that the networking module must complete before its output can be consumed.

An explicit dependency is manually declared using `dependsOn`.

Illustrative example:

```bicep
dependsOn: [
  networkingModule
]
```

Explicit dependencies are useful when a required relationship cannot be inferred automatically.

However, unnecessary explicit dependencies can reduce deployment parallelism.

Implicit dependencies are generally preferable when the relationship is already expressed through a resource or module reference.

The compiled template was inspected using:

```powershell
Select-String -Path ./bicep/main.json -Pattern 'dependsOn' -Context 0,5
```

The generated ARM JSON contained a dependency referencing the networking module deployment.

This confirmed that Bicep translated the module output relationship into an ARM deployment dependency.

![Implicit Module Dependency](/phase-10-infrastructure-automation/screenshots/06-module-dependency.png)

The dependency was verified through compilation. The combined module deployment was not executed, so runtime deployment ordering was not independently tested.

---

## 9. Compilation, validation, What-If and deployment

```powershell
az bicep build --file ./bicep/main.bicep
```

Compilation translates Bicep into ARM JSON and checks source-code syntax and supported type relationships.

It does not create Azure infrastructure.

```powershell
az deployment group validate `
    --resource-group rg-smakonnect-lab-01 `
    --parameters ./bicep/main.bicepparam `
    --query "{State:properties.provisioningState,Error:error}" `
    --output json
```

Validation sends the proposed deployment configuration to Azure for assessment.

Depending on the validation level and resource provider, Azure can identify problems involving parameters, resource properties, permissions and other deployment requirements.

The observed validation result for the modular template was:

```json
{
  "Error": null,
  "State": "Succeeded"
}
```

![Successful Template Validation](/phase-10-infrastructure-automation/screenshots/07-bicep-validation.png)

Successful validation reduces deployment risk but does not guarantee that the subsequent deployment will succeed.

```powershell
az deployment group what-if `
    --resource-group rg-smakonnect-lab-01 `
    --parameters ./bicep/main.bicepparam
```

What-If previews the changes Azure expects to make if the deployment is executed.

| Symbol | Meaning |
|---|---|
| + | Create |
| ~ | Modify |
| - | Delete |
| = | No change |
| * | Ignore |

The modular template produced a preview identifying two proposed resource creations and 24 ignored resources.

The two proposed creations were the test storage account and virtual network.

What-If does not provision resources, and its predictions may contain unresolved expressions or differences that do not ultimately result in changes.

```powershell
az deployment group create `
    --resource-group rg-smakonnect-lab-01 `
    --template-file ./bicep/main.bicep `
    --parameters storageAccountName=stsmakonnectbicep01
```

This is an illustrative deployment command for the modular template. Unlike compilation, validation and What-If, it would submit the infrastructure configuration for actual deployment.

The combined modular template was not deployed during this exercise.

Azure Resource Manager supports incremental and complete deployment modes for applicable resource group deployments.

| Mode | Behavior |
|---|---|
| Incremental | Resources omitted from the template are generally preserved |
| Complete | Resources omitted from the template may be deleted |

Incremental mode is the default and was appropriate for the existing Smakonnect environment.

However, incremental mode can still update properties of resources included in a template. It should not be interpreted as protection against every unintended modification.

Complete mode requires particular caution because it may delete resources that are not included in the deployment definition. Deployment stacks are the recommended approach for managing explicit resource deletion in modern Azure IaC workflows.

| Operation | Primary purpose | Creates infrastructure? |
|---|---|---|
| Build | Compile source code | No |
| Validate | Assess deployment configuration | No |
| What-If | Preview infrastructure changes | No |
| Create | Execute the deployment | Yes, when resources are declared |
| Show | Retrieve deployment information | No |

This deployment workflow is particularly valuable in enterprise environments where infrastructure changes require review and approval.

---

## 10. Advanced Bicep: variables, functions and decorators

### Variables and dynamic naming

**Source:** `bicep/advanced/variables.bicep`

```bicep
targetScope = 'resourceGroup'

param companyName string = 'smakonnect'
param environment string = 'dev'
param location string = 'canadacentral'

var resourcePrefix = '${companyName}-${environment}'
var vnetName = 'vnet-${resourcePrefix}'
var nsgName = 'nsg-${resourcePrefix}'
var vmName = 'vm-${resourcePrefix}'

output generatedVnetName string = vnetName
output generatedNsgName string = nsgName
output generatedVmName string = vmName
output deploymentLocation string = location
```

String interpolation inserts the value of an expression into a string.

```bicep
var resourcePrefix = '${companyName}-${environment}'
```

If companyName is smakonnect and environment is dev, the resulting value is:

```text
smakonnect-dev
```

This value can then be reused to generate resource names.

The template was executed using its default development parameters and then using production parameter overrides.

| Output | Development | Production |
|---|---|---|
| VNet name | vnet-smakonnect-dev | vnet-smakonnect-prod |
| NSG name | nsg-smakonnect-dev | nsg-smakonnect-prod |
| VM name | vm-smakonnect-dev | vm-smakonnect-prod |
| Location | canadacentral | canadaeast |

The results demonstrated that changing parameter values dynamically changes the generated configuration.

These were output-only deployments. No virtual machines, NSGs or virtual networks were provisioned.

### Built-in functions

**Source:** `bicep/advanced/functions.bicep`

| Function | Purpose | Example result |
|---|---|---|
| toLower() | Converts text to lowercase | smakonnect |
| toUpper() | Converts text to uppercase | SMAKONNECT |
| concat() | Combines values | smakonnect-prod |
| replace() | Replaces selected characters | smakonnectprod |
| length() | Counts characters or array elements | 10 |
| take() | Retrieves a specified number of initial characters or elements | Shortened prefix |
| uniqueString() | Generates a deterministic hash | 13-character string |
| resourceGroup() | Retrieves resource group information | Resource group name or location |
| subscription() | Retrieves subscription information | Subscription metadata |

```bicep
param companyName string = 'SMAKONNECT'
param environment string = 'PROD'

var lowerCompany = toLower(companyName)
var upperCompany = toUpper(companyName)
var resourcePrefix = '${lowerCompany}-${toLower(environment)}'
var storagePrefix = replace(resourcePrefix, '-', '')
var shortStoragePrefix = take(storagePrefix, 11)
var uniqueSuffix = uniqueString(resourceGroup().id)
var storageName = '${shortStoragePrefix}${uniqueSuffix}'

output lowercaseName string = lowerCompany
output uppercaseName string = upperCompany
output generatedPrefix string = resourcePrefix
output generatedStorageName string = storageName
output storageNameLength int = length(storageName)
output companyNameLength int = length(companyName)
output currentResourceGroup string = resourceGroup().name
output currentLocation string = resourceGroup().location
```

Azure storage account names must contain between 3 and 24 characters and use lowercase letters and numbers.

Storage account names must also be globally unique.

Combining a long organization name, environment name and generated suffix can exceed the maximum permitted length.

To address this, the template uses:

```bicep
var shortStoragePrefix = take(storagePrefix, 11)
var uniqueSuffix = uniqueString(resourceGroup().id)
```

The prefix is limited to 11 characters, while uniqueString() produces a 13-character hash.

```text
11-character prefix + 13-character hash
                  =
             24 characters
```

Deterministic means that the same input produces the same result.

Using the resource group ID as an input to uniqueString() allows repeated deployments to generate a consistent suffix for that resource group.

This is useful for repeatable infrastructure deployments.

However, uniqueString() does not guarantee global name availability. The naming logic may also require additional inputs, such as the complete environment identifier, to reduce collisions between deployments.

The function exercise demonstrates length management and deterministic naming, not complete validation of arbitrary storage account names.

### Parameter decorators

**Source:** `bicep/advanced/decorators.bicep`

```bicep
@description('Specifies the deployment environment.')
@allowed([
  'dev'
  'test'
  'prod'
])
param environment string = 'dev'

@description('Specifies the Azure deployment region.')
@allowed([
  'canadacentral'
  'canadaeast'
])
param location string = 'canadacentral'

@description('Specifies the storage redundancy option.')
@allowed([
  'Standard_LRS'
  'Standard_GRS'
])
param storageSku string = 'Standard_LRS'

@description('Specifies the storage account name.')
@minLength(3)
@maxLength(24)
param storageAccountName string = 'stsmakonnectlab02'

@description('Specifies the number of virtual machines.')
@minValue(1)
@maxValue(5)
param vmCount int = 2
```

| Decorator | Purpose |
|---|---|
| @description() | Documents the purpose of a declaration |
| @allowed() | Restricts permitted parameter values |
| @minValue() | Defines the minimum numeric value |
| @maxValue() | Defines the maximum numeric value |
| @minLength() | Defines the minimum supported length |
| @maxLength() | Defines the maximum supported length |
| @secure() | Marks supported sensitive parameter types |

The VM count restrictions in this exercise represent fictional organizational deployment requirements, not universal Azure limits.

Negative testing deliberately supplies invalid input to verify that a restriction works.

For example:

```powershell
az deployment group validate `
    --resource-group rg-smakonnect-lab-01 `
    --template-file ./bicep/advanced/decorators.bicep `
    --parameters vmCount=10
```

The template allows a maximum value of five.

Azure rejected the supplied value of ten.

| Test | Configured restriction | Observed result |
|---|---|---|
| environment=production | dev, test or prod | Rejected |
| vmCount=10 | Maximum 5 | Rejected |
| vmCount=0 | Minimum 1 | Rejected |
| storageAccountName=ab | Minimum 3 characters | Rejected |
| Storage name exceeding 24 characters | Maximum 24 characters | Rejected |

All five negative validation tests returned the expected rejection.

![Parameter Validation Failure](/phase-10-infrastructure-automation/screenshots/08-parameter-validation.png)

Bicep decorators validate inputs supplied to a particular template.

Azure Policy evaluates resource configurations against governance requirements across assigned Azure scopes.

For example:

- A Bicep decorator can restrict a template's location parameter to Canada Central.
- An Azure Policy assignment can restrict resource deployment locations across an entire subscription.

Decorators improve template-level validation but do not replace organization-wide governance controls.

---

## 11. Secure parameters

**Source:** `bicep/advanced/secure-parameters.bicep`

```bicep
targetScope = 'resourceGroup'

@description('Specifies the administrator username.')
param adminUsername string = 'azureadmin'

@description('Specifies the administrator password.')
@secure()
@minLength(12)
param adminPassword string

output administratorName string = adminUsername
output deploymentMessage string = 'Secure parameter received.'
```

`@secure()` marks the password parameter as sensitive.

`@minLength(12)` requires the supplied value to contain at least 12 characters.

These controls serve different purposes.

The secure decorator protects the parameter's representation in normal deployment history, while the minimum length decorator validates the input length.

A minimum length requirement alone does not guarantee that a password is strong.

When compiled, the secure string parameter is represented in ARM JSON using the `secureString` type.

```json
{
  "adminPassword": {
    "type": "secureString",
    "minLength": 12
  }
}
```

The actual compiled template also includes parameter metadata.

A demonstration deployment using a fictional password was reported completed; the full deployment history output remains to be reviewed.

The deployment record was queried using:

```powershell
az deployment group show `
    --name smakonnect-secure-test `
    --resource-group rg-smakonnect-lab-01 `
    --query properties.parameters `
    --output json
```

The purpose was to compare an ordinary username parameter with a secure password parameter.

The expected result is that the username remains visible while the secure password value is not exposed.

![Secure Parameter Verification](/phase-10-infrastructure-automation/screenshots/09-secure-parameters.png)

| Location | Automatically protected by @secure()? |
|---|---|
| Normal ARM deployment history | Yes |
| Hardcoded source code | No |
| Terminal command history | No |
| Ordinary parameter files | No |
| Ordinary deployment outputs | No |
| Application logs | No |

The secure decorator is not a replacement for comprehensive secret management.

Production environments should use appropriate secret management solutions, such as Azure Key Vault, and managed identities where supported.

The compiler reported that adminPassword was declared but never used.

This was intentional because the exercise focused on secure parameter behavior rather than provisioning a virtual machine requiring a password.

A warning is not necessarily a compilation failure. Administrators must understand the reason for a warning before deciding whether it is acceptable.

---

## 12. Arrays, objects, conditions and loops

### Arrays

An array is an ordered collection of values stored under a single name.

Instead of defining each department separately, an administrator can maintain one list.

```bicep
param departments array = [
  'IT'
  'HR'
  'Finance'
  'Operations'
]
```

Array indexes start at zero.

| Expression | Value |
|---|---|
| departments[0] | IT |
| departments[1] | HR |
| departments[2] | Finance |
| departments[3] | Operations |

Attempting to access an element outside the available range can cause an error.

```bicep
output allDepartments array = departments
output firstDepartment string = departments[0]
output departmentCount int = length(departments)
```

The first output returns the entire array.

The second returns the first element.

The third counts the number of elements.

### Objects and nested configurations

An object groups related information using named properties and values.

```bicep
var vmConfiguration = {
  name: 'vm-smakonnect-dev-01'
  size: 'Standard_B2s_v2'
  osType: 'Windows'
}
```

Unlike an array, which is commonly accessed by position, an object is commonly accessed using property names.

```bicep
vmConfiguration.size
```

This returns the configured VM size.

A nested object is an object contained inside another object.

```bicep
var vmConfiguration = {
  name: 'vm-smakonnect-dev-01'
  network: {
    subnetName: 'snet-servers'
    privateIpAllocation: 'Dynamic'
  }
}
```

The subnet name can be retrieved using:

```bicep
vmConfiguration.network.subnetName
```

Nested objects allow complex infrastructure configurations to be represented in a logical hierarchy.

An array of objects combines multiple structured configurations into a single collection.

```bicep
var subnets = [
  {
    name: 'snet-servers'
    addressPrefix: '10.30.1.0/24'
  }
  {
    name: 'snet-management'
    addressPrefix: '10.30.2.0/24'
  }
  {
    name: 'snet-database'
    addressPrefix: '10.30.3.0/24'
  }
]
```

Each element describes a separate subnet.

The following expression retrieves the second subnet's address prefix:

```bicep
subnets[1].addressPrefix
```

Result:

```text
10.30.2.0/24
```

| Data type | Purpose |
|---|---|
| string | Stores text |
| int | Stores whole numbers |
| bool | Stores true or false |
| array | Stores an ordered collection |
| object | Stores named properties |
| Nested object | Represents hierarchical configurations |
| Array of objects | Stores multiple structured configurations |

### Conditional deployments

**Source:** `bicep/advanced/conditions-loops.bicep`

A condition determines whether a particular operation or resource declaration should be included.

Bicep uses the `if` expression for conditional resource deployments.

```bicep
param deployStorage bool = true
```

A Boolean parameter accepts either true or false.

```bicep
resource storageAccount 'Microsoft.Storage/storageAccounts@2023-05-01' = if (deployStorage) {
  name: storageName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    supportsHttpsTrafficOnly: true
    minimumTlsVersion: 'TLS1_2'
    allowBlobPublicAccess: false
    publicNetworkAccess: 'Disabled'
  }
}
```

When deployStorage is true, the storage account is included in the proposed deployment.

When deployStorage is false, the storage account declaration is skipped.

Setting a resource condition to false does not automatically mean an existing resource will be deleted.

Deletion behavior depends on deployment mode and the deployment management mechanism being used.

Administrators should review What-If results before changing conditions in an existing environment.

### Resource loops

A loop repeats an operation for each element in a collection.

Without loops, an administrator requiring multiple NSGs might write a separate resource declaration for every department.

Loops allow one resource declaration to be reused dynamically.

```bicep
resource networkSecurityGroups 'Microsoft.Network/networkSecurityGroups@2024-05-01' = [
  for department in departments: {
    name: 'nsg-smakonnect-${environment}-${department}'
    location: location
    properties: {
      securityRules: []
    }
  }
]
```

| Component | Explanation |
|---|---|
| for | Begins the loop |
| department | Represents the current array element |
| in | Identifies the collection being processed |
| departments | Source array |
| Resource body | Defines the configuration for each generated resource |

An array loop generates values.

A resource loop generates multiple resource declarations for deployment.

The range() function generates a sequence of integers.

```bicep
range(0, 3)
```

Returns:

```json
[0, 1, 2]
```

The first argument specifies the starting number.

The second specifies the number of elements.

```bicep
param vmCount int = 3

var vmNames = [
  for i in range(0, vmCount): 'vm-smakonnect-${environment}-${i + 1}'
]
```

For the development environment, the expected generated names are:

```text
vm-smakonnect-dev-1
vm-smakonnect-dev-2
vm-smakonnect-dev-3
```

The expression `i + 1` makes the numbering begin at one rather than zero.

This exercise generates VM names only. It does not deploy virtual machines.

The combined template was designed to compare deployment behavior with optional storage enabled and disabled.

| Proposed resource | Storage enabled | Storage disabled |
|---|---:|---:|
| Storage account | 1 | 0 |
| NSGs | 3 | 3 |
| Virtual machines | 0 | 0 |
| Total top-level creations | 4 | 3 |

These are expected creation counts when the generated resource names do not already exist.

![Conditional Deployments and Loops](/phase-10-infrastructure-automation/screenshots/10-conditions-and-loops.png)

---

## 13. Integrated infrastructure automation

```text
Resource Group: rg-smakonnect-lab-01
|
+-- VNet: vnet-smakonnect-auto-dev
|   Address space: 10.40.0.0/16
|   |
|   +-- Servers subnet
|   |   10.40.1.0/24
|   |   Associated Servers NSG
|   |
|   +-- Management subnet
|   |   10.40.2.0/24
|   |   Associated Management NSG
|   |
|   +-- Database subnet
|       10.40.3.0/24
|       Associated Database NSG
|
+-- Optional Storage Account
    Standard_LRS
    HTTPS enforced
    TLS 1.2 minimum
    Anonymous blob access disabled
    Public network access disabled
```

```bicep
targetScope = 'resourceGroup'

@description('Azure deployment region.')
param location string = 'canadacentral'

@allowed([
  'dev'
  'test'
  'prod'
])
param environment string = 'dev'

param deployStorage bool = false

var prefix = 'smakonnect-auto-${environment}'

var storageName = 'stsmkauto${uniqueString(resourceGroup().id, environment)}'

var subnets = [
  {
    name: 'servers'
    addressPrefix: '10.40.1.0/24'
  }
  {
    name: 'management'
    addressPrefix: '10.40.2.0/24'
  }
  {
    name: 'database'
    addressPrefix: '10.40.3.0/24'
  }
]

resource nsgs 'Microsoft.Network/networkSecurityGroups@2024-05-01' = [
  for subnet in subnets: {
    name: 'nsg-${prefix}-${subnet.name}'
    location: location
    properties: {
      securityRules: []
    }
  }
]

resource vnet 'Microsoft.Network/virtualNetworks@2024-05-01' = {
  name: 'vnet-${prefix}'
  location: location
  properties: {
    addressSpace: {
      addressPrefixes: [
        '10.40.0.0/16'
      ]
    }
    subnets: [
      for (subnet, i) in subnets: {
        name: 'snet-${subnet.name}'
        properties: {
          addressPrefix: subnet.addressPrefix
          networkSecurityGroup: {
            id: nsgs[i].id
          }
        }
      }
    ]
  }
}

resource storageAccount 'Microsoft.Storage/storageAccounts@2023-05-01' = if (deployStorage) {
  name: storageName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    supportsHttpsTrafficOnly: true
    minimumTlsVersion: 'TLS1_2'
    allowBlobPublicAccess: false
    publicNetworkAccess: 'Disabled'
  }
}

output virtualNetworkName string = vnet.name
output virtualNetworkId string = vnet.id
output subnetCount int = length(subnets)

output nsgNames array = [
  for subnet in subnets: 'nsg-${prefix}-${subnet.name}'
]

output storageEnabled bool = deployStorage
```

The following expression provides both the current subnet object and its array index:

```bicep
for (subnet, i) in subnets
```

The variable subnet represents the current configuration.

The variable i represents its position in the array.

The index is then used to associate the subnet with its corresponding NSG:

```bicep
networkSecurityGroup: {
  id: nsgs[i].id
}
```

| Index | Subnet | Associated NSG |
|---|---|---|
| 0 | Servers | Servers NSG |
| 1 | Management | Management NSG |
| 2 | Database | Database NSG |

Because both loops use the same subnet array, the indexes maintain the relationship between each subnet and its corresponding NSG.

The virtual network configuration references resource identifiers from the NSG collection.

Bicep uses these references to establish implicit dependencies.

This allows Azure Resource Manager to process the required NSG deployments before completing the dependent VNet configuration.

The template contains:

```bicep
securityRules: []
```

This means no custom security rules are defined.

Azure still provides default NSG security rules.

Therefore, the template demonstrates automated NSG creation and association, but it does not implement a complete production network isolation policy.

Additional custom rules would be required to enforce department-specific access restrictions.

```bicep
publicNetworkAccess: 'Disabled'
```

This prevents access through the storage account's public network endpoint.

A production implementation requiring private storage connectivity would normally include an appropriate private endpoint and DNS configuration.

Those additional components were outside the scope of this exercise.

The integrated template was prepared for compilation, Azure validation and deployment preview.

```powershell
az deployment group what-if `
    --resource-group rg-smakonnect-lab-01 `
    --template-file ./bicep/advanced/infrastructure.bicep
```

With optional storage disabled, the expected preview is:

| Resource | Quantity |
|---|---:|
| Virtual network | 1 |
| Subnets within the VNet | 3 |
| Network security groups | 3 |
| Storage accounts | 0 |
| Virtual machines | 0 |
| Top-level resource creations | 4 |

The subnets are defined inside the VNet resource and therefore are not counted as three additional top-level resource declarations.

![Integrated Infrastructure What-If](/phase-10-infrastructure-automation/screenshots/11-integrated-what-if.png)

The integrated infrastructure was designed for deployment preview rather than full provisioning. Preview completion was reported; the full output remains to be reviewed.

This approach allowed the automation logic to be explored without unnecessarily expanding the existing Azure environment.

---

## 14. Automated compilation and CI/CD foundations

```powershell
Get-ChildItem -Path ./bicep -Filter *.bicep -Recurse |
ForEach-Object {
    az bicep build --file $_.FullName;

    if ($LASTEXITCODE -eq 0) {
        Write-Host "$($_.Name): SUCCESS" -ForegroundColor Green
    }
    else {
        Write-Host "$($_.Name): FAILED" -ForegroundColor Red
    }
}
```

| Component | Purpose |
|---|---|
| Get-ChildItem | Retrieves files and directories |
| -Filter *.bicep | Selects Bicep source files |
| -Recurse | Searches nested directories |
| Pipeline | Passes each file to the next operation |
| ForEach-Object | Processes each discovered file |
| $_ | Represents the current file |
| $_.FullName | Retrieves the complete file path |
| az bicep build | Compiles the selected template |
| $LASTEXITCODE | Retrieves the compiler exit code |
| if / else | Determines which result to display |
| Write-Host | Displays the compilation status |

The workflow was designed to process the project's 12 Bicep source templates.

During execution, a multiline PowerShell command was pasted as a single line without the necessary statement separators.

Azure CLI returned:

```text
az: The command parameter was already specified.
```

The apparent cause was PowerShell interpreting subsequent statements as additional Azure CLI arguments.

The command was corrected by adding semicolon separators.

This troubleshooting exercise reinforced the importance of shell syntax, statement boundaries and exit-code handling.

![Automated Bicep Compilation](/phase-10-infrastructure-automation/screenshots/12-automated-compilation.png)

CI/CD stands for Continuous Integration and Continuous Delivery or Deployment.

Infrastructure CI/CD workflows can automatically perform checks whenever infrastructure source code changes.

A typical infrastructure pipeline might include:

```text
Infrastructure Code Change
          |
Automated Compilation
          |
Code and Security Checks
          |
Azure Deployment Validation
          |
What-If Analysis
          |
Approval
          |
Infrastructure Deployment
          |
Post-deployment Verification
```

The automated compilation exercise provides a foundation for this type of workflow.

The current script reports individual compilation results. A production CI/CD implementation should additionally aggregate failures and return a nonzero overall exit code when any template fails.

A complete CI/CD pipeline was not implemented during this phase.

---

## 15. Troubleshooting and technical lessons

| Incident | Resolution and lesson |
|---|---|
| Cloud Shell files unavailable | Reconstructed files, verified an archive and migrated to persistent local storage. Exact cause not established. |
| macOS authentication broker error | Changed current-user WAM setting and authenticated through browser; organizational policies remained in effect. |
| Storage name too long | Used lowercase conversion, replacement, truncation and deterministic hashing. |
| Invalid deployment inputs | Decorators rejected all five negative tests. |
| Unused secure parameter | Intentional warning in an output-only exercise, not a VM deployment. |
| CLI parameter already specified | Restored PowerShell statement separators; final compilation output still requires evidence review. |
| Missing screenshot directory | Created the directory; final image contents and filenames require review. |

---

## 16. Security, governance and cost management

### 29.1 Security controls

The project incorporated several security-conscious infrastructure practices:

- Secure parameter declarations.
- HTTPS-only storage configurations.
- Minimum TLS requirements.
- Anonymous blob access prevention.
- Optional public network access restrictions.
- Parameter validation.
- Subscription and resource group verification.
- Pre-deployment impact assessment.

### 29.2 Governance considerations

Infrastructure automation must operate within the permissions assigned to the authenticated Azure identity.

Using Bicep, Azure CLI or PowerShell does not bypass Azure RBAC, Azure Policy or organizational authentication restrictions.

The project focused on resource group-level administration within the available subscription permissions.

Tenant-wide identity governance changes were outside the scope of this phase.

### 29.3 Cost management

The following approaches were used to reduce unnecessary resource consumption:

- Reused existing infrastructure for inventory exercises.
- Used output-only templates to test Bicep expressions.
- Used validation and What-If for advanced infrastructure designs.
- Avoided provisioning virtual machines solely to demonstrate naming loops.
- Disabled optional storage by default in the integrated template.
- Deleted the temporary storage account after deployment verification.

These decisions demonstrate that cloud automation should consider both technical requirements and financial impact.

---

## 17. Validation results and professional skills

| Exercise | Validation method | Status |
|---|---|---|
| Azure PowerShell authentication | Context and resource group retrieval | Verified |
| Azure CLI authentication | Subscription and resource group retrieval | Verified |
| PowerShell VM inventory | Execution and CSV inspection | Verified |
| Azure CLI inventory | Script execution and JSON reporting | Reported completed |
| Standalone storage deployment | Actual Azure deployment and inspection | Verified |
| Temporary storage removal | Resource query and name availability check | Verified |
| Modular Bicep compilation | ARM JSON generation | Verified |
| Module dependencies | Compiled dependsOn inspection | Verified |
| Modular deployment validation | Azure validation | Succeeded |
| Modular What-If | Two proposed creations, 24 ignored | Verified |
| Environment parameter overrides | Output-only deployments | Verified |
| Built-in functions | Compilation and output exercises | Reported completed |
| Invalid environment value | Negative validation | Rejected as expected |
| Invalid VM counts | Negative validation | Rejected as expected |
| Invalid storage name lengths | Negative validation | Rejected as expected |
| Secure parameters | Compilation and demonstration deployment | Reported completed |
| Arrays and objects | Array compilation; object output exercise; separate array deployment skipped | Reported completed |
| Conditions and loops | Validation and What-If exercises | Reported completed |
| Integrated infrastructure | Validation and What-If exercises | Reported completed |
| Automated compilation | Recursive PowerShell workflow | Reported completed |

Reported completion indicates that the exercise was completed according to the lab progress record, but its full execution output has not been independently reviewed in this documentation.

The modular and integrated infrastructure designs were not fully provisioned.

| Enterprise requirement | Relevant implementation |
|---|---|
| Infrastructure inventory | Automated PowerShell and Azure CLI reports |
| Standardized cloud deployments | Parameterized Bicep templates |
| Infrastructure governance | Parameter restrictions and validation |
| Secure deployment inputs | Secure Bicep parameters |
| Environment consistency | Dynamic resource naming |
| Scalable infrastructure | Arrays, objects and resource loops |
| Reusable architecture | Bicep modules |
| Deployment orchestration | Implicit dependencies |
| Change management | Validation and What-If |
| Cost optimization | Temporary resource cleanup and preview-only testing |
| Infrastructure troubleshooting | Authentication, storage and scripting issue resolution |
| DevOps readiness | Automated compilation and reusable source code |

---

## 18. Technical references and conclusion

- [Azure Resource Manager overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)
- [Azure Bicep overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview)
- [Bicep parameters](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/parameters)
- [Bicep variables](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/variables)
- [Bicep modules](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/modules)
- [Bicep functions](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/bicep-functions)
- [Bicep loops](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/loops)
- [Conditional deployments in Bicep](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/conditional-resource-deployment)
- [Azure deployment What-If](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-what-if)
- [Azure PowerShell documentation](https://learn.microsoft.com/en-us/powershell/azure/)
- [Azure CLI documentation](https://learn.microsoft.com/en-us/cli/azure/)

Phase 10 established a code-driven infrastructure administration foundation for Smakonnect Tech Innovation.

The project progressed from automated virtual machine inventory and structured reporting to declarative infrastructure provisioning, reusable Bicep modules and dynamic network architecture design.

A major outcome was understanding not only how to create Azure resources through automation, but also how to validate configurations, manage dependencies, protect sensitive inputs, troubleshoot failures and assess deployment impact before making infrastructure changes.

The resulting scripts and templates provide a foundation for more advanced infrastructure engineering, enterprise cloud administration and future CI/CD implementation.

**Phase status:** Practical exercises reported completed, with final documentation and evidence review required.
