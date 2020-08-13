# Quickstart

For start you need set up Config dataclass or pass config kwargs to setup function and call them
```
from aiohttp import web
from aiohttp_rate_limiter import Config, setup


app = web.Application()
cfg = Config(method='fixed_window', max_requests=100, interval=100)
setup(app, config=cfg)

web.run_app(app)
```
or you can use kwargs
```
...
setup(app, method='fixed_window', max_requests=1)
...
```