If you want to use this plugin in Swarm mode, attention is necessary.

The sheepdog volume will connected to the docker host machine as iSCSI. Therefore, mount each other among multiple hosts, the file system will be destroyed.

This is not a faults of `sheepdog` or `tgt`, it is a spec of general file system.
(In order to mount by active-active, a shared-disk cluster file system like GFS2 or OCFS2 is required.)

To avoid this, you need to affinity a container that needs to share a volume with a specific host.

## example:

- Containers `alice` and `bob` share volume `vol1`.


Add `label` to node

```
$ docker node update --label-add node=1 <Node1 IP/Hostname>
$ docker node update --label-add node=2 <Node2 IP/Hostname>
```

compose file

```yaml
version: "3"

services:
  alice:
    image: alpine
    deploy:
      placement:
        constraints:
          - node.labels.node == 1
    volumes:
      - vol1:/data
  bob:
    image: alpine
    deploy:
      placement:
        constraints:
          - node.labels.node == 1
    volumes:
      - vol1:/data

volumes:
  vol1:
    driver: sheepdog
```

By doing this, `alice` and `bob` are always deployed to `node1`.
