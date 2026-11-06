# php-consul-api

A PHP client for the [Consul HTTP API](https://developer.hashicorp.com/consul/api-docs), modeled closely on the
official [Go client](https://github.com/hashicorp/consul/tree/main/api). If you know the Go API, you already know most
of this one: the same clients, method names, models, and field names.

```php
use DCarbone\PHPConsulAPI\Consul;
use DCarbone\PHPConsulAPI\KV\KVPair;

$consul = new Consul();

[$wm, $err] = $consul->KV->Put(p: new KVPair(Key: 'hello', Value: 'world'));
[$pair, $qm, $err] = $consul->KV->Get(key: 'hello');

echo $pair->Value; // "world"
```

## Guides

- [[Getting Started]]: installation and your first requests
- [[Configuration]]: `Config`, environment variables, TLS, and custom HTTP clients
- [[Responses and Errors]]: destructuring responses and handling errors
- [[Query and Write Options]]: per-request options, blocking queries, and response metadata
- [[Models]]: constructing, reading, and serializing API models
- [[Big Integers]]: `uint64` values as `Brick\Math\BigInteger`
- [[Durations and Time]]: Go-style durations and timestamps
- [[Differences from Go]]: every known divergence from the Go client
- [[Upgrading]]: notes on breaking changes between versions
- [[Development]]: running tests and static analysis

## Clients

| Client                | Consul API                                                                     |
|-----------------------|--------------------------------------------------------------------------------|
| [[ACL]]               | [`/v1/acl`](https://developer.hashicorp.com/consul/api-docs/acl)               |
| [[Agent]]             | [`/v1/agent`](https://developer.hashicorp.com/consul/api-docs/agent)           |
| [[Catalog]]           | [`/v1/catalog`](https://developer.hashicorp.com/consul/api-docs/catalog)       |
| [[ConfigEntry]]       | [`/v1/config`](https://developer.hashicorp.com/consul/api-docs/config)         |
| [[Coordinate]]        | [`/v1/coordinate`](https://developer.hashicorp.com/consul/api-docs/coordinate) |
| [[Debug]]             | `/debug/pprof`                                                                 |
| [[Event]]             | [`/v1/event`](https://developer.hashicorp.com/consul/api-docs/event)           |
| [[Health]]            | [`/v1/health`](https://developer.hashicorp.com/consul/api-docs/health)         |
| [[KV]]                | [`/v1/kv`](https://developer.hashicorp.com/consul/api-docs/kv)                 |
| [[Operator]]          | [`/v1/operator`](https://developer.hashicorp.com/consul/api-docs/operator)     |
| [[Peering]]           | [`/v1/peering`](https://developer.hashicorp.com/consul/api-docs/peering)       |
| [[PreparedQuery]]     | [`/v1/query`](https://developer.hashicorp.com/consul/api-docs/query)           |
| [[Session]]           | [`/v1/session`](https://developer.hashicorp.com/consul/api-docs/session)       |
| [[Status]]            | [`/v1/status`](https://developer.hashicorp.com/consul/api-docs/status)         |
| [[Txn]]               | [`/v1/txn`](https://developer.hashicorp.com/consul/api-docs/txn)               |

Each client is available on `Consul` both as a property (`$consul->KV`) and as a method (`$consul->KV()`).
Every client page lists each method, what it returns, and how to destructure the response.
