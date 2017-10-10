# Volume Create Options

since: `v0.1.2`

Options available when creating volumes:

e.g.

```code
$ docker volume create -d sheepdog vol1 -o size=12G -o copies="4:2"
```

| config       | sample             | note                                    |
|--------------|--------------------|-----------------------------------------|
| size         | `-o size=12G`      | if not specified `DefaultVolSz` is used |
| preallocate  | `-o prealloc=true` | preallocate all the data objects        |
| hyper volume | `-o hyper=true`    | create a hyper volume for over 4TB vol  |
| copies       | `-o copies="4:2"`, `-o copies=3` | specify the data redundancy level |
| block size   | `-o bsize=22`      | specify the bit shift num for data object size |

Don't specify both `hyper` and `bsize` options.

For more detailed information please read `man 8 dog`.
