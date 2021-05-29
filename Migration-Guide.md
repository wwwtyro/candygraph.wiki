# Migration guide

## 0.2.6 -> 0.3.0

* The `CandyGraph` constructor has been changed to take an `options` object. If you were previously constructing this object by passing in an optional `HTMLCanvasElement`, you'll need to do so through the new `options` object. See the [API documentation](https://github.com/wwwtyro/candygraph/blob/master/docs/API.md) for more details.