# Raft RPC API

## Getting Started

1. Run the node with `--rpcapi "eth,net,web3,raft"` (or `--http.api`)
2. `geth attach`

## API Reference

### raft.role
The role of this node: `leader`, `follower`, `observer` (not a member of the cluster) or `stopped` (the engine is not running: the node
does not mine, or syncs).
```
raft.role()
```

### raft.leader
The address of the member which leads the cluster, the zero address when this node knows none.
```
raft.leader()
```

### raft.cluster
The cluster as this node sees it: the members, the id of this node, the leader's id, the term and the role, and the warning that Raft is
not Byzantine fault tolerant.
```
raft.cluster()
```
