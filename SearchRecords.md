[[home]]

* https://www.namecheap.com/support/api/methods/domains-dns/get-hosts

```python
def search_record(record_name,domain):
    print("Searching for {} on {}".format(record_name,domain))
    records = api.domains_dns_getHosts(domain)
    for record in records:
        if record_name in record['Name']:
            print("{:35s} :  {:2s}".format( "{} ({})".format(record_name,
                record["Type"]),
                record["Address"]  ))
```