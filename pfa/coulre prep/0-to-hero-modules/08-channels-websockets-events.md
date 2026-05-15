# 08 - Channels, WebSockets, and Events

## Why WebSockets

REST is request-response. The client asks, the server answers.

WebSockets are persistent. The server can push updates without the client polling repeatedly.

This project uses WebSockets for:

- live signal updates: `/ws/signals/`
- live market updates: `/ws/market/{TICKER}/`

## ASGI Routing

From `config/asgi.py`:

```python
application = ProtocolTypeRouter(
    {
        "http": django_asgi_app,
        "websocket": websocket_application,
    }
)
```

If protocol is HTTP, it uses normal Django. If WebSocket, it uses Channels.

## Consumer

A Channels consumer is like a view for WebSockets.

Example concept:

```python
class SignalConsumer(AsyncJsonWebsocketConsumer):
    async def connect(self):
        ...

    async def disconnect(self, close_code):
        ...

    async def signal_new(self, event):
        await self.send_json(event["data"])
```

### Syntax explanation

`AsyncJsonWebsocketConsumer` handles JSON websocket messages asynchronously.

`connect()` runs when the client connects.

`disconnect()` runs when it disconnects.

`signal_new()` is called when channel layer receives an event type `signal.new`.

Channels converts dots to underscores:

```python
{"type": "signal.new"}
```

calls:

```python
signal_new(self, event)
```

## Groups

Groups let many websocket clients subscribe to the same updates.

Signal updates use:

```python
GROUP_NAME = "signals_global"
```

Market updates use:

```python
group_name = f"market_{self.ticker}"
```

Then the backend can broadcast once to the group.

## Sending Updates

From `apps/signals/utils.py`:

```python
async_to_sync(channel_layer.group_send)(
    SIGNALS_GROUP,
    {"type": "signal.new", "data": data},
)
```

### Explanation

`group_send()` sends an event to everyone in the group.

`async_to_sync()` lets synchronous Django code call async Channels code.

## Redis Channel Layer

In development, in-memory channel layer can work for one process.

In production or multi-process local setup, Redis is needed because Daphne, stream daemons, and workers may run in separate processes.

Without Redis, a daemon can publish to its own memory, but the browser connection is in another process and never receives it.

## Event Bus

The project also has an event bus in `apps/events/bus.py`:

```python
def publish(event_type: str, payload: dict):
    message = json.dumps({...})
    _get_redis().publish(f"crowdsignal:{event_type}", message)
```

This is Redis pub/sub for domain events such as:

- `signal_generated`
- `accuracy_evaluated`
- `alert_created`
- `price_updated`
- `pipeline_completed`

## WebSocket vs Event Bus

WebSocket push is for frontend clients.

Event bus publish is for backend-level event communication and observability.

## What To Say To Jury

"Channels gives the backend realtime communication. Consumers manage websocket connections, groups let us broadcast to many clients, and Redis makes messages work across processes. The event bus publishes domain events independently from client websocket pushes."
