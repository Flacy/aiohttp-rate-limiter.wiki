Available methods in current build:

> If parameter not have default value, it's means that you **must** specify this parameter


### Fixed Window (`fixed_window`)
Accept params:
| Name | Type | Default | Description |
|--|--|--|--|
| interval | int | 60 | This parameter defines time interval, that resets data. **Interval specified in seconds**
| max_requests | int | None | This parameter defines the maximum number of connections in current interval

### Sliding Log (`sliding_log`)
Accept params:
| Name | Type | Default | Description |
|--|--|--|--|
| interval | int | 60 | This parameter defines time interval, that resets data. **Interval specified in seconds**
| max_requests | int | None | This parameter defines the maximum number of connections for each client in current interval
