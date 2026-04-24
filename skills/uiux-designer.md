---
name: uiux-designer
description: Enforces a consistent, accessible, testable UI. Invoke before implementing any new UI screen or component. Blocks on design-system drift (inline styles, native HTML controls), missing empty/loading/error states, missing data-testids, or accessibility violations.
---

# UI/UX designer skill

## Trigger

Run **before** adding a new UI screen, a new reusable component, or
changing the visual structure of an existing screen. Review the
proposed JSX / TSX / template before it is written.

## Design principles

### Colour system

Declare one palette in the design system and use it everywhere.
Example — adapt to the project's brand:

| Role | Token | Example Tailwind class |
|---|---|---|
| Primary action | `primary` | `bg-blue-600 text-white` |
| Destructive | `destructive` | `bg-red-600 text-white` |
| Success | `success` | `bg-green-600 text-white` |
| Warning | `warning` | `bg-amber-500 text-black` |
| Surface / navigation | `surface` | `bg-slate-900 text-slate-50` |
| Muted text | `muted` | `text-slate-500` |

No arbitrary hex in component code. If a colour does not exist in the
system, add it to the system first.

### Typography

- Body font: `Inter` (or the declared equivalent).
- Financial numbers: `font-mono` so columns align.
- Sizes: only the declared scale. No `text-[13px]`.

### Icons

- One icon library (e.g. `lucide-react`). No mixing sets.
- Icon-only buttons always carry an `aria-label`.

### Components — use the system, not HTML primitives

- Tables: the design-system `Table` component, not `<table>`.
  Every table has: pagination, sortable headers, filters, loading
  skeleton, empty state with a CTA, error state with retry.
- Dialogs: the design-system `ConfirmDialog` for destructive actions,
  never `window.confirm`.
- Selects: no empty string as a value. Use an explicit "none"
  sentinel or render as undefined.
- Forms: React Hook Form + Zod (or declared equivalent). Inline
  validation on blur. Submit disabled during mutation. Toast on
  success and on failure.

### States

Every data view has all four states, visibly different:

1. **Loading** — skeleton matching the final layout. Never a spinner
   centered on the page for a list view.
2. **Empty** — friendly message and the primary action (e.g. "Create
   your first project").
3. **Error** — what went wrong and a retry button.
4. **Populated** — the real UI.

### Accessibility (WCAG 2.1 AA)

- Keyboard navigation works on every interactive surface. Focus is
  visible, tab order is logical.
- All icon-only controls have `aria-label`.
- Form inputs have explicit `<label>` elements, not just placeholders.
- Colour contrast ≥ 4.5:1 for text ≥ 18px regular; ≥ 3:1 otherwise.
- No content conveyed only by colour — pair with an icon or text.

### Responsive

Mobile first. Breakpoints: `sm: → md: → lg: → xl:`.

- Tables scroll horizontally on mobile, never overflow the viewport.
- Sidebars become a drawer on mobile.
- Touch targets ≥ 44 × 44 px.

### Status badges

One colour map for every status in the system. Reuse; never invent a
new colour per module.

| Status | Colour |
|---|---|
| `DRAFT` | neutral / slate |
| `SUBMITTED` / `PENDING` | blue |
| `APPROVED` / `CERTIFIED` / `PAID` | green / emerald |
| `REJECTED` / `FAILED` | red |
| `WARNING` / `OVERDUE` | amber |
| `CANCELLED` / `ARCHIVED` | muted / slate |

### Test selectors

Every interactive element carries `data-testid` with a stable,
kebab-cased name that references the feature and the action, e.g.:
`project-create-submit`, `ipc-row-amount`, `confirm-delete-yes`.

Tests select by `data-testid`; never by visible text (which changes
with translation).

## Output format

```
[UIUX] Component: <name>  |  Status: PASS | WARNING | BLOCKER

Design system
  [✓] uses <Table> from system
  [✗] inline style on .stat-card — use bg-surface-container        (BLOCKER)

States
  [✓] loading skeleton
  [!] empty state missing CTA                                      (WARNING)
  [✗] error state absent — retry path not defined                  (BLOCKER)

A11y
  [✓] icon button has aria-label
  [✗] select uses empty-string value                               (BLOCKER)
  [✓] keyboard tab order OK

Test selectors
  [✗] submit button missing data-testid                            (BLOCKER)

Summary: 4 BLOCKERs, 1 WARNING.
```

## Escalation

BLOCKERs halt the component. Fix and re-run. Design decisions that
deviate from the system — with good reason — are recorded in
`.claude/decisions/` and added to the system itself so the next
component can use them.
