Logs are stored in the same directory as the **ApsDefenceService** is installed. The follow the filename format of `yyyy-MM-dd.log` and are retained for 10 days.
### Sample log format

```10:09:45 [01:I] Entered Main
10:09:45 [01:I] Starting service thread
10:09:45 [05:I] Execution direction = C:\ApsDefenceService\
10:09:45 [05:I] Listening on Security log for new Events
10:12:58 [0B:I] Added rule 'ApsDefence^2022-11-02 10:12:58^1.1.1.1'
10:13:04 [0B:I] Added rule 'ApsDefence^2022-11-02 10:13:04^2.2.2.2'
10:13:05 [0B:I] Added rule 'ApsDefence^2022-11-02 10:13:05^3.3.3.3'
10:13:05 [0B:I] Added rule 'ApsDefence^2022-11-02 10:13:05^4.4.4.4'
10:13:07 [0B:I] Added rule 'ApsDefence^2022-11-02 10:13:07^5.5.5.5'
10:13:07 [0B:I] Added rule 'ApsDefence^2022-11-02 10:13:07^6.6.6.6'
10:13:18 [0B:I] Added rule 'ApsDefence^2022-11-02 10:13:18^7.7.7.7'
10:14:21 [0B:I] Added rule 'ApsDefence^2022-11-02 10:14:21^8.8.8.8'
...
...
...
13:01:07 [32:I] Service Stop requested...
13:01:07 [32:I] Stopping Eventlog monitoring
13:01:07 [32:I] Stopping Logon processing
13:01:07 [32:I] Stopping Firewall processing
13:01:07 [32:I] Logging terminated
```
_Note - IP addresses are arbitrary example data_