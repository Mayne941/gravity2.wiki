## Guide for contributors
Although forking is encouraged, we will only consider pull requests which address bugs and performance issues. Contributors will please configure pre-commit hooks to match ours, as detailed in the .pre-commit-config.yaml file.

GRAViTy-V2 does not currently have a full pytest suite, though this is on our development roadmap. As of V2.1, only app.util functions are tested and coverage is about 70%. Tests may be run with: 

```coverage run -m pytest && coverage report --show-missing``` 