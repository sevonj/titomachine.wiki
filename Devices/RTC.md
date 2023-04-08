Real-Time Clock device.

Ports:
| Port | CPU Port   | type | Name |
| ---- | ---------- | ---- | ---- |
| 0    | 0x2 (=RTC) | RO   | Unix |

Read Behaviour:
| Port | Effect                              |
| ---- | ----------------------------------- |
| 0    | Returns 32-bit Unix time, localized |

Write Behaviour:
| Port | Value | Effect        |
| ---- | ----- | ------------- |
| 0    | any   | Memory error. |