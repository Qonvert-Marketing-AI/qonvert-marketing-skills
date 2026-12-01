# Free placement directory

Find places to launch a product, list a local business or share software at no charge for the basic route described. Every entry links to the platform's own submission instructions or policy. Eligibility, moderation and region restrictions vary.

[Browse in Qonvert](https://qonvert.ai/dashboard/scenarios) · [Register for Qonvert](https://qonvert.ai/sign-in?utm_source=github&utm_medium=free_placements&utm_campaign=community_catalog) · [Suggest a change on GitHub](https://github.com/Qonvert-Marketing-AI/qonvert-marketing-skills/edit/main/directories/free-placements/catalog.json)

## Get a shortlist in your assistant

Use Qonvert Connect at `https://mcp.qonvert.ai/mcp` with a Streamable HTTP MCP client. You can list the catalog or ask for recommendations before signing in to Qonvert. [Connection guide](../../guides/connect-qonvert.md)

> I run a repair shop that sees customers in person in Russia. Use Qonvert Connect to suggest free local profiles. Show the official instructions and the eligibility or verification step for each option.

Use `get_free_placement_guidance` for a shortlist matched to the business type, stage, market, and goal. Use `list_free_placement_catalog` to browse the full list. Check each platform’s rules and any existing profile before submitting anything.

## Contribute

1. Edit [catalog.json](catalog.json) through GitHub or fork this repository and make a commit on your branch.
2. Add one entry or fix the existing one. Use an official HTTPS help or submission link and verify that the basic route is free. Mention any eligibility, queue, review or geographic restriction that changes whether someone can use it.
3. Open a pull request. Include the official source for the change. Reviewers check the listing, translations and absence of duplicate or promotional links before it can enter Qonvert.

Use a stable lowercase ID with underscores, the official name, one category, the official URL, and the date you checked it in YYYY-MM-DD. Write a short original description in English, Russian and Spanish. Copy the shape of an existing row. Categories are `launch`, `local`, `software`, `profiles`, `reviews`, `developer` and `community`. Paid-only listings, affiliate links, paid placement requests and ranking edits belong outside this file.

Reviewed updates become available in Qonvert after the next applicable release.
