---
title: Haskell
description: Haskell on Codewars
slug: /languages/haskell
tags: [haskell]
---


## Versions

- GHC 9.2.5 ([LTS Haskell 20.10](https://www.stackage.org/lts-20.10))
- GHC 9.14.1

## Test Frameworks

[Hspec](http://hspec.github.io/)

## Timeout

12 seconds

## Container image

[Haskell container image at Github](https://github.com/codewars/haskell)

- GHC 9.14.1: `ghcr.io/codewars/haskell:9.14.1` (also tagged `latest`), for amd64 and arm64

## Packages

### GHC 9.14.1

From [challenge.cabal](https://github.com/codewars/haskell/blob/main/rootfs/opt/haskell/challenge.cabal), with versions pinned by [cabal.project.freeze](https://github.com/codewars/haskell/blob/main/rootfs/opt/haskell/cabal.project.freeze).

| package | version |
| --- | --- |
| base | 4.22.0.0 |
| attoparsec | 0.14.4 |
| fakedata | 1.0.5 |
| haskell-src-exts | 1.24.0 |
| heaps | 0.4.1 |
| hspec | 2.11.18 |
| hspec-attoparsec | 0.1.0.2 |
| hspec-codewars | 0.1.0 |
| hspec-contrib | 0.5.2 |
| hspec-formatters-codewars | 0.3.0 |
| hspec-megaparsec | 2.2.1 |
| HUnit-approx | 1.1.1.1 |
| infinite-list | 0.1.3 |
| lens | 5.3.6 |
| megaparsec | 9.8.3 |
| mtl | 2.3.1 |
| parsec | 3.1.18.0 |
| persistent | 2.18.1.0 |
| persistent-sqlite | 2.13.3.1 |
| persistent-template | 2.12.0.0 |
| primes | 0.2.1.0 |
| random | 1.3.1 |
| regex-pcre | 0.95.0.1 |
| regex-posix | 0.96.0.2 |
| regex-tdfa | 1.3.2.7 |
| split | 0.2.5.1 |
| text | 2.1.3 |
| transformers | 0.6.1.2 |
| vector | 0.13.2.0 |

All other packages that kata can import (dependencies of the packages above):

| package | version |
| --- | --- |
| adjunctions | 4.4.4 |
| aeson | 2.2.5.1 |
| ansi-terminal | 1.1.5 |
| ansi-terminal-types | 1.1.3 |
| array | 0.5.8.0 |
| assoc | 1.1.1 |
| async | 2.2.6 |
| attoparsec-aeson | 2.2.2.0 |
| auto-update | 0.2.8 |
| base-orphans | 0.9.4 |
| base64-bytestring | 1.2.1.0 |
| bifunctors | 5.6.3 |
| binary | 0.8.9.3 |
| bitvec | 1.1.6.0 |
| blaze-builder | 0.4.4.1 |
| blaze-html | 0.9.2.0 |
| blaze-markup | 0.8.3.0 |
| bytestring | 0.12.2.0 |
| call-stack | 0.4.0 |
| case-insensitive | 1.2.1.0 |
| character-ps | 0.1 |
| colour | 2.3.7 |
| comonad | 5.0.10 |
| conduit | 1.3.6.1 |
| conduit-extra | 1.3.8 |
| containers | 0.8 |
| contravariant | 1.5.6 |
| cookie | 0.5.1 |
| data-default | 0.8.0.2 |
| data-default-class | 0.2.0.0 |
| data-fix | 0.3.4 |
| deepseq | 1.5.1.0 |
| directory | 1.3.10.0 |
| distributive | 0.6.3 |
| dlist | 1.0 |
| easy-file | 0.2.5 |
| exceptions | 0.10.11 |
| fakedata-parser | 0.1.0.0 |
| fast-logger | 3.2.9 |
| file-io | 0.1.5 |
| filepath | 1.5.4.0 |
| free | 5.2 |
| ghc-bignum | 1.4 |
| ghc-boot-th | 9.14.1 |
| ghc-internal | 9.1401.0 |
| ghc-prim | 0.13.1 |
| hashable | 1.5.1.0 |
| haskell-lexer | 1.2.1 |
| hspec-core | 2.11.18 |
| hspec-discover | 2.11.18 |
| hspec-expectations | 0.8.4 |
| http-api-data | 0.7 |
| http-types | 0.12.6 |
| HUnit | 1.6.2.0 |
| indexed-traversable | 0.1.5 |
| indexed-traversable-instances | 0.1.2.1 |
| integer-conversion | 0.1.1 |
| integer-logarithms | 1.0.5 |
| invariant | 0.6.5 |
| kan-extensions | 5.2.8 |
| libyaml | 0.1.4 |
| libyaml-clib | 0.2.5 |
| lift-type | 0.1.2.0 |
| lifted-base | 0.2.3.12 |
| microlens | 0.5.0.0 |
| microlens-th | 0.4.3.18 |
| monad-control | 1.0.3.1 |
| monad-logger | 0.3.42 |
| monad-loops | 0.4.3 |
| mono-traversable | 1.0.21.0 |
| network | 3.2.9.0 |
| network-uri | 2.6.4.2 |
| OneTuple | 0.4.3 |
| os-string | 2.0.8 |
| parallel | 3.3.0.0 |
| parser-combinators | 1.3.1 |
| path-pieces | 0.2.1 |
| pretty | 1.1.3.6 |
| primitive | 0.9.1.0 |
| process | 1.6.26.1 |
| profunctors | 5.6.3 |
| QuickCheck | 2.18.0.0 |
| quickcheck-io | 0.2.0 |
| reflection | 2.1.9 |
| regex-base | 0.94.0.3 |
| replace-megaparsec | 1.5.0.1 |
| resource-pool | 0.5.1.0 |
| resourcet | 1.3.0 |
| rts | 1.0.3 |
| safe-exceptions | 0.1.7.4 |
| scientific | 0.3.10.0 |
| semialign | 1.4 |
| semigroupoids | 6.0.2 |
| silently | 1.2.5.4 |
| splitmix | 0.1.3.2 |
| StateVar | 1.2.2 |
| stm | 2.5.3.1 |
| stm-chans | 3.0.0.11 |
| streaming-commons | 0.2.3.1 |
| strict | 0.5.1 |
| string-random | 0.1.4.5 |
| tagged | 0.8.11 |
| template-haskell | 2.24.0.0 |
| text-iso8601 | 0.1.1.2 |
| text-short | 0.1.6.1 |
| th-abstraction | 0.7.2.0 |
| th-compat | 0.1.7 |
| th-lift | 0.8.7 |
| th-lift-instances | 0.1.20 |
| these | 1.2.1 |
| time | 1.15 |
| time-compat | 1.9.9 |
| transformers-base | 0.4.6.1 |
| transformers-compat | 0.7.2 |
| typed-process | 0.2.13.0 |
| unix | 2.8.8.0 |
| unix-compat | 0.7.4.1 |
| unix-time | 0.5.1 |
| unliftio | 0.2.25.1 |
| unliftio-core | 0.2.1.0 |
| unordered-containers | 0.2.21 |
| uuid-types | 1.0.6.1 |
| vault | 0.3.2.0 |
| vector-algorithms | 0.9.1.0 |
| vector-stream | 0.1.0.1 |
| witherable | 0.5 |
| yaml | 0.11.11.2 |
| zlib | 0.7.1.1 |

### GHC 9.2.5

From [package.yaml](https://github.com/codewars/haskell/blob/9.2.5/workspace/package.yaml)

| package | version |
| --- | --- |
| base | 4.16.4.0 |
| attoparsec | 0.14.4 |
| haskell-src-exts | 1.23.1 |
| hspec | 2.9.7 |
| hspec-attoparsec | 0.1.0.2 |
| hspec-codewars | 0.1.0 |
| hspec-contrib | 0.5.2 |
| hspec-formatters-codewars | 0.3.0 |
| hspec-megaparsec | 2.2.0 |
| HUnit-approx | 1.1.1.1 |
| lens | 5.1.1 |
| megaparsec | 9.2.2 |
| mtl | 2.2.2 |
| parsec | 3.1.15.0 |
| persistent | 2.13.3.5 |
| persistent-sqlite | 2.13.1.1 |
| persistent-template | 2.12.0.0 |
| random | 1.2.1.1 |
| regex-pcre | 0.95.0.0 |
| regex-posix | 0.96.0.1 |
| regex-tdfa | 1.3.2 |
| split | 0.2.3.5 |
| text | 1.2.5.0 |
| transformers | 0.5.6.2 |
| vector | 0.12.3.1 |


## Services

None

## Language ID

`haskell`
