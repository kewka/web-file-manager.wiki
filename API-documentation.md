# Web file manager API


| Specification| Value|
|-----|-----|
| API Version| v0.1.0|


## Operations

| Resource Path| Operation| Description|
|-----|-----|-----|
| /api/directory| [/api/directory-get](get)| Gets directory information.|
| /api/directory| [/api/directory-delete](delete)| Deletes directory.|
| /api/directory/search| [/api/directory/search-get](get)| Searches directory.|
| /api/directory/rename| [/api/directory/rename-put](put)| Renames directory.|
| /services/download/directory| [/services/download/directory-get](get)| Downloads the contents of the directory as a zip archive.|
| /services/download/file| [/services/download/file-get](get)| Downloads a file.|
| /api/drives| [/api/drives-get](get)| Gets a list of drives.|
| /api/file| [/api/file-get](get)| Gets file information.|
| /api/file| [/api/file-delete](delete)| Deletes file.|
| /api/file/rename| [/api/file/rename-put](put)| Renames file.|
| /api/host| [/api/host-get](get)| Gets host information.|

<a href="/api/directory-get"></a>

### /api/directory (get)

#### Parameters

| Param Name| Param Type| Data Type| Description| Required?|
|-----|-----|-----|-----|-----|
| directoryPath| query| string| The directory path.| yes|


#### Responses

| Code| Type| Description|
|-----|-----|-----|
| 200| [DirectoryModel](DirectoryModel)| Success|

<a href="/api/directory-delete"></a>

### /api/directory (delete)

#### Parameters

| Param Name| Param Type| Data Type| Description| Required?|
|-----|-----|-----|-----|-----|
| directoryPath| query| string| The directory path.| yes|


#### Responses

| Code| Type| Description|
|-----|-----|-----|
| 200| | Success|

<a href="/api/directory/search-get"></a>

### /api/directory/search (get)

#### Parameters

| Param Name| Param Type| Data Type| Description| Required?|
|-----|-----|-----|-----|-----|
| query| query| string| The query with directory path.| |


#### Responses

| Code| Type| Description|
|-----|-----|-----|
| 200| array| Success|

<a href="/api/directory/rename-put"></a>

### /api/directory/rename (put)

#### Parameters

| Param Name| Param Type| Data Type| Description| Required?|
|-----|-----|-----|-----|-----|
| directoryPath| query| string| The directory path.| yes|
| body| body| [RenameParams](RenameParams)| These are the parameters for renaming.| |


#### Responses

| Code| Type| Description|
|-----|-----|-----|
| 200| [DirectoryModel](DirectoryModel)| Success|

<a href="/services/download/directory-get"></a>

### /services/download/directory (get)

#### Parameters

| Param Name| Param Type| Data Type| Description| Required?|
|-----|-----|-----|-----|-----|
| directoryPath| query| string| The directory path.| yes|


#### Responses

| Code| Type| Description|
|-----|-----|-----|
| 200| | Success|

<a href="/services/download/file-get"></a>

### /services/download/file (get)

#### Parameters

| Param Name| Param Type| Data Type| Description| Required?|
|-----|-----|-----|-----|-----|
| filePath| query| string| The file path.| yes|


#### Responses

| Code| Type| Description|
|-----|-----|-----|
| 200| | Success|

<a href="/api/drives-get"></a>

### /api/drives (get)

#### Responses

| Code| Type| Description|
|-----|-----|-----|
| 200| array| Success|

<a href="/api/file-get"></a>

### /api/file (get)

#### Parameters

| Param Name| Param Type| Data Type| Description| Required?|
|-----|-----|-----|-----|-----|
| filePath| query| string| The file path.| yes|


#### Responses

| Code| Type| Description|
|-----|-----|-----|
| 200| [FileModel](FileModel)| Success|

<a href="/api/file-delete"></a>

### /api/file (delete)

#### Parameters

| Param Name| Param Type| Data Type| Description| Required?|
|-----|-----|-----|-----|-----|
| filePath| query| string| The file path.| yes|


#### Responses

| Code| Type| Description|
|-----|-----|-----|
| 200| | Success|

<a href="/api/file/rename-put"></a>

### /api/file/rename (put)

#### Parameters

| Param Name| Param Type| Data Type| Description| Required?|
|-----|-----|-----|-----|-----|
| filePath| query| string| The file path.| yes|
| body| body| [RenameParams](RenameParams)| These are the parameters for renaming.| |


#### Responses

| Code| Type| Description|
|-----|-----|-----|
| 200| [FileModel](FileModel)| Success|

<a href="/api/host-get"></a>

### /api/host (get)

#### Responses

| Code| Type| Description|
|-----|-----|-----|
| 200| [HostModel](HostModel)| Success|


## Definitions
<a href="DirectoryModel"></a>

### DirectoryModel

| Field Name| Field Type| Description| Required?| Read Only?|
|-----|-----|-----|-----|-----|
| id| string| Gets the directory ID.| | yes|
| name| string| Gets the directory name.| | yes|
| path| string| Gets the directory path.| | yes|
| content| | Gets the directory content.| | |
<a href="DirectoryContent"></a>

### DirectoryContent

| Field Name| Field Type| Description| Required?| Read Only?|
|-----|-----|-----|-----|-----|
| directories| array| The directories.| | yes|
|  - Item| [DirectoryModel](DirectoryModel)| | | |
| files| array| The files.| | yes|
|  - Item| [FileModel](FileModel)| | | |
<a href="FileModel"></a>

### FileModel

| Field Name| Field Type| Description| Required?| Read Only?|
|-----|-----|-----|-----|-----|
| id| string| Gets the file ID.| | yes|
| name| string| Gets the file name.| | yes|
| ext| string| Gets the file extension.| | yes|
| path| string| Gets the file path.| | yes|
| size| integer| Gets the file size, in bytes.| | yes|
<a href="RenameParams"></a>

### RenameParams

| Field Name| Field Type| Description| Required?| Read Only?|
|-----|-----|-----|-----|-----|
| name| string| Gets or sets a new name.| yes| |
<a href="DriveModel"></a>

### DriveModel

| Field Name| Field Type| Description| Required?| Read Only?|
|-----|-----|-----|-----|-----|
| id| string| Gets the drive ID.| | yes|
| label| string| Gets the drive label.| | yes|
| name| string| Gets the drive name.| | yes|
| type| integer| Gets the drive type.| | yes|
| format| string| Gets the drive format.| | yes|
| isReady| boolean| Gets a value that indicates whether a drive is ready.| | yes|
| available| integer| Gets the amount of available free space on a drive, in bytes.| | yes|
| total| integer| Gets the total size of the drive, in bytes.| | yes|
<a href="HostModel"></a>

### HostModel

| Field Name| Field Type| Description| Required?| Read Only?|
|-----|-----|-----|-----|-----|
| name| string| Gets the host name.| | yes|
| platform| string| Gets the host platform.| | yes|
| time| string| Gets the system time of the host.| | yes|