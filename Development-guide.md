# Git philosophy

```mermaid
%%{init: {'theme': 'base' } }%%
gitGraph:
    commit tag: "v1.0.0"
    branch release
    branch hotfix
    branch patch
    checkout patch
    branch feat/wrap_ray_put
    checkout feat/wrap_ray_put
    commit
    checkout release
    branch feat/dask
    checkout feat/dask
    commit
    checkout feat/wrap_ray_put
    commit
    checkout patch
    merge feat/wrap_ray_put
    checkout hotfix
    commit
    checkout main
    merge hotfix tag: "v1.0.1"
    checkout patch
    merge main
    checkout release
    merge main
    checkout feat/dask
    merge release
    commit
    checkout release
    merge feat/dask
    checkout patch
    branch feat/setuptools
    checkout feat/setuptools
    commit
    checkout patch
    merge feat/setuptools
    checkout main
    merge patch tag: "v1.1.1"
    checkout release
    merge main
    branch feat/multiprocess
    checkout feat/multiprocess
    commit
    commit
    commit
    checkout release
    merge feat/multiprocess
    checkout main
    merge release tag: "v2.0.0"
```

- `main` (protected and PRs required): whenever changes -> build and publish package
- `release` (protected and PRs required): holds the different releases (use tag for each one) -> change version by the leftmost number (**x**.y.z)
- `patch`: used for minor changes; can only be merge onto `main` -> change version by the middle number (x.**y**.z) 
- `hotfix`: used for micro changes or fixes; can only be merge onto `main` -> change version by the rightmost number (x.y.**z**)
- `feat/<feature name>`: used to develop a specific feature then merged into `patch` or `release` once done
