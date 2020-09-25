This tile layer supports animated transitions when changing either the tilelayer URL and/or the color scale. You can specify the transition time (in milliseconds) with the `Options` property `transitionTimeMs`. If you do not want transitions, you can turn them off by setting `{ transitions: false }` in the `Options` object. Default is no transitions.

Caveat:
- Transitions are currently only implemented with `glOperations: 'none'`.
- If you send a new `updateOptions({...})` before the transition is finished you will likely see some weird visual artifacts.