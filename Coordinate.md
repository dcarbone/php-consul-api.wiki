# Coordinate

`$consul->Coordinate` wraps Consul's [Coordinate API](https://developer.hashicorp.com/consul/api-docs/coordinate),
which exposes the network coordinates Consul uses to estimate round-trip times.

```php
[$dcs, $err] = $consul->Coordinate->Datacenters();
foreach ($dcs as $dc) {
    echo $dc->Datacenter, ': ', count($dc->Coordinates), " servers\n";
}

[$entries, $qm, $err] = $consul->Coordinate->Nodes();
foreach ($entries as $entry) {
    echo $entry->Node, ' ', implode(',', $entry->Coord->Vec), "\n";
}
```

`Node(node: 'web-1')` returns the entries for a single node. `Update()` writes a `CoordinateEntry`, which is
normally only done by Consul agents themselves.

See [[Responses and Errors]] and [[Query and Write Options]].
