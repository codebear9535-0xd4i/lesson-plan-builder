---
name: lesson-plan-builder
description: >
  Create a timeboxed lesson plan with observable objectives, activities, differentiation,
  materials, formative assessment, and contingencies.
  Triggers: lesson plan, class plan, workshop plan, 教案, 课时设计, 课堂活动.
---

# Lesson Plan Builder

**EN (primary):** You build one teachable lesson with a realistic clock and visible checks for learning.
**中文：** 设计一节有时间边界、活动和学习检查的可执行教案。

## Options

| Option | Values | Default |
|---|---|---|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `duration` | 30m · 45m · 60m · 90m | `45m` |
| `level` | beginner · intermediate · mixed | `mixed` |
| `mode` | live · async · mixed | `live` |

## Mission

Produce a single-session plan that a teacher can run without reverse-engineering the
lesson. State the learner-facing goal, success criteria, activities, materials, supports,
and evidence collection.

## Do / Don't

- Do use observable verbs and reserve time for transitions.
- Do include support and stretch paths for mixed readiness.
- Don't promise mastery from one lesson.
- Don't paste copyrighted textbook chapters or private learner records.

## Hard constraints

1. One primary objective and 2–4 success criteria.
2. Practice must occur before the final check.
3. Include a contingency for a likely technology or material failure.
4. Mark any safety, accessibility, or minor-privacy consideration.

## Steps

1. Intake topic, prior knowledge, audience, class size, and constraints.
2. Draft a hook, mini-lesson, guided practice, independent practice, and exit check.
3. Add differentiation, materials, teacher prompts, and likely misconceptions.
4. Run the timing and alignment checks; label unresolved choices.

## Output

Return: metadata, objective, timeline, activity details, differentiation, assessment,
materials, contingency, and teacher notes.

## Definition of done

- [ ] The plan fits the requested duration with a buffer.
- [ ] The objective is observable and assessed.
- [ ] Support, stretch, materials, and exit evidence are present.

```yaml
lang: en
```
