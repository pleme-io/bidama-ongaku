# bidama-ongaku

ongaku (音楽): twelve-tone music theory — scales, triads

ongaku (音楽): a blue bidama: twelve-tone music theory — scales, triads

## Use

In a project's Bluefile:

```
source("bidama-ongaku", "github:pleme-io/bidama-ongaku", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("ongaku", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/ongaku/ongaku.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/ongaku` with its history.
