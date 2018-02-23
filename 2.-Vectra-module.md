To get started with the Vectra module, you will first want to instatiate an instance of the VectraClient
```python
import vat.vectra as vectra

# client for v1 api
vc = vectra.VectraClient(url='https://www.example.com', user='foo', password='bar', verify=False)

# client for v2 api
vc = vectra.VectraClient(url='https://www.example.com', token='auipvauineiqubvadsnqveru', verify=False)
```
> Parameters
>* user: username for basic authentication - will be removed with deprecation of v1 of api
>* password: password for basic authentication - will be removed with deprecation of v1 of api
>* token: api token
>* verify: verify ssl certificates (default: False) - optional  

Once an instance of the VectraClient has been intantiated, the following methods can be use:  

**Get hosts:**

This method has a page_size limit of 5000 objects and should be used when response does not exceed this limit. If response exceeds 5000 objects, use get_all_hosts(). Use of parameters is recommended
```python
vc.get_host()
```

>All paramters are optional
>* active_traffic: host has active traffic (bool)
>* c_score: certainty score (int) - will be removed with deprecation of v1 of api
>* c_score_gte: certainty score greater than or equal to (int) - will be removed with deprecation of v1 of api
>* certainty: certainty score (int)
>* certainty_gte: certainty score greater than or equal to (int) - will be removed with deprecation of v1 of api
>* fields: comma spearated string of fields to be filtered and returned
>* has_active_traffic: host has active traffic (bool)
>* include_detection_summaries: include detection summary in response (bool)
>* is_key_asset: host is key asset (bool)
>* is_targeting_key_asset: host is targeting key asset (bool)
>* key_asset: host is key asset (bool) - will be removed with deprecation of v1 of api
>* last_source: registered ip address of host
>* mac_address: registered mac address of host
>* name: registered name of host
>* ordering: field to use to order response
>* page: page number to return (int)
>* page_size: number of object to return in repsonse (int)
>* state: state of host (active/inactive)
>* t_score: threat score (int) - will be removed with deprecation of v1 of api
>* t_score_gte: threat score greater than or equal to (int) - will be removed with deprection of v1 of api
>* tags: tags assigned to host
>* targets_key_asset: host is targeting key asset (bool)
>* threat: threat score (int)
>* threat_gte: threat score greater than or equal to (int)

**Get all hosts:**

This method is a generator and should be used when the response exceeds the limit of 5000 objects. When using this method, you must instantiate the generator and then call next(), or iterate over the generator.

```python
host_generator = vc.get_all_hosts()
next(host_generator)
or
for page in host_generator:
    print page
```

> Parameters used with get_detections() can be used and are optional

**Get host by id:**
```python
vc.get_host_by_id(host_id=1)
```

> Parameters
>* host_id: host id - required
>* fields: comma separated string of fields to be filtered and returned - optional

**Set host as key asset:**
```python
vc.set_key_asset(host_id=1)
```

> Parameters
>* id: id of host needing to be set - required
>* set: set flag to False if unsetting host as key asset (bool)

**Get detections:**

This method has a page_size limit of 5000 objects and should be used when response does not exceed this limit. If response exceeds 5000 objects, use get_all_detections(). Use of parameters is recommended.
```python
vc.get_detections()
```

> All parameters are optional
>* c_score: certainty score (int) - will be removed with deprecation of v1 of api
>* c_score_gte: certainty score greater than or equal to (int) - will be removed with deprecation of v1 of api
>* category: detection category - will be removed with deprecation of v1 of api
>* certainty: certainty score (int)
>* certainty_gte: certainty score greater than or equal to (int)
>* detection:
>* detection_type: detection type
>* detection_category: detection category
>* fields: comma separated string of fields to be filtered and returned
>* host_id: detection id (int)
>* is_targeting_key_asset: detection is targeting key asset (bool)
>* is_triaged: detection is triaged
>* ordering: field used to sort response
>* src_ip: source ip address of host attributed to detection
>* state: state of detection (active/inactive)
>* t_score: threat score (int) - will be removed with deprecation of v1 of api
>* t_score_gte: threat score is greater than or equal to (int) - will be removed with deprecation of v1 of api
>* tags: tags assigned to detection
>* targets_key_asset: detection targets key asset (bool) - will be removed with deprecation of v1 of api
>* threat: threat score (int)
>* threat_gte threat score is greater than or equal to (int)

**Get all detections:**

This method is a generator and should be used when the response exceeds the limit of 5000 objects. When using this method, you must instantiate the generator and then call next, or iterate over the generator.

```python
detection_generator = vc.get_all_detections()
next(detection_generator)
or
for page in detection_generator:
    print page
```

> Parameters used with get_detections() can be used and are optional

**Get detections by id:**
```python
vc.get_detections_by_id(detection_id=1)
```

> Parameters
>* det_id: detection id - required
>* fields: comma separated string of fields to be filtered and returned

**Create threat feed:**
```python
vc.create_feed(name='sample', category='exfil', certainty='Medium', itype='Exfiltration', duration=14)
```

> Parameters
>* name: name of threat feed
>* category: category that detection will register. supported values are lateral, exfil, and cnc
>* certainty: certainty applied to detection. Supported values are Low, Medium, High
>* itype: indicator type - supported values are Anonymize, Exfiltration, Malware Artifacts, and Watchlist
>* duration: days that the threat feed will be applied
>* **_Values for category, itype, and certainty are case sensitive_**

**Delete threat feed:**
```python
vc.delete_feed(feed_id=1)
```

> Parameters
>* feed_id: id of threat feed (returned by get_feed_by_name())

**List threat feeds:**
```python
vc.get_feeds()
```

> No parameters

**Get threat feed by name:**
```python
vc.get_feed_by_name(name='sample')
```

> Parameters
>* name: name of threat feed

**Post STIX file:**
```python
vc.post_stix_file(feed_id=1, stix_file='stix.xml')
```

> Parameters
>* feed_id: id of threat feed (returned by get_feed_by_name())
>* stix_file: stix filename

**Access custom endpoint:**
```python
vc.custom_endpoint(path='/health')
```

> Parameters
>* path: path of the api endpoint