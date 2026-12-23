# wawaj

Git history bloat finder CLI: wawaj shows which files made your repository large, including ones deleted long ago.

## Why clones get slow

Git keeps every version of every file. A video committed by accident and removed in the next commit is still downloaded by everyone, forever. The working folder looks small while the hidden object store holds gigabytes.

## Usage

```sh
wawaj --top 5
```

```
size     path                          versions  state
840 MB   assets/demo.mp4               1         deleted
212 MB   db/dump.sql                   14        deleted
96 MB    web/bundle.js                 388       present
41 MB    lib/vendor.jar                6         present
pack     1.4 GB, of which history only 1.1 GB
```

Sizes are compressed bytes on disk, which is what a clone transfers, so a large text file that compresses well ranks lower than its raw size suggests.

## Who and when

`wawaj blame-size assets/demo.mp4` prints the commit that added it, its author, the date it was removed and every branch and tag that still reaches it.

## Install

A single bash script using `git rev-list` and `git cat-file` in batch mode. Git 2.35 or newer. It reads and never writes.

## Options

| Option | Meaning |
|---|---|
| `--by-extension` | total per file type |
| `--since v3.0` | only objects introduced after a tag |
| `--staged-limit 5M` | refuse a commit adding anything bigger |
| `--plan` | print the rewrite commands |

The staged limit, placed in a commit hook, is the cheapest fix since it stops the next accident.

## Removing history

`--plan` writes a `git filter-repo` command for the paths you choose and a checklist. Rewriting changes commit identifiers, so open pull requests break, signed tags lose their signatures and every colleague must clone again. Hosting services may keep the old objects until they run their own cleanup. Back up with `git clone --mirror` first.

If the file held a password or key, rewriting is not enough. Rotate the credential, because copies already exist.

## Exit codes

0 nothing over the limit, 1 limit exceeded, 2 not a repository.

## Alternatives

Often the repository can stay as it is. A shallow or partial clone, `--filter=blob:none`, avoids downloading old versions for build machines and most developers, at the cost of fetching them later on demand. Weigh that against the disruption of a rewrite before choosing.

## Keeping it small afterwards

Decide where large files belong before the next one arrives. Release artifacts go to a package registry, datasets to object storage and design sources to whatever the design team already uses. Add ignore patterns for build output, and run the staged limit on the server as well as on laptops, because local hooks can be skipped. A monthly run of the report catches slow growth from generated files that are small each time and huge in total, like the bundle in the sample above.

Check the numbers again after the cleanup to confirm the pack actually shrank.

Note the before and after sizes in the pull request.
