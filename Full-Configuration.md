# Full Configuration

| config name      | default value                    | what is this?                                               |
|:-----------------|:---------------------------------|:------------------------------------------------------------|
| MountPoint       | /mnt/sheepdog                    | The file system is mounted under this path. |
| DefaultVolSz     | 10G                              | The default VDI size when no option is specified. |
| TargetID         | 1                                | Target ID created by tgt. |
| TargetIqn        | iqn.2017-09.org.sheepdog-docker  | The target IQN created by tgt. |
| TargetBindIP     | 127.0.0.1                        | IP that tgt is listening on. Please leave it as usual. |
| TargetBindPort   | 3260                             | The port on which tgt is listening. Please leave it as usual. |
| VdiSuffix        | dvp                              | This suffix is attached when creating VDI. It is used for management. (dvp = "D"ocker "V"olume "P"lugin) |
| LocalSheepSocket | /var/lib/sheepdog/sock           | The sheep daemon's socket. Please leave it as usual. |
| RemoteSheep      | false                            | Set this option to "true" when connecting to the remote sheep daemon. |
| RemoteSheepIP    | 127.0.0.1                        | The IP when connecting to the remote sheep daemon. |
| RemoteSheepPort  | 7000                             | The port when connecting to the remote sheep daemon. |


## Sample

```json
{
    "MountPoint": "/mnt/sheepdog",
    "DefaultVolSz": "10G",
    "TargetID": "1",
    "TargetIqn": "iqn.2017-09.org.sheepdog-project",
    "TargetBindIP": "127.0.0.1",
    "TargetBindPort": "3260",
    "VdiSuffix": "dvp",
    "LocalSheepSocket": "/var/lib/sheepdog/sock",
    "RemoteSheep": true,
    "RemoteSheepIP": "127.0.0.1",
    "RemoteSheepPort": "7000"
}
```
