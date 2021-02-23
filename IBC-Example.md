# IBC

ID 生成规则（链上唯一，sequence 自增）

- CLient: `{client_type}-{sequence}`
- Connection: `connection-{sequence}`
- Channel: `channel-{sequence}`
- Port: `{module_name}`

## IBC Transfer

**Native Token On `IRIS`**

- denom: `uiris`

**IBC Token On `COSMOS`**

- Denom: `ibc/hash(transfer/channel-20/uiris)`
- DenomTrace
  - BaseDenom: `uiris`
  - Path: `transfer/channel-20`

**IBC Token On `KAVA`**

- Denom: `ibc/hash(transfer/channel-30/transfer/channel-20/uiris)`
- DenomTrace
  - BaseDenom: `uiris`
  - Path: `transfer/channel-30/transfer/channel-20`

### Transfer Out

```mermaid
graph LR
    subgraph IRIS
        P1((transfer))
        C1(channel-10)
        Token[uiris]
    end
    subgraph COSMOS
        P2((transfer))
        C2(channel-20)
        C3(channel-21)
        Token2[transfer/channel-20/uiris]
    end
    subgraph KAVA
        P3((transfer))
        C4(channel-30)
        Token3[transfer/channel-30/transfer/channel-20/uiris]
    end
    P1 --> C1
    C1 --> |Packet1| C2
    C2 --> P2
    P2 --> C3
    C3 --> |Packet2| C4
    C4 --> P3
```

**Packet1**

- SourcePort: `transfer`
- SourceChannel: `channel-10`
- DestinationPort: `transfer`
- DestinationChannel: `channel-20`
- Data
  - Denom: `uiris`

**Packet2**

- SourcePort: `transfer`
- SourceChannel: `channel-21`
- DestinationPort: `transfer`
- DestinationChannel: `channel-30`
- Data
  - Denom: `transfer/channel-20/uiris`

### Transfer Back

```mermaid
graph LR
    subgraph KAVA
        P3((transfer))
        C4(channel-30)
        Token1[transfer/channel-30/transfer/channel-20/uiris]
    end
    subgraph COSMOS
        P2((transfer))
        C2(channel-20)
        C3(channel-21)
        Token2[transfer/channel-20/uiris]
    end
    subgraph IRIS
        P1((transfer))
        C1(channel-10)
        Token3[uiris]
    end
    P3 --> C4
    C4 --> |Packet3| C3
    C3 --> P2
    P2 --> C2
    C2 --> |Packet4| C1
    C1 --> P1
```

**Packet3**

- SourcePort: `transfer`
- SourceChannel: `channel-30`
- DestinationPort: `transfer`
- DestinationChannel: `channel-21`
- Data
  - Denom: `transfer/channel-30/transfer/channel-20/uiris`

**Packet4**

- SourcePort: `transfer`
- SourceChannel: `channel-20`
- DestinationPort: `transfer`
- DestinationChannel: `channel-10`
- Data
  - Denom: `transfer/channel-20/uiris`
