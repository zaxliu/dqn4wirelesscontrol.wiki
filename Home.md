# Doc
1. `self.active_sessions`:
Schema: index = sessionID, comumns = `['endTime_datetime_updated', 'bytes_per_request_per_domain', 'servedReqID_per_domain', 'pendingReqID_per_domain']`
1. `traffic_df`: 
Schema: index = sessionID, columns = 'uid', 'bytesSent_per_request_per_domain'　(# of bytes sent per request per domain, ascending order as in buffer)
1. `service_df`: 
Schema: index = sessionID, columns = 'reqService_per_domain' (# served flag for each request in `traffic_df`

# 2016.1.13
1. if server has queuing capability, then the `traffic_emulator.__generate_Traffic__()` and `traffic_emulator.__update_buffer__` need to be changed.
1. need a wrapper for `E` and `S` to expose only `observe` and `control` and hide all other methods.

1. service may be delayed, how to distinguish requests sent in different epochs?
