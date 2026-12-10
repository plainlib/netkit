# NetKit

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Build with: Lazarus](https://img.shields.io/badge/Build_with-Lazarus-blueviolet)](https://www.lazarus-ide.org/)
[![Platform: Windows Linux](https://img.shields.io/badge/Platform-Windows_Linux-yellow)](#)

## Description

**NetKit** is a collection of network components for [Lazarus](https://www.lazarus-ide.org/) / [Free Pascal](https://www.freepascal.org/).

The package currently provides a single module — the **`Network`** unit (`src/network.pas`) — which implements a high-level HTTP client supporting **GET** and **POST** requests over **HTTP** and **HTTPS**.

The module is built on top of the Synapse socket library and adds support for:

- custom headers, User-Agent, Content-Type and Accept headers;
- automatic **gzip** decompression of response bodies;
- **proxy** support: system proxy or custom HTTP/SOCKS4/SOCKS5 proxy with optional authentication;
- configurable **timeouts** for the connection and request stages;
- **cookie** handling;
- detailed **error reporting** (HTTP status codes, response body, socket errors);
- **Server-Sent Events (SSE)** streaming via the `WebStreamRequest` method.

## Installation

The NetKit package is distributed as a Lazarus package (`netkit.lpk`) and can be installed through the Lazarus Package Manager:

1. Open Lazarus and open the **Package Manager**.
2. Add the `netkit.lpk` package to the list of packages.
3. Install the package.

After installation, the `Network` unit is available to Lazarus projects.

## Usage

### Sending a GET request

```pascal
uses
  Classes,
  Network;

var
  ResponseBody: string;
  ResponseHeaders: TStringList;
  Error: boolean;
  Cookies: TStringList;
  Timeout: TTimeout;
  Proxy: TProxy;
begin
  Timeout.Request := 30000;    // 30 s
  Timeout.Connection := 10000; // 10 s

  ResponseBody := TNetwork.WebRequest(
    wmGet,                              // TWebMethod: wmGet or wmPost
    'https://api.example.com/v1/users', // URL
    '',                                 // POST data (empty for GET)
    nil,                                // custom headers (nil if none)
    'NetKitSample/1.0',                // User-Agent
    '',                                 // Content-Type (empty for GET)
    'application/json',                // Accept
    False,                              // AllowProxy
    Proxy,                              // TProxy
    Timeout,
    Cookies,                            // receives response cookies
    ResponseHeaders,                   // receives response headers
    Error,
    True                                // use SSL request lock
  );

  if Error then
    // ResponseBody contains the error description, e.g. 'HTTP Error: 404 Not Found'
  else
    // ResponseBody contains the response body as a UTF-8 string
end;
```

### Sending a POST request

```pascal
ResponseBody := TNetwork.WebRequest(
  wmPost,
  'https://api.example.com/v1/users',
  '{"name":"John Doe"}',
  nil,
  'NetKitSample/1.0',
  'application/json',
  'application/json',
  False,
  Proxy,
  Timeout,
  Cookies,
  ResponseHeaders,
  Error,
  True
);
```

### Working with proxies

```pascal
// Custom HTTP proxy with authentication
Proxy.ProxyMode := pmCustom;
Proxy.ProxyType := ptHTTP;
Proxy.Host := 'proxy.example.com';
Proxy.Port := '8080';
Proxy.Authentication := True;
Proxy.Login := 'user';
Proxy.Password := 'pass';

// Or use the system proxy detected by the OS
// if TNetwork.GetSystemProxy(ProxyHost, ProxyPort) then
// begin
//   Proxy.ProxyMode := pmSystem;
//   Proxy.Host := ProxyHost;
//   Proxy.Port := IntToStr(ProxyPort);
// end;
```

### Streaming Server-Sent Events (SSE)

```pascal
type
  TSseClient = class
  public
    procedure OnChunk(const AChunk: string; var ACancel: boolean);
  end;

procedure TSseClient.OnChunk(const AChunk: string; var ACancel: boolean);
begin
  // Process the incoming chunk, e.g. update the UI state
end;

var
  Client: TSseClient;
  Success: boolean;
  ErrorMsg: string;
begin
  Client := TSseClient.Create;
  try
    Success := TNetwork.WebStreamRequest(
      wmGet,
      'https://api.example.com/events',
      '',
      nil,
      'NetKitSample/1.0',
      '',
      'text/event-stream',
      Timeout,
      Client.OnChunk,
      ErrorMsg,
      True
    );
  finally
    Client.Free;
  end;

  if not Success then
    // ErrorMsg contains the reason of the failure
end;
```

### Working with gzip data

```pascal
if TNetwork.IsGzip(ResponseStream) then
begin
  Decompressed := TNetwork.DecompressGzipToStream(ResponseStream);
end;
```

### Using the TNetworkHTTP wrapper directly

```pascal
var
  HTTP: TNetworkHTTP;
  ResponseBody: string;
  ResponseHeaders: TStringList;
  Error: boolean;
begin
  HTTP := TNetworkHTTP.Create;
  try
    ResponseBody := TNetwork.WebRequest(
      wmGet, 'https://api.example.com/v1/users', '', nil,
      'NetKitSample/1.0', '', 'application/json',
      False, Proxy, Timeout,
      Cookies, ResponseHeaders, Error, HTTP, True
    );
  finally
    HTTP.Free;
  end;
end;
```

## API Reference

### TNetwork

| Method | Purpose |
|---|---|
| `GetSynapseHeader` | Returns the value of a response header by name. |
| `GetSystemProxy` | Detects the system-wide HTTP proxy. |
| `ApplyProxy` | Applies proxy settings to a Synapse `THTTPSend` instance. |
| `WebRequest` | Sends an HTTP/HTTPS GET or POST request; returns the response body, fills response headers and error flag; on failure returns an error description. |
| `WebStreamRequest` | Streams an HTTP response through a chunk callback (SSE); returns the success flag and error message. |
| `IsGzip` | Checks whether a stream contains gzip data. |
| `DecompressGzipToStream` | Decompresses a gzip stream into a new stream. |

### TNetworkHTTP

- `Abort` — aborts an in-flight request.
- `LastError` / `LastErrorDesc` — last socket error details.
- `ResultCode` / `ResultString` — last HTTP result code and reason phrase.

### Types

- `TWebMethod = (wmGet, wmPost)` — HTTP method.
- `TProxyMode = (pmNone, pmSystem, pmCustom)` — proxy selection mode.
- `TProxyType = (ptHTTP, ptSOCKS4, ptSOCKS5)` — proxy protocol.
- `TProxy` — proxy settings record.
- `TTimeout` — timeouts record (`Request`, `Connection`).
- `TStreamChunkEvent` — streaming callback delegate.

## Constants

- `CONNECT_TIMEOUT = 10000` — default connection timeout in milliseconds.
- `REQUEST_TIMEOUT = 30000` — default request timeout in milliseconds.

## License

NetKit is released under the [MIT License](https://opensource.org/licenses/MIT) — see the [LICENSE](LICENSE) file for details.

All units are licensed under the MIT License – see the individual file headers for details.