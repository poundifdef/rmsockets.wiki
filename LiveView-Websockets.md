When LiveView is enabled, each new stroke of the pen sends binary lines data to the desktop application via a websocket. This describes how to subscribe to those events, and also how to parse them.

## Prequisite

The steps here are almost identical to those in the [Notifications documentation](https://github.com/poundifdef/rmsockets/wiki/Notifications-Websockets). That guide is much more detailed. I'll skip all of that detail here and just get to the URLs and data format for the lines files.

Also, it seems that LiveView will only properly connect if the document has been synced first, otherwise it gets stuck on the screen where it says "Please wait while we synchronize this document." I've found that the best way to do this is to close the document, let it sync, and then re-open and restart LiveView.

## Connecting to the websocket

To get your user-specific URL for the websocket server, make the following GET request:

```
https://service-manager-production-dot-remarkable-production.appspot.com/service/json/1/livesync?environment=production&group=auth0%7C5a68dc51cb30df3877a1d7c4&role=sub&apiVer=2
```

In this case, substitute the `group` query param with your own user id. Instructions for doing this are on the previous wiki page.

This will return the following JSON

```
{
  "Status":"OK",
  "Host":"abcd-livesync-production.cloud.remarkable.engineering"
}
```

The `Host` is your user-specific websocket server. To consume events, connect to the following URL. You must also add the `Authorization: Bearer ...` header to your request:

```
https://abcd-livesync-production.cloud.remarkable.engineering/livesync/ws/json/2/auth0%7C5a68dc51cb30df3877a1d7c4/sub
```

If you are using websocat, your command might look like this:

```
$ websocat wss://abcd-livesync-production.cloud.remarkable.engineering/livesync/ws/json/2/auth0%7C5a68dc51cb30df3877a1d7c4/sub -H 'Authorization: Bearer eyJhbGciO...'
```

From here, each messages will be a binary blob containing the data for a line. The main repository has an example file `liveview.bin`.

## Message Payload

The binary blob is a binary-encoded JSON format. Specifically, it seems to be the output of QT's [QJsonDocument::toBinaryData()](https://doc.qt.io/qt-5/qjsondocument-obsolete.html) function. If you apply the reverse (`QJsonDocument::fromBinaryData()`), then you get the following JSON.

This matches the data in the lines format (documented [here](https://plasma.ninja/blog/devices/remarkable/binary/format/2017/12/26/reMarkable-lines-file-format.html) and [here](https://remarkablewiki.com/tech/filesystem#lines_file_format))

```
{
    "id": "8e4c84fa-7708-479a-b520-c5ed06b69a46",
    "layer": "0",
    "lines": {
      "brush": "Finelinerv2",
      "color": "Black",
      "points": [
        {
          "direction": 0.09919331967830658,
          "p": 0.09542124718427658,
          "speed": 0.1630491465330124,
          "width": 4,
          "x": 740.240478515625,
          "y": 1321.8609619140625
        },
        {
          "direction": 1.946264624595642,
          "p": 0.26034799218177795,
          "speed": 1.043760895729065,
          "width": 4,
          "x": 739.6851806640625,
          "y": 1321.5185546875
        }
      ],
      "thickness": 2
    },
    "page": "8",
    "type": "line"
  }
```

Thus, your client would have all of the information needed to parse this lines data and render each stroke live on the page.