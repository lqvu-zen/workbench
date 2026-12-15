# workbench

A Claude Code plugin marketplace, named `lqvu-zen`. It lists three plugins, all from [`lqvu-zen/devflow`](https://github.com/lqvu-zen/devflow):

| Plugin | What it gives you |
|---|---|
| `devflow` | The base: skills that run a feature, bug fix, plan step or project-status session through fresh subagents, plus guard hooks and CI checks. Works whole on its own. |
| `devflow-ui` | `/devflow-ui:review-ui`: one evidence-based review of a web page, an app screen or a game UI. The web path needs Node 22+ and a Chrome-family browser. |
| `devflow-release` | `/devflow-release:release` and the `devflow-release:tester` agent: releases through a tested candidate. Needs `devflow`. |

## Install

```
/plugin marketplace add lqvu-zen/workbench
/plugin install devflow@lqvu-zen
/plugin install devflow-ui@lqvu-zen
/plugin install devflow-release@lqvu-zen
```

Install a domain plugin only for what it adds. From a local clone, give its path instead: `/plugin marketplace add D:/Projects/workbench`.

## Update

```
/plugin marketplace update lqvu-zen
/plugin update devflow@lqvu-zen
```

Repeat the second line for each domain plugin you installed. Restart the session to apply. Entries carry no `version`, so an update is offered when the commit an entry's `ref` names changes; each devflow release moves the three refs to its tag.

## If you already use `devflow@devflow`

You may stay on the `devflow` marketplace or move to this one. Moving changes your `enabledPlugins` keys: `devflow@devflow` becomes `devflow@lqvu-zen`, and likewise for `devflow-ui` and `devflow-release`. Install each plugin from one marketplace only, never both: two installs run two guards and two session starts on every call.

## License

MIT, see `LICENSE`.
