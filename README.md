# Skills

A collection of 41 [agent skills](skills) for Laravel, JavaScript, and Vue.

| Skill | What it covers |
| --- | --- |
| [Laravel patterns](skills/laravel-patterns/SKILL.md) | Laravel conventions, application architecture, and PHP design patterns |
| JavaScript (29 skills) | [Design patterns](skills/javascript-observer-pattern/SKILL.md), [loading strategies](skills/javascript-loading-sequence/SKILL.md), and [bundle optimization](skills/javascript-vite-bundle-optimization/SKILL.md) |
| Vue (11 skills) | [Components](skills/vue-components/SKILL.md), [composables](skills/vue-composables/SKILL.md), and [state management](skills/vue-state-management/SKILL.md) |

## Use a skill in Codex

Copy the entire skill directory into your project's `.agents/skills/` directory. Keep the references and other files alongside `SKILL.md`.

For example, from your project root, with this repository cloned into a sibling directory named `skills`, run

```sh
mkdir -p .agents/skills
cp -R ../skills/skills/laravel-patterns .agents/skills/
```

For use across projects, copy the skill into `~/.agents/skills/` instead.

See [third-party notices](THIRD_PARTY_NOTICES.md) for sources and licenses.
