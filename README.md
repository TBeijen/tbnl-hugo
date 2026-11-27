
Dev
===

If not set up theme yet:

```sh
git submodule update --init --recursive
```

Use [mise](https://mise.jdx.dev/) to install the pinned Hugo 0.62.2 and serve
the blog, including drafts and future posts:

```sh
mise trust
mise install
mise run serve
```

Open <http://localhost:1313>. On Apple Silicon, Hugo 0.62.2 requires Rosetta
because this release only shipped an Intel macOS binary.

The lockfile pins the release URLs. For `mise install --locked`, first populate
checksums by running `mise lock hugo` with access to the GitHub release assets.

Legacy Docker command:

```sh
docker run --rm -ti -v $(pwd):$(pwd) -w $(pwd) -p 1313:1313 cage1016/docker-hugo:0.17 server -w --bind=0.0.0.0 ./
```

TODO
====

- Upgrade Hugo version and theme to be compatible with up-to-date Hugo
- Containerize it all
- Consider throwing it all on GCP free tier
  - https://snyke.net/post/kubernetes-playground/
 
References
==========

### Docs
* https://gohugo.io/variables/

### Other themes:
* https://github.com/panr/hugo-theme-terminal/blob/master/layouts/partials/head.html
