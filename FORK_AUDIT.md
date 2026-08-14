# Ant Motion fork audit

`package.json` identifies this codebase as **Ant Motion 1.7.0**, with its upstream repository set to `https://github.com/ant-design/ant-motion`. This repository must therefore not be presented as an original product implementation.

## 10 recommended actions

1. Label the repository clearly as an upstream mirror/fork/customization if that is its actual purpose.
2. Record the exact upstream commit/version from which this copy originated.
3. Identify any user-authored changes by comparing against upstream Ant Motion 1.7.0.
4. Preserve the MIT license and upstream attribution.
5. Avoid portfolio claims for upstream components that were not authored here.
6. If custom work exists, isolate and document only those modifications.
7. Audit the old React 16 / Ant Design 3 / ESLint 6-era dependency tree before attempting execution.
8. Do not perform a blind dependency upgrade; establish tests/visual baselines first.
9. Add security/deprecation notes for historical dependencies and demo-site tooling.
10. Prefer archiving or clearly marking the repository as reference material if there is no meaningful original delta.

## Portfolio decision

Unless a substantive authored delta can be demonstrated, this should not be a featured portfolio repository. The useful story is the verified customization/contribution, if any—not ownership of Ant Motion itself.