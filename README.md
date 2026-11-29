# fit-systems-design

Syllabus-driven learning repo. The plan lives in `syllabus.yaml`; each lab lives in `labs/<lab-id>/`.

## Lab layout
```
labs/<lab-id>/
  task.md       what to do, time limit, allowed docs
  setup.sh      seeds or breaks the environment
  verify.sh     exits 0 on success, 1 on failure
  solution.md   written after attempting
```

## Fields
- `requires`: host | kind | vm | gpu | cloud (runner skips what your machine can't do)
- `status`: add per module as you go (todo, doing, done)

Progress is tracked by commits: one PR per module with notes, lab, and retro.
