## EthBytes32

```json
{
    "initiators": [
        {
            "type": "runlog",
            "address": "0xd1639233c9604904b4D8b5C8a2927986066D3789"
        }
    ],
    "tasks": [
        { "type": "httpGet" },
        { "type": "jsonParse" },
        { "type": "ethbytes32" },
        { "type": "ethtx" }
    ]
}
```

## EthUint256

```json
{
    "initiators": [
        {
            "type": "runlog",
            "address": "0xd1639233c9604904b4D8b5C8a2927986066D3789"
        }
    ],
    "tasks": [
        { "type": "httpGet" },
        { "type": "jsonParse" },
        { "type": "ethuint256" },
        { "type": "ethtx" }
    ]
}
```

## EthUint256x100

```json
{
    "initiators": [
        {
            "type": "runlog",
            "address": "0xd1639233c9604904b4D8b5C8a2927986066D3789"
        }
    ],
    "tasks": [
        { "type": "httpGet" },
        { "type": "jsonParse" },
        { "type": "multiply", "times": 100 },
        { "type": "ethuint256" },
        { "type": "ethtx" }
    ]
}
```

## EthInt256

```json
{
    "initiators": [
        {
            "type": "runlog",
            "address": "0x5be84B6381d45579Ed04A887B8473F76699E0389"
        }
    ],
    "tasks": [
        { "type": "httpGet" },
        { "type": "jsonParse" },
        { "type": "ethint256" },
        { "type": "ethtx" }
    ]
}
```

## EthInt256x100

```json
{
    "initiators": [
        {
            "type": "runlog",
            "address": "0x5be84B6381d45579Ed04A887B8473F76699E0389"
        }
    ],
    "tasks": [
        { "type": "httpGet" },
        { "type": "jsonParse" },
        { "type": "multiply", "times": 100 },
        { "type": "ethint256" },
        { "type": "ethtx" }
    ]
}
```