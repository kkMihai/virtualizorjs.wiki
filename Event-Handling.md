## Event Handling in VirtualizorClient

### Overview

The `VirtualizorClient` class extends the `EventEmitter` class in Node.js, allowing you to handle various events that occur during the interaction with the Virtualizor API.

### Methods

#### `on`

The `on` method is used to attach event listeners to specific events. However, to avoid confusion with the `EventEmitter`'s `on` method, we alias it as `eventOn`.

##### Syntax

```javascript
const { on: eventOn } = new VirtualizorClient(options);
```

### Events

#### `vpsCreated`

- **Description**: Triggered when a new virtual server is successfully created.
- **Example**:

```javascript
eventOn('vpsCreated', (response) => {
  console.log(`Virtual Server Created! Details:`, response);
});
```

#### `vpsStarted`

- **Description**: Triggered when a virtual server is successfully started.
- **Example**:

```javascript
eventOn('vpsStarted', (response) => {
  console.log(`Virtual Server Started! Details:`, response);
});
```

#### `vpsStopped`

- **Description**: Triggered when a virtual server is successfully stopped.
- **Example**:

```javascript
eventOn('vpsStopped', (response) => {
  console.log(`Virtual Server Stopped! Details:`, response);
});
```

#### `vpsRestarted`

- **Description**: Triggered when a virtual server is successfully restarted.
- **Example**:

```javascript
eventOn('vpsRestarted', (response) => {
  console.log(`Virtual Server Restarted! Details:`, response);
});
```

### Usage

1. Import the `VirtualizorClient` class and alias the `on` method as `eventOn`.
2. Attach event listeners using `eventOn` for the desired events.
3. Handle the events and log relevant details.