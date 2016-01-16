# Doc
## TrafficEmulator.active_sessions
Stores the static and state information of on going sessions. Inherent index (sessionID) as well as all columns from session_df, and have the following additional columns:

1. `'endTime_datetime_updated'`: when is the session expected to end? initialized with loged end time, may be modified based on service.
2. `'bytes_per_request_per_domain'`: how many bytes goes into each requests of each domain? Stored as json-encoded dict, key is domain, value is the list of bytes for each request. This column is initiated here and will not be changed.
3. `'pendingReqID_per_domain'`: which request of each domain is ready to be sent but not yet sent. json encoded dict, key is domain, value is a list of request IDs. Intialized as [1, ...., total#reqeusts]
4. `'waitingReqID_per_domain'`: which request of each domain is sent but not yet served (queuing). json encoded dict, key is domain, value is a list of request IDs. Initialzed with empty dict.
5. `'servedReqID_per_domain'`: which request of each domain is successfully served. json encoded dict, key is domain, value is a list of request IDs. Initialzed with empty dict.
6. `'failedReqID_per_domain'`: which request of each domain is failed to be served. json encoded dict, key is domain, value is a list of request IDs. Initialzed with empty dict.

## TrafficServer

1. `'sessionID'`:
1. `'uid'`: 
1. `'bytesSent_per_request_per_domain'`:
1. `'arriveTime_epoch'`

## traffic_df
A pandas.DataFrame containing traffic information for the current epoch. Index is ascending integer for sessions with requests, columns are：

1. `'sessionID'`: session ID number for the bunch of requests, same as that in `self.session_df` and `self.active_sessions`.
1. `'uid'`: user ID of this session, same at `self.session_df` and `self.active_sessions`.
1. `'bytesSent_per_request_per_domain'`: how many bytes are there in each generated requests for each domain? Stored using json encoded dict with format `{domain1: [req1_id: req1_bytes, req2_id: req2_bytes, ...], domain2: ...}`.

## service_df
A pandas.DataFrame containing the traffic provided by the traffic server for current epoch. Index is arbitrary, services for all requests of a session is condensed in a row. Columns are：

1. `'sessionID'`: session ID number for the bunch of requests, same as that in `self.session_df` and `self.active_sessions`.
1. `'service_per_request_per_domain'`: what is the service for each request of each domain. May be `'serve'`, `'queue'`, or `'reject'`.

# 2016.1.16
1. 

# 2016.1.13
1. ~~if server has queuing capability, then the `traffic_emulator.__generate_Traffic__()` and `traffic_emulator.__update_buffer__` need to be changed.~~
1. need a wrapper for `E` and `S` to expose only `observe` and `control` and hide all other methods.

1. ~~service may be delayed, how to distinguish requests sent in different epochs?~~ Requests are unique in that they can be identified using `sessionID` and `reqID`.
