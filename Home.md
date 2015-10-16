# API Design

![API sketch](http://i.imgur.com/8y5NIFW.png)

Here are the API endpoints, inputs, and outputs.

## Django-Broadcast App

## REST Client API
Defines interaction between the broadcasting app and the broadcast client applications.

### `/broadcast/start`
Begins a stream, returns credentials necessary for Broadcast SDK to transmit stream to **Storage Provider**.

### `/broadcast/stop`
Indicates a stream is concluded. 

## Django API
Defines interaction between the broadcasting app and the host Django app.

### `did_start_stream(request, stream)`
Notifies the hosting Django app that a stream was begun by the given request. 

### `did_stop_stream(request, stream)`
Notifies the hosting Django app that a stream was concluded by the given request