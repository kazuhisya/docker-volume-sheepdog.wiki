# Full Configuration

| config name      | default value                    | what is this?                                               |
|:-----------------|:---------------------------------|:------------------------------------------------------------|
| MountPoint       | /mnt/sheepdog                    | The file system is mounted under this path. |
| DefaultVolSz     | 10G                              | The default VDI size when no option is specified. |
| TargetID         | 1                                | Target ID created by tgt. |
| TargetIqn        | iqn.2017-09.org.sheepdog-docker  | The target IQN created by tgt. |
| TargetBindIP     | 127.0.0.1                        | IP that tgt is listening on. |
| TargetBindPort   | 3260                             | The port on which tgt is listening. |
| VdiSuffix        | dvp                              | This suffix is attached when creating VDI. It is used for management. * |
| LocalSheepSocket | /var/lib/sheepdog/sock           | The sheep daemon's socket. |
| RemoteSheep      | false                            | Set this option to `true` when connecting to the remote sheep daemon. |
| RemoteSheepIP    | N/A                              | The IP when connecting to the remote sheep daemon. (e.g. `127.0.0.1`)|
| RemoteSheepPort  | N/A                              | The port when connecting to the remote sheep daemon. (e.g. `7000`) |

\* dvp = "D"ocker "V"olume "P"lugin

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
