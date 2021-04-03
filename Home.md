This wiki describes how notifications, streaming, and LiveView works via the Remarkale2 API.

The API has 2 websocket URLs for clients to get realtime data about the tablet. The first has events related to document updates, and also notifies the subscriber when LiveView has been enabled. The second streams raw "lines file"  data during a LiveView session.