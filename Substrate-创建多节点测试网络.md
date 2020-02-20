1.创建多节点网络

节点1
```
cargo run --release -- \
    --base-path data/node1 \
    --chain=local \
    --alice \
    --node-key 00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000001 \
    --telemetry-url ws://telemetry.polkadot.io:1024 \
    --validator
```

节点2
```
cargo run --release -- \
    --base-path data/node2 \
    --bootnodes /ip4/127.0.0.1/tcp/30333/p2p/QmRpheLN4JWdAnY7HGJfWFNbfkQCb6tFf4vvA6hgjMZKrR \
    --chain=local \
    --bob \
    --node-key 00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000001 \
    --telemetry-url ws://telemetry.polkadot.io:1024 \
    --validator
```