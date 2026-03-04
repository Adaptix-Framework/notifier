# notifier

Service Extender for notifying about AdaptixC2 events in Telegram, Slack, Rocket.Char, Discord, and any web platforms, such as ntfy.sh.

## Build

Clone the extension from the `AdaptixServer` directory, add them to the workspace and sync.

```bash
git clone https://github.com/Adaptix-Framework/notifier.git extenders/notifier

go work use extenders/new_listener_extender
go sync

cd extenders/notifier
make
```

Specify the path to the extension config in the dist directory in the server profile.

## Use

Initial settings and message templates can be set in the extender config.

![](./img/01.png)

![](./img/02.png)

![](./img/03.png)

![](./img/04.png)
