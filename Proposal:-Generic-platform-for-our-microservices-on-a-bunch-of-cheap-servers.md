Stack, Tools, Buzzwords:

- Server is C1 on Scaleway
- Latest Docker
- Weave ~1.1

To read:
- [Weave Features](http://docs.weave.works/weave/latest_release/features.html)
- [Weave on ARM](https://github.com/weaveworks/weave/issues/495#issuecomment-139147454)

Dirty Howto:
- Start three server on Scaleway with Image Docker 1.8.1
- On each
```
$ curl -L git.io/rpi_weave -o /usr/local/bin/weave
$ chmod a+x /usr/local/bin/weave
$ weave launch
$ weave launch-proxy
$ eval $(weave env)
```
- On one server
```
$ weave connect <PRIVATE IP OF OTHER HOST>
$ weave connect <PRIVATE IP OF OTHER OTHER HOST>
```
- `$ weave status`