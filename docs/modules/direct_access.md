| [Home](../../README.md) / [Usage](../usage.md) / [Modules](../modules.md) |
|-----------------------------------------------------------------------------|


# Direct Access Config

The Direct Access Config is one encrypted field on a [Device](./devices.md) that holds a YAML document describing how automation reaches the device directly — over SSH today — instead of going through the Manager. A single device can carry several access methods (different users, passwords, keys, or protocols), and automation actions select among them at run time. The actions themselves never hold credentials.

## The field

Record module: `ztpf_devices`, field `DirectAccessConfig` — Text, encrypted at rest, edited in a textarea. Edit it on the device record or with the **Update Device SSH Credentials** button described below.

## Schema

```yaml
version: 1
methods:
  ssh-admin:            # free-form key, protocol-tagged
    protocol: ssh
    host: 10.0.0.5      # OPTIONAL - literal override of the device's Management IP
    port: 22
    username: admin
    password: <secret>
  ssh-deploy:           # a second credential set, same protocol
    protocol: ssh
    port: 22
    username: root
    private_key: <secret>
defaults:
  method: ssh-admin
```

| Key | Where | Required | Meaning |
| --- | ----- | -------- | ------- |
| `version` | top level | Yes | Config format version. Only `1` is supported. |
| `methods` | top level | Yes | The access methods. Keys are free-form (letters, digits, dot, dash, underscore) and each method is protocol-tagged. |
| `protocol` | method | Yes | The access protocol, for example `ssh`. |
| `host` | method | No | Literal override of the device's Management IP for this method. Without it, the device's Management IP is used. |
| `port` | method | No | TCP port, `1`–`65535`. Default for ssh: `22`. |
| `username` | method | ssh: required | The user to authenticate as. |
| `password` | method | ssh: one of `password` / `private_key` | The password for the method. |
| `private_key` | method | ssh: one of `password` / `private_key` | The private key for the method, on one line (`\n` escapes mark line breaks). |
| `token` | method | No | Bearer token for token-based API methods. |
| `verify_tls` | method | No | `true` or `false`: whether an https method verifies the server's TLS certificate. |
| `defaults` | top level | No | Fallback selection: `method: <key>` names the method an action uses when the action does not name one. |

The dialect is strict — the same rules the button's validator enforces:

* Only `version:`, `methods:`, and `defaults:` at the top level.
* Method names are indented exactly two spaces and end with `:`; their settings exactly four spaces, as `key: value` pairs.
* Values are single-line. Multi-line secrets (such as keys) go on one line with `\n` escapes; block scalars (`|`, `>`) and inline comments are not supported.
* An `ssh` method needs a `username` and either a `password` or a `private_key`.
* Under `defaults:`, only `method: <method-name>` is allowed, and the named method must exist.

The config is pure data: no Jinja inside the stored YAML — templating happens when an action consumes it.

## Worked examples

### SSH with a password

```yaml
version: 1
methods:
  ssh-admin:
    protocol: ssh
    port: 22
    username: admin
    password: "<secret>"
defaults:
  method: ssh-admin
```

No `host` line: the device's Management IP is used.

### SSH with a private key

```yaml
version: 1
methods:
  ssh-deploy:
    protocol: ssh
    port: 22
    username: root
    private_key: "-----BEGIN OPENSSH PRIVATE KEY-----\n...\n-----END OPENSSH PRIVATE KEY-----"
```

The key is one line; `\n` escapes mark the line breaks.

### An API method with a token

```yaml
version: 1
methods:
  fm-api:
    protocol: https
    host: 10.0.0.5
    port: 443
    token: <secret>
    verify_tls: false
```

Storing a non-SSH method is allowed — the config is data. Today's Universal SSH actions resolve to an `ssh` method and fail with a named error if the resolved method is not SSH-capable (see below).

### Several methods with a default

```yaml
version: 1
methods:
  ssh-admin:
    protocol: ssh
    port: 22
    username: admin
    password: "<secret>"
  ssh-deploy:
    protocol: ssh
    host: 192.0.2.10
    port: 2222
    username: root
    private_key: "<key>"
defaults:
  method: ssh-admin
```

Actions that name no method use `ssh-admin`; an action that names `ssh-deploy` connects to `192.0.2.10:2222` as root with the key.

## How actions select a method

Actions that support direct access carry an **Access Method** setting (`accessMethod`). When the step runs, the framework resolves that setting against the device's config, in this order:

1. The action names a method key exactly — that method is used.
2. Otherwise the config's `defaults.method` is used.
3. Otherwise, if the config defines exactly one method, that method is used.
4. Otherwise the step fails with an error naming the device and the problem.

The resolved method must match what the action's worker supports — today's Universal SSH actions require `protocol: ssh`. Connection details come from the resolved method: `host` = the method's `host` when set, else the device's Management IP; `port` = the method's `port` when set, else `22` for ssh.

## The "Update Device SSH Credentials" button

The **Update Device SSH Credentials** button on the device record opens a wizard pre-filled with the device's current config and Management IP. On save it validates the YAML against the schema above and stores a canonicalized copy (keys in a fixed order, scalars quoted), so hand-written formatting differences do not accumulate. When the field is empty, the wizard offers a commented starter template to uncomment and fill in:

```yaml
version: 1
# methods:
#   ssh-admin:
#     protocol: ssh
#     host: 10.0.0.5        # OPTIONAL - else the device Management IP is used
#     port: 22
#     username: admin
#     password: "<secret>"
#   ssh-deploy:
#     protocol: ssh
#     username: root
#     private_key: "<key on ONE line, \n marks line breaks>"
# defaults:
#   method: ssh-admin     # the default method (used when an action has no Access Method)
```

## Error semantics

A config problem fails loudly rather than silently — the step **Fails** with a message naming the device (and, where relevant, the method key):

* YAML parse error.
* Unknown method key — the action's Access Method does not exist in the config.
* Missing secret — for example an `ssh` method without a `password` or `private_key`.
* No method resolvable — no Access Method on the action, no `defaults.method`, and more than one method defined.

The button's validator catches schema errors at save time; the resolver re-checks what matters at run time (method existence, protocol, secrets).

## Security notes

* The field is **encrypted at rest**.
* Secrets never appear in playbook logs or run output — the workers report only the session log and structured output.
* Because methods are per device and per key, rotating one credential means editing that one method on that one device.
