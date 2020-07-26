[[home]]
```python
rm = [ 'remove', 'r', "rm","delete", "erase", "del"  ]
rm.extend([ 'd', "D", 'kill', 'nuke'  ])
if cmd in rm:
    record_name = input("Record Name?> ")
    records = api.domains_dns_getHosts(domain)
    for record in records:
        #print(record_name)
        if record['Name'] == record_name:
            api.domains_dns_delHost(domain, record)
```