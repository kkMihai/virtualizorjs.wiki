### 1. `VirtualizorClient` Class

#### 1.1. `constructor(options: Object)`

##### Description
Initialize a new instance of the VirtualizorClient.

##### Parameters
- `options` (Object): Configuration options for the VirtualizorClient.
  - `endpoint` (String): The base URL of the Virtualizor API.
  - `apiKey` (String): API key for authentication.
  - `apiSecret` (String): API secret for authentication.
  - `isRawResponse` (Boolean): Flag to determine if raw API responses should be returned.

#### 1.2. `buildQueryString(params: Object): String`

##### Description
Builds a query string from an object of parameters.

##### Parameters
- `params` (Object): Parameters to be converted into a query string.

##### Returns
- `String`: The generated query string.

#### 1.3. `makeHttpRequest(path: String, method: String, postData: String): Promise`

##### Description
Makes an HTTP request to the Virtualizor API.

##### Parameters
- `path` (String): The API endpoint path.
- `method` (String): The HTTP method (default is "GET").
- `postData` (String): Data to be sent in the request body (used for POST requests).

##### Returns
- `Promise`: Resolves with the parsed JSON response.

### 2. `CreateVPS(params: Object): Promise`

#### Description
Creates a new virtual server (VPS).

#### Parameters
- `params` (Object): Parameters for creating a new VPS.
  - `virtualizationType` (String): Type of virtualization.
  - `nodeSelection` (String): Node selection for the VPS.
  - `userEmail` (String): Email of the user.
  - `userPassword` (String): Password for the user.
  - `serverHostname` (String): Hostname for the server.
  - `rootPassword` (String): Root password for the VPS.
  - `osId` (String): ID of the operating system.
  - `ipAddress` (String): IP address for the VPS.
  - `storageSpace` (String): Storage space for the VPS.
  - `serverRam` (String): RAM for the VPS.
  - `bandwidthLimit` (String): Bandwidth limit for the VPS.
  - `cpuCores` (String): Number of CPU cores.

#### Returns
- `Promise`: Resolves with an object containing a success message and response data.

### 3. `GetVPS(id: String): Promise`

#### Description
Gets information about a specific virtual server (VPS).

#### Parameters
- `id` (String): ID of the virtual server.

#### Returns
- `Promise`: Resolves with an object containing information about the VPS.

### 4. `ListVPS(): Promise`

#### Description
Lists all virtual servers (VPS).

#### Returns
- `Promise`: Resolves with an array of VPS information.

### 5. `StartVPS(vpsId: String): Promise`

#### Description
Starts a specific virtual server (VPS).

#### Parameters
- `vpsId` (String): ID of the virtual server.

#### Returns
- `Promise`: Resolves with a success message and response data.

### 6. `StopVPS(vpsId: String): Promise`

#### Description
Stops a specific virtual server (VPS).

#### Parameters
- `vpsId` (String): ID of the virtual server.

#### Returns
- `Promise`: Resolves with a success message and response data.

### 7. `RestartVPS(vpsId: String): Promise`

#### Description
Restarts a specific virtual server (VPS).

#### Parameters
- `vpsId` (String): ID of the virtual server.

#### Returns
- `Promise`: Resolves with a success message and response data.

### 8. `GetVPSRam(vpsId: String): Promise`

#### Description
Gets RAM information about a specific virtual server (VPS).

#### Parameters
- `vpsId` (String): ID of the virtual server.

#### Returns
- `Promise`: Resolves with RAM information and response data.

### 9. `GetVPSCPU(vpsId: String): Promise`

#### Description
Gets CPU information about a specific virtual server (VPS).

#### Parameters
- `vpsId` (String): ID of the virtual server.

#### Returns
- `Promise`: Resolves with CPU information and response data.

### 10. `GetVPSDisk(vpsId: String): Promise`

#### Description
Gets disk information about a specific virtual server (VPS).

#### Parameters
- `vpsId` (String): ID of the virtual server.

#### Returns
- `Promise`: Resolves with disk information and response data.

### 11. `GetVPSBandwidth(vpsId: String, month: String): Promise`

#### Description
Gets bandwidth information about a specific virtual server (VPS) for a given month.

#### Parameters
- `vpsId` (String): ID of the virtual server.
- `month` (String): Month for which bandwidth information is requested.

#### Returns
- `Promise`: Resolves with bandwidth information and response data.