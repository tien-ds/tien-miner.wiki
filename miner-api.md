# /api/swarm/peer
> show connected peer
## 1.request
```
curl --location --request GET 'http://127.0.0.1:8888/api/swarm/peer'
```
## 2.respond
```
[
    {
        "ID": "12D3KooWNPMijuEFnp2JZLHFKQ8PXDEfXE1iorCZJqamWhg2XJMg",
        "Addrs": [
            "/ip6/::1/tcp/11401",
            "/ip4/39.99.129.137/tcp/11401",
            "/ip4/172.26.74.247/tcp/11401",
            "/ip4/127.0.0.1/tcp/11401"
        ]
    }
]
```
# /api/diskUsed
> show disk used
## 1.request
```
curl --location --request GET 'http://127.0.0.1:8888/api/diskUsed'
```
## 2.respond
```
{
    "diskUse": 100974334
}
```
# /api/id
> show miner ID
## 1.request
```
curl --location --request GET 'http://127.0.0.1:8888/api/id'
```
## 2.respond
```
{
    "addrs": [
        "/ip4/172.26.122.44/tcp/11401",
        "/ip4/127.0.0.1/tcp/11401",
        "/ip6/::1/tcp/11401"
    ],
    "id": "12D3KooWQv4hakgdzn7LbrtduXATkquZd19urMVXZ1A9DpP7tCiJ"
}
```

