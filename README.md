# Auto Session Name

Name PiG sessions from the first user message.

Sets a name after the first agent turn if the session does not already have one.

## Install

Requires PiG and Go 1.26 or newer. If you already load a local copy of `auto-session-name`, remove that entry before installing this package to avoid duplicate registrations.

```sh
pig install git:https://github.com/1mpossible-code/pig-auto-session-name.git
```

## Check a checkout

```sh
(cd extensions/auto-session-name && GOWORK=off go test -mod=readonly ./...)
pig install --validate-only .
```
