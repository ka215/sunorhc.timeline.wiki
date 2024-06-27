## Timeline Options

This section describes the specification of an options object that you set to the factory method when instantiating a timeline.  
If you prepare option settings as an external JSON file, you must create the JSON format according to this type specification. Note that if you want to include functions in the settings, they are not supported in JSON files, so you will need to use a method such as overriding the function settings separately using the initialization method.

| Property | Type | Default | Description |
|:---------|:----:|:-------:|:------------|
| start | string \| Date | `currently` | Start date and time of the timeline to be generated. If omitted, it will be set to `currently` and the current date and time will be automatically calculated to be the center of the scale. |
| end | string \| Date | `auto` | End date and time of the timeline to be generated. If omitted, it will be set to `auto` and the offset from the start date and time will be automatically calculated according to the specified scale. |
| timezone | string | `UTC` | The time zone to use. Time zone names correspond to the Zone and Link names of the [IANA Time Zone Database](https://www.iana.org/time-zones). If omitted, `UTC` is used. For a list of available time zone names, please [refer to this](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones). |
| scale | string | `day` | The base scale of the timeline to be generated. It is used as the base unit of the timeline ruler. The settable scale units are `year`, `month`, `week`, `day`, `weekday`, `hour`, `minute`, `second` or `millisecond`. The default is `day` if omitted. |
| header | [LandmarkRole](#LandmarkRole) | `{}` | The content setting for the header of the timeline component. For more information, see the section item of [LandmarkRole](#LandmarkRole). |
| footer | [LandmarkRole](#LandmarkRole) | `{}` | The content setting for the footer of the timeline component. For more information, see the section item of [LandmarkRole](#LandmarkRole). |
| sidebar | [SidebarRole](#SidebarRole) | `{}` |  |
| ruler | [RulerRole](#RulerRole) | `{}` |  |
| events | string \| [EventNodes]() |  |  |
| layout | [Layouts]() | `{}` |  |
| effects | [Effects]() | `{}` |  |
| theme | [ThemeConfig]() | `{}` |  |
| useStorage | string | `sessionStorage` |  |
| zoomable | boolean | `false` |  |
| file | string \| null | undefined |  |
| extends | Record<string, any> | undefined |  |
| debug | boolean | `false` |  |

### LandmarkRole


### SidebarRole


### RulerRole

