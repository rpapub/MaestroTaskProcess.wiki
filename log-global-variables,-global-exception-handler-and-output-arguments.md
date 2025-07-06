A high priority is to inform the calling BPM engine about error situations, primarily through a output argument "status".

The global exception handler cannot directly modify the output arguments (it is one global exception handler for the whole project, after all -- a project which can have multiple entrypoints) but the global exception handler can set global variables.

Which then the entrypoint (e.g. Main.xaml) can return.

![Screenshot 2025-06-22 221303](https://github.com/user-attachments/assets/d29c54b1-c3fe-4849-9f74-4c371ad0f199)

The initial implementation experiments with this output argument:

```JSON
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Status Object",
  "type": "object",
  "properties": {
    "isSuccess": { "type": "boolean" },
    "errorMessage": { "type": ["string", "null"] },
    "errorType": {
      "type": ["string", "null"],
      "enum": ["retryable", "nonretryable", "unknown", null]
    },
    "code": { "type": ["string", "null"] },
    "details": { "type": "object" },
    "retryAfter": { "type": ["string", "null"], "format": "date-time" },
    "source": { "type": ["string", "null"] },
    "exceptionType": { "type": ["string", "null"] },
    "timestamp": { "type": "string", "format": "date-time" },
    "durationMs": { "type": "integer" }
  },
  "required": ["isSuccess", "timestamp", "durationMs"]
}
```