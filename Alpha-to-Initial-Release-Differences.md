# Differences between 0.x and 1.0 Release

The old example was something like this: overriding `__init__` was required, and you needed to pass `self` to Endpoints.

```py
from e2e import api

class MyApi(api.RestApi)
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.data = api.endpoint.BasicEndpoint(self, '/api/v1/data')
        self.version = api.endpoint.BasicEndpoint(self, '/api/v1/version')
```

The release version will omit these quirks for a more succinct model (and you don't have to worry about matching the `__init__` signature!)

```py
from e2e import api

class MyApi(api.RestApi)
    data = api.endpoint.BasicEndpoint('/api/v1/data')
    version = api.endpoint.BasicEndpoint('/api/v1/version')
```

Usage of the resulting model is exactly the same as before, e.g.

```py
api = MyApi('http://localhost:8080')
api.data.get()
```