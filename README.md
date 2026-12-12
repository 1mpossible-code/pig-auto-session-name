# Auto Session Name

Name PiG sessions from the first user message.

**What it changes:** It takes care of naming new sessions that would otherwise stay unnamed. It sets a name after the first agent turn and leaves existing or manually chosen names alone.

## Install

Requires PiG and Go 1.26 or newer. If you already load a local copy of `auto-session-name`, remove that entry before installing this package to avoid duplicate registrations.

```sh
pig install git:https://github.com/1mpossible-code/pig-auto-session-name.git
```

Restart PiG and try a new, unnamed session. No configuration is required. To remove it, run the same command with `pig remove` instead of `pig install`.

## Check a checkout

```sh
(cd extensions/auto-session-name && GOWORK=off go test -mod=readonly ./...)
pig install --validate-only .
```
