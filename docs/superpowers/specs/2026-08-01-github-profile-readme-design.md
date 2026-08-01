# GitHub Profile README Design

Date: 2026-08-01
Repo: `HydratedBattle/HydratedBattle` (special profile-README repo)

## Purpose

Single `README.md` serving dual audience: personal coding profile + promo for
Fountain City Systems (MSP, Kansas City). Static markdown only, no dynamic
API-based widgets (no stats cards, no skill badges, no pinned-repo section).

## Structure

1. **Header**
   - `# Tyler Hacker`
   - Tagline: `Automation · Security · Vibe Coding`
2. **Bio line**
   - One sentence tying personal coding focus (automation/scripting, security,
     vibe coding) to the business.
3. **Quote (blockquote)**
   - "The Kansas City Shuffle — when everybody looks right, you go left."
4. **Business callout**
   - Bold text + one shields.io link-badge pointing to `https://fcsystems.org`
   - Copy: "Need IT support in the Kansas City area? Fountain City Systems —
     Managed IT Services."

## Explicitly excluded

- GitHub stats/streak cards
- Skill/tech badges
- Pinned/featured projects section
- Separate social/contact links block (business link doubles as contact point)

## Testing

Visual check: render preview in GitHub (or local markdown preview) after
commit, confirm blockquote and badge render correctly in both light/dark
theme.
