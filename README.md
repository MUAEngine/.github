<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# .github

> Author: **Maifee Ul Asad** · License: **MIT**

Organization-level configuration for [MUA Engine](https://github.com/MUAEngine).

| Path | What |
|------|------|
| [`profile/README.md`](profile/README.md) | The organization profile shown at <https://github.com/MUAEngine> |

## No workflows here

There is no `workflows/` directory and there must not be one. MUA Engine uses
local, Make-driven verification rather than hosted runners — see
[ADR-0005](https://github.com/MUAEngine/docs/blob/main/adr/0005-no-github-actions-local-ci.md).
Adding a workflow requires a new ADR superseding it.
