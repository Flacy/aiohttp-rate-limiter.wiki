# Quickstart

For start you need set up Config dataclass or pass config params to setup function and call them
```python
from aiohttp import web
from aiohttp_rate_limiter import Config, setup, methods


app = web.Application()
cfg = Config(method=methods.FIXED_WINDOW, max_requests=1, interval=100)
setup(app, config=cfg)

web.run_app(app)
```
or you can use kwargs
```python
...
setup(app, method=methods.FIXED_WINDOW, max_requests=1)
...
```

#### setup(app, config=None, error_handler=default_error, **params)
app - The Application of aiohttp<br>
config - The Config dataclass<br>
error_handler - The **async** function, that returns Response data. By default return a HTTPToManyRequests error<br>
params - Custom params for set up config<br>