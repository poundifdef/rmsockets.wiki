This wiki describes how notifications, streaming, and LiveView works via the Remarkale2 API.

The API has 2 websocket URLs for clients to get realtime data about the tablet. The first has events related to document updates, and also notifies the subscriber when LiveView has been enabled. The second streams raw "lines file"  data during a LiveView session.

[Notifications Websockets](https://github.com/poundifdef/rmsockets/wiki/Notifications-Websockets): Describes how to consume notifications when a file is updated or when a LiveView session is started.

[LiveView Websockets](https://github.com/poundifdef/rmsockets/wiki/LiveView-Websockets): Explains how to consume and interpret LiveView data when it is turned on.