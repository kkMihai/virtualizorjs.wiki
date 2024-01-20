### `VirtualizorClient` Class

This class is used to make HTTP requests to the Virtualizor API. It provides methods for various actions supported by the API.

#### Constructor

##### `constructor(options)`

- **Description**: Initializes a new instance of the `VirtualizorClient` class.
- **Parameters**:
  - `options` (Object): Configuration options for the client.
    - `host` (String): The hostname of the Virtualizor server.
    - `port` (String): The port to use for the connection.
    - `key` (String): The API key for authentication.
    - `pass` (String): The API password for authentication.
    - `isRawResponse` (Boolean): Flag to indicate if raw API responses should be returned.

#### Methods

##### `CreateVPS(params)`

- **Description**: Creates a new virtual server.
- **Parameters**:
  - `params` (Object): Parameters for creating a new virtual server.
    - `virtualizationType` (String): Type of virtualization for the new virtual server (e.g., 'kvm').
    - `nodeSelection` (String): Node selection for placing the new virtual server.
    - `userEmail` (String): Email of the user associated with the new virtual server.
    - `userPassword` (String): Password for the user associated with the new virtual server.
    - `serverHostname` (String): Hostname for the new virtual server.
    - `rootPassword` (String): Root password for the new virtual server.
    - `osId` (String): ID of the operating system for the new virtual server.
    - `ipAddress` (String): IP address for the new virtual server.
    - `storageSpace` (String): Storage space allocated for the new virtual server.
    - `serverRam` (String): RAM allocated for the new virtual server.
    - `bandwidthLimit` (String): Bandwidth limit for the new virtual server.
    - `cpuCores` (String): Number of CPU cores allocated for the new virtual server.
    - **Returns**: A Promise that resolves with the API response.

##### `GetVPS(id)`

- **Description**: Retrieves information about a virtual server.
- **Parameters**:
  - `id` (String): ID of the virtual server.
- **Returns**: A Promise that resolves with information about the virtual server.

##### `ListVPS()`

- **Description**: This method is used to list all virtual servers based on various search criteria.
- **Returns**: A Promise that resolves with an array of virtual server details.

##### `StartVPS(vpsId)`

- **Description**: Starts a virtual server.
- **Parameters**:
  - `vpsId` (String): ID of the virtual server.
- **Returns**: A Promise that resolves with the API response.
  - ```js
      { message: String, error: Boolean | String }
    ```

##### `StopVPS(vpsId)`

- **Description**: Stops a virtual server.
- **Parameters**:
  - `vpsId` (String): ID of the virtual server.
- **Returns**: A Promise that resolves with the API response.
  - ```js
      { message: String, error: Boolean | String }
    ```

##### `RestartVPS(vpsId)`

- **Description**: Restarts a virtual server.
- **Parameters**:
  - `vpsId` (String): ID of the virtual server.
- **Returns**: A Promise that resolves with the API response.
  - ```js
      { message: String, error: Boolean | String }
    ```

##### `GetVPSRam(vpsId)`

- **Description**: Retrieves RAM information about a virtual server.
- **Parameters**:
  - `vpsId` (String): ID of the virtual server.
- **Returns**: A Promise that resolves with RAM information.
  ```js
  {
    ram: {
      used: Number,
      limit: Number,
      swap: Number,
      swap_used: Number,
      free: Number,
      swap_free: Number,
      percent: Number,
      percent_free: Number
    },
    time_taken: String
  }
  ```
- Keep in mind that `Number` is in `MB` all the time and virtualizor api doesn't convert into `GB`

##### `GetVPSCPU(vpsId)`

- **Description**: Retrieves CPU information about a virtual server.
- **Parameters**:
  - `vpsId` (String): ID of the virtual server.
- **Returns**: A Promise that resolves with CPU information.
  ```js
   {
     cpu: {
       manu: String,
       cpumodel: String,
       limit: Number,
       used: Number,
       free: Number,
       percent: Number,
       percent_free: Number,
     },
      time_taken: String
   }
  ```

##### `GetVPSDisk(vpsId)`

- **Description**: Retrieves disk information about a virtual server.
- **Parameters**:
  - `vpsId` (String): ID of the virtual server.
- **Returns**: A Promise that resolves with disk information.
  ```js
   {
    info: {
        disk: {
           String: {
            limit: Number,
            used: Number,
            available: Number,
            free: Number,
            limit_gb: Number,
            used_gb: Number,
            actual_gb: Number,
            free_gb: Number,
            percent: Number,
            percent_free: Number
         }
        },
        inodes: {
           String: {
             limit: Number,
             used: Number,
             free: Number,
             percent: Number,
             percent_free: Number
        } }
      },
    time_taken: String
   }
  ```
- Keep in mind that `Number` is in `MB` all the time and virtualizor api doesn't convert into `GB`

##### `GetVPSBandwidth(vpsId, month)`

- **Description**: Retrieves bandwidth information about a virtual server for a specific month.
- **Parameters**:
  - `vpsId` (String): ID of the virtual server.
  - `month` (String): Month for which bandwidth information is requested.
- **Returns**: A Promise that resolves with bandwidth information.
  ```js
    {
     "bandwidth": {
       "limit": Number,
       "used": Number,
       "usage": {
         "1": Number,
         "2": Number,
         "3": Number,
         // ... (types for other keys)
         "31": Number
       },
       "in": {
         "usage": Object,
         "used": Number,
         "limit": Number,
         "free": Number,
         "limit_gb": Number,
         "used_gb": Number,
         "free_gb": Number,
         "percent": Number,
         "percent_free": Number
       },
       "out": {
         "usage": Object,
         "used": Number,
         "limit": Number,
         "free": Number,
         "limit_gb": Number,
         "used_gb": Number,
         "free_gb": Number,
         "percent": Number,
         "percent_free": Number
       },
       "mdays": Array,
       "limit_gb": Number,
       "free": Number,
       "free_gb": Number,
       "used_gb": Number,
       "percent": Number,
       "percent_free": Number
     },
     "time_taken": String
    }
  ```
- Keep in mind that `Number` is in `MB` all the time and virtualizor api doesn't convert into `GB`

##### `GetPlans()`

- **Description**: Retrieves information about available plans.
- **Returns**: A Promise that resolves with information about available plans.
  ```js
   {
    "plans": {
     String: {
       "plid": String,
       "plan_name": String,
       "virt": String,
       "ips": String,
       "ips6": String,
       "ips6_subnet": String,
       "ips_int": String,
       "space": String,
       "inodes": String,
       "ram": String,
       "burst": String,
       "swap": String,
       "cpu": String,
       "cores": String,
       "cpu_percent": String,
       "bandwidth": String,
       "network_speed": String,
       "upload_speed": String,
       "nic_type": String,
       "io": String,
       "virtio": String,
       "ubc": String,
       "ploop": String,
       "band_suspend": String,
       "dns_nameserver": String,
       "ppp": String,
       "tuntap": String,
       "control_panel": String,
       "mgs": String,
       "cpu_mode": String,
       "sec_iso": String,
       "hvm": String,
       "kvm_cache": String,
       "io_mode": String,
       "osreinstall_limit": String,
       "total_iops_sec": String,
       "read_bytes_sec": String,
       "write_bytes_sec": String,
       "vnc_keymap": String,
       "osid": String,
       "kvm_vga": String,
       "acceleration": String,
       "vif_type": String,
       "pv_on_hvm": String,
       "iso": String,
       "vnc": String,
       "admin_managed": String,
       "shadow": String,
       "acpi": String,
       "apic": String,
       "pae": String,
       "recipe": String,
       "topology_sockets": String,
       "topology_cores": String,
       "topology_threads": String,
       "disable_nw_config": String,
       "rdp": String,
       "openvz_features": String,
       "speed_cap": String,
       "numa": String,
       "bpid": String,
       "install_xentools": String,
       "ippoolid": String,
       "is_enabled": String,
       "bus_driver": String,
       "bus_driver_num": String,
       "webuzo_data": String,
       "load_balancer": String,
       "data": String
     }
   },
   "time_taken": String
  }
  ```

#### Events

##### `vpsCreated`

- **Description**: Event triggered when a virtual server is created.

##### `vpsStarted`

- **Description**: Event triggered when a virtual server is started.

##### `vpsStopped`

- **Description**: Event triggered when a virtual server is stopped.

##### `vpsRestarted`

- **Description**: Event triggered when a virtual server is restarted.

#### Private Methods

##### `buildQueryString(params)`

- **Description**: Builds a query string from the provided parameters.
- **Parameters**:
  - `params` (Object): Parameters to be included in the query string.
- **Returns**: A formatted query string.

##### `makeHttpRequest(path, method, postData)`

- **Description**: Makes an HTTP request to the Virtualizor API.
- **Parameters**:
  - `path` (String): The API endpoint path.
  - `method` (String): HTTP method (default is GET).
  - `postData` (String): Data to be included in the request body (for POST requests).
- **Returns**: A Promise that resolves with the API response.
