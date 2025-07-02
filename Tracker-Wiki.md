Welcome to the dhis2-report-tracker wiki!

The tracker was failing to run and the logs showed this:

### TypeError: list indices must be integers or slices, not str
```
Pulling Organization Units
    generate_reports()
  File "/app/./main.py", line 22, in generate_reports
    organization_units = organization_units["organisationUnits"]
TypeError: list indices must be integers or slices, not str
Traceback (most recent call last):
  File "/app/./main.py", line 57, in <module>
    generate_reports()
  File "/app/./main.py", line 22, in generate_reports
    organization_units = organization_units["organisationUnits"]
TypeError: list indices must be integers or slices, not str
```
After troubleshooting, this was the response I was getting after making an API request. 
```
[ConnectTimeout(MaxRetryError("HTTPSConnectionPool(host='dhis2.health.gov.mw', port=443): Max retries exceeded with url: /api/categoryOptionCombos?pageSize=2000000 (Caused by ConnectTimeoutError(<urllib3.connection.HTTPSConnection object at 0x00000203F2821D00>, 'Connection to dhis2.health.gov.mw timed out. (connect timeout=None)'))"))]
```
I ran the tracker on my local machine with the PIH network and I was getting the same error. However, after switching to a TNM network it ran successfully.



