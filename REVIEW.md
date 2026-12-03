# Fixture corrections for review

These two Git patches apply to the development checkouts identified below. The public main branch contains the project metadata only. Each patch was applied to a temporary Git index at its exact base and the resulting tree was compared with the tree used for verification.

| Patch | Development base | Verified tip | Resulting tree |
| --- | --- | --- | --- |
| `overnight-fixtures.patch` | `381316191366dfca475e13b53c2d3d08a3638e47` | `466213b297f68c9e0e1bb188a187d31a18922319` | `7429e1831f8c49c4acbebc0c3842bebc66e6014a` |
| `draw-replay-scheduling.patch` | `f4c863d130fc0f6ca92d5685242074df00edaa8f` | `bdcc3448c20db2caab75a0bf4dadbcb8a3903113` | `6a8679fcfaecd98b9ad2ce3544e40b846b9eb65d` |

The overnight patch contains fixture and related documentation changes across 36 paths. On the final deployment profile, 1,186 of 1,200 registrations passed, including all seven freeze-capture checks. The runtime crash and post-loading display still require game-level verification.

The scheduling patch assigns the 80 CTest registrations sharing the native draw-replay mutex to one resource lock before their child deadlines begin. A representative three-registration parallel test passed all three cases. All five pixel-store children completed within their original limits, and independent memory work overlapped. A full-suite result for this change is pending.

In a clean development checkout at the corresponding base, use Git to check a downloaded patch before applying it.

```sh
git apply --index --check /path/to/selected.patch
git apply --index /path/to/selected.patch
git write-tree
```

Compare the final command's output with the corresponding tree above.
