# Lesson Plan Builder

> A timeboxed lesson plan with activities, differentiation, materials, and checks for learning.

中文：[完整说明](./README.zh.md)

## Quick start

1. Add the skill to an agent.
2. Set `lang` and provide topic, learner level, duration, and constraints.
3. Run the sample request in [run-01.md](../../output/examples/lesson-plan-builder/run-01.md).

```bash
npx skills add <github-user>/<repo> --skill lesson-plan-builder
```

## What this skill does

- Builds one teachable session instead of an entire curriculum.
- Uses observable objectives, success criteria, and formative checks.
- Adds support and stretch paths for mixed-readiness learners.
- Includes materials, transitions, and a technology-failure contingency.

## Runtime options

Output language follows `lang`.

| Name | Values | Default |
|---|---|---|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `duration` | 30m · 45m · 60m · 90m | `45m` |
| `level` | beginner · intermediate · mixed | `mixed` |

## Do / Don't

Use for classroom, workshop, and live training sessions. Do not use it to claim mastery,
replace safeguarding or accessibility policy, or make student-level decisions from one lesson.

## Example

See [run-01.md](../../output/examples/lesson-plan-builder/run-01.md).

## License

MIT. See [LICENSE](./LICENSE).
