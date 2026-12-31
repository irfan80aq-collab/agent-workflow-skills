# Creator Workflow Skills

Practical, field-tested workflow skills for people who publish content
every day with AI assistance — and for the agents who help them.

These are not prompt collections. Each skill is a complete operating
procedure distilled from daily production across multiple publishing
surfaces: how to keep a queue covered without risking an account, how to
prove a post is actually live and visible, how to QC generated media
before it ships, and how to verify a "free" tool before trusting it.

## Who this is for

- Solo creators and small teams publishing daily on Facebook, YouTube,
  Instagram, or TikTok.
- Anyone running AI agents (Claude Code, Codex, or similar) for content
  production who wants repeatable, evidence-based procedures instead of
  one-off prompts.

## The skills

| Skill | What it does |
|---|---|
| [keep-lines-producing-daily](skills/keep-lines-producing-daily/SKILL.md) | Run each publishing line from an evidence-ticked checklist, produce from ready stock without waiting, and surface blockers the same day. |
| [account-safe-queue-coverage](skills/account-safe-queue-coverage/SKILL.md) | Map browser, profile, and destination before posting; stop at every account-safety line; audit every queue and prove posts are visible from outside, without a login. |
| [pilot-first-presentation](skills/pilot-first-presentation/SKILL.md) | Decode a reference, write a second-by-second beat sheet, and build one pilot for approval before making the next video. |
| [generated-media-qc](skills/generated-media-qc/SKILL.md) | Check AI-generated clips and stills in full — identity, outfit continuity, script, voice, motion, watermark — before download, scheduling, or posting. |
| [stock-and-space-management](skills/stock-and-space-management/SKILL.md) | Check your own stock before pulling anything new, mark every scheduled/posted item so nothing repeats, and archive finished work with count-and-size verification. |
| [delivery-ownership-and-follow-through](skills/delivery-ownership-and-follow-through/SKILL.md) | Own a delivery from promise to live post: check access before promising, never substitute topic or voice to fill a slot, chase hand-posted items until live. |
| [free-tool-verification](skills/free-tool-verification/SKILL.md) | Verify a tool is actually free and safe before spending time or data on it. |
| [verify-tool-claims](skills/verify-tool-claims/SKILL.md) | Check a tool's claims against primary sources before repeating or publishing them. |
| [shelf-check](skills/shelf-check/SKILL.md) | Use what you already own first: pick an installed skill/tool for every brief and prove it shows in the output. |

## How to use

Each skill is a single `SKILL.md` file with YAML frontmatter (`name` +
`description`), following the agent-skills convention:

1. Copy the skill folders you want into your agent's skills directory
   (for example `~/.claude/skills/` for Claude Code, or your Codex skills
   folder).
2. The agent picks a skill up from its description, or you can invoke it
   by name at the start of a task.
3. Adapt the checklists to your surfaces: the procedures are written to
   be platform-general, with Facebook/YouTube/Instagram/TikTok examples.

No code, no dependencies, no API keys. The skills are procedures and
checklists you can read, fork, and improve.

## Principles behind these skills

- **Evidence over claims.** "Done" means a live URL, a post ID, or a
  measured value — never an intention or a schedule alone.
- **Partial is said plainly, first.** What did not happen is reported
  before what did.
- **Account safety is a hard line.** Never touch a login you were not
  handed already signed in; stop at security prompts.
- **One pilot before a batch.** Approval on a single finished piece
  beats ten unreviewed ones.
- **Use the shelf before buying.** Owned tools that never reach
  production are the real cost.

## License

MIT — see [LICENSE](LICENSE). Use, fork, and adapt freely.
