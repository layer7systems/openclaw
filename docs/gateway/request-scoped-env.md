# Request-scoped agent environment

Supported from OpenClaw `2026.8.1`.

Trusted backend gateway clients may include an `env` object in an `agent` request. The gateway
accepts at most 128 portable environment names, with names limited to 128 characters and values to
32 KiB. Ordinary gateway clients are rejected if they send this field.

The gateway copies the map at admission and merges it over its process environment for the selected
run. The merged environment is carried in memory to provider authentication, CLI runtimes, and
shell/tool subprocesses. It is not assigned to `process.env`, persisted in session state, included in
events, or written to transcripts. A tool-call-specific environment remains the highest-precedence
layer; the request environment overrides only the gateway fallback.

Values are credentials and must be treated as secrets by callers. Clients must use a trusted backend
connection with operator write scope, send only the variables required by the addressed agent, and
avoid placing values in messages, identifiers, logs, or error text. Missing credentials are not
borrowed from another request: after a gateway fallback is removed, the normal provider/tool missing
credential path fails the run closed.
