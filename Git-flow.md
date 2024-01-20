### Git flow

```mermaid
%%{init: {'theme': 'base' } }%%
gitGraph:
    commit tag: "v1.0.0"
    branch hotfix
    branch patch
    branch release
    commit
    branch feat/wrap_ray_put
    commit
    branch feat/setuptools
    commit
    checkout release
    commit
    checkout hotfix
    commit
    checkout main
    merge hotfix tag: "v1.0.1"
    commit
    checkout patch
    merge feat/wrap_ray_put
    checkout release
    merge patch
    commit
    checkout main
    merge release tag: "v2.0.0"
```

- `main`: when pushed onto this branch build and publish
- `release`: holds the different releases (use tag for each one) -> change version by the leftmost number (**x**.y.z)
- `patch`: used for minor changes -> change version by the middle number (x.**y**.z) 
- `hotfix`: used for micro changes or fixes -> change version by the rightmost number (x.y.**z**)
- `feat/<feature name>`: used to develop a specific feature then merged into `dev` once done
