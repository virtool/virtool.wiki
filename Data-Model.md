We use Pydantic to define and validate data being returned by the API and consumed by
services.

Models for our API resources are defined in [`virtool-core`](https://github.com/virtool/virtool-core/tree/d28b1772e09c862f22fee04ba2655c2474a84504/virtool_core/models).

```py
# The model for a sample as returned at /samples/:id

class Sample(SampleMinimal):
  all_read: bool
  all_write: bool
  artifacts: list[SampleArtifact]

```

Notice that `Sample` inherits from `SampleMinimal`. This is because there are other models
for each resource with a different level-of-detail:

```py
class SampleMinimal(SampleNested):
  created_at: datetime
  host: str
  isolate: str
```

Further, `SampleMinimal` inherits from `SampleNested`:

```py
class SampleNested(BaseModel):
    id: str
    name: str
```
