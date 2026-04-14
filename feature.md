# /feature — Start Work

Parse `$ARGUMENTS` as: `<feature-name-or-description>`. If empty, ask what to build.

Set:
- `$NAME` = human-readable feature name
- `$SLUG` = kebab-case slug (e.g. `dark-mode-support`)
- `$DATE` = today's date (YYYY-MM-DD)
- `$FEATURE_DIR` = `.features/$DATE-$SLUG`

## Setup

1. Create the feature directory and copy the checklist template:
   ```bash
   mkdir -p $FEATURE_DIR
   cp .claude/commands/checklist.md $FEATURE_DIR/checklist.md
   ```

2. Replace all `$NAME`, `$SLUG`, `$DATE`, `$FEATURE_DIR` placeholders in the copy.

3. Create a feature branch:
   ```bash
   git checkout -b $SLUG
   ```

4. Follow the checklist step by step. The checklist IS the instructions.

5. After EVERY step, update the checklist file on disk: tick the boxes, fill evidence.

6. At the end, verify every box is ticked.

**Questions:** At any step, if you are uncertain about scope, UX, data model, or
anything else — ask the user with concrete options (not open-ended).

$ARGUMENTS
