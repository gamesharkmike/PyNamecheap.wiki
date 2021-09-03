[[home]]

* https://www.namecheap.com/support/api/methods/domains-dns/get-hosts

```
ToDo: Sort these results
Use {} string formatter
```

```python
hosts = api.domains_dns_getHosts(domain)
LIST = []
for host in hosts:
    LIST.append("{} ({})".format(host['Name'], host["Address"]) )
print(" ,".join(LIST))
```