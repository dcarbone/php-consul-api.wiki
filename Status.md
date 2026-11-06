# Status

`$consul->Status` wraps Consul's [Status API](https://developer.hashicorp.com/consul/api-docs/status), which reports
the Raft leader and peers for a datacenter.

```php
[$leader, $err] = $consul->Status->Leader();
echo $leader; // 10.0.0.1:8300

[$peers, $err] = $consul->Status->Peers();
foreach ($peers as $peer) {
    echo $peer, "\n";
}
```

Neither method returns query metadata. Both accept `QueryOptions`, for example to target another datacenter.

See [[Responses and Errors]] and [[Query and Write Options]].
