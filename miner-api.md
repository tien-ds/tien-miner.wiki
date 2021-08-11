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
        "ID": "12D3KooWNPMijuEFnp2.........CZJqamWhg2XJMg",
        "Addrs": [
            "/ip6/::1/tcp/11401",
            "/ip4/192.168.1.2/tcp/11401",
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
        "/ip4/192.168.1.2/tcp/11401",
        "/ip4/127.0.0.1/tcp/11401",
        "/ip6/::1/tcp/11401"
    ],
    "id": "12D3KooWQv4hakg.......Zd19urMVXZ1A9DpP7tCiJ"
}
```

