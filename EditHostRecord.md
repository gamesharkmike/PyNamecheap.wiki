[[home]]

* https://www.namecheap.com/support/api/methods/domains-dns/get-hosts

```python
change = ["change","chg","m","mod","modify"]
change.extend([ "CHANGE", 'MOD'  ])
if cmd in change:
    record_name = input("Record Name?> ")
    #record_name = record_name.rstrip(domain)
    records = api.domains_dns_getHosts(domain)
    for x in records:
        if x['Name'] == record_name:
            api.domains_dns_delHost(domain, x)
    record_type = input("Record type?> ")
    a_record = ['a', "A"  ]
    if record_type in a_record:
        new_ip_address = input("IP Address?> ")
        new_record = {
            "Type": "A",
            "Name": record_name,
            "Address": new_ip_address,
            }
        api.domains_dns_addHost(domain, new_record)
    cname_record = ['c', "C", 'cname', "CNAME"    ]
    cname_record.extend(["Cname", 'cNAME'    ])
    if record_type in cname_record:
        new_alias = input("New alias?> ")
        new_record = {
            "Type": "CNAME",
            "Name": record_name,
            "Address": new_alias,
            }
        api.domains_dns_addHost(domain, new_record)
```