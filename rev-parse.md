Picks out and massages parameters.
- Gets nearest package path.
- Gets root package path.

> Similar: [which], [validate], [rev-parse].

<br>

```bash
enpm rev-parse <parameter> [args] [options]
# parameter: name of parameter to get
## --package, --root-package
# args: arguments for parameter
# -> value of parameter
# -> -1 otherwise (error)

# Options:
# --help: view this help
# --silent: enable showing only -1 on error (0)

# Environment variables:
$NPM_SILENT # enable showing only -1 on error (0)
```

```bash
$ enpm rev-parse --package
# get nearest package path

$ enpm rev-parse --root-package
# get root package path
```

<br>
<br>


## Referencess

- ["pkg-dir"](https://www.npmjs.com/package/pkg-dir)

[which]: https://github.com/nodef/extra-npm/wiki/which
[validate]: https://github.com/nodef/extra-npm/wiki/validate
[rev-parse]: https://github.com/nodef/extra-npm/wiki/rev-parse
