# Local API

The API is an internal extension-page RPC interface, not an HTTP server or public Suno API. It is disabled by default and accepts only calls from trusted pages of the same extension. Do not expose it to websites. Enable it from the Local API card on Home; write permission is separate.

Request envelope:

```json
{
  "target": "studio-api",
  "version": 1,
  "method": "system.info",
  "params": {}
}
```

Use the built-in request form to inspect read-only data. Responses contain an ok flag, data on success or an error object on failure.

| Method | Parameters | Access |
| --- | --- | --- |
| system.info | none | read |
| queue.list | none | read |
| queue.get | id | read |
| library.list | offset, limit | read |
| results.list | offset, limit | read |
| album.import | album object | write |
| queue.stop | none | write |

Pagination accepts nonnegative integer offsets and limits 1–200 (default 50). Album objects are validated and the import is limited to 2 MB of serialized JSON. Import prepares a queue; it does not start generation. The API does not expose a paid-generation method.

Common errors: DISABLED, FORBIDDEN, READ_ONLY, INVALID_REQUEST, INVALID_PARAMS, NOT_FOUND and OPERATION_FAILED.

Read-only mode, disabled mode, info, listing and invalid-request handling were tested in an isolated Chromium profile. Other methods and external integration behavior require further validation.

[Back to documentation](Home.md)
