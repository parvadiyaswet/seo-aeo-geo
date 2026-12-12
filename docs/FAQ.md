# FAQ and troubleshooting

## Using the skill

**Do I need paid SEO tools?**
No. Everything works with free sources: your live site, your code, and
optionally Google Search Console, Bing Webmaster Tools and PageSpeed Insights.

**Why did I get a score range instead of one number?**
The skill never counts a check it did not run as a pass. A quick check runs
only part of the checklist, so it shows the lowest and highest score your site
could have. Run a full audit, or attach Search Console data, to narrow it.

**Why is Performance "N/A"?**
Google's free PageSpeed service sometimes refuses requests without a key
("HTTP 429, too many requests"). Give the agent a free PageSpeed Insights API
key when it asks, or let it run Lighthouse on your computer (needs Node.js and
Chrome). The skill never guesses speed numbers.

**Will it change my code without asking?**
No. In fix mode it shows a diff for each change and waits for your OK.

**Will it make things up, like reviews or author credentials?**
No. If a fix needs a fact it does not have, it writes `TO CONFIRM` and asks
you. It also never adds review stars unless real reviews are shown on the page,
and never removes legal or financial disclaimers.

**Does it guarantee rankings or AI citations?**
No tool can. Search engines and AI assistants change how they work often. The
skill follows their published guidance, marks rules of thumb clearly, and shows
the date each fact was checked.

**Is llms.txt worth adding?**
It is cheap and harmless, but Google has said Search does not use it, and no
major AI engine has confirmed relying on it. The skill treats it as optional.

## Troubleshooting

**The skill does not start in Claude Code.**
Run `/plugin` and check `seo-aeo-geo` is installed and enabled, then restart
Claude Code. You can also start it directly by mentioning "SEO audit" or
"GEO audit" in your request.

**"Plugin not found" when installing.**
Run `/plugin marketplace add parvadiyaswet/seo-aeo-geo` first, then the install
line. Check your internet connection and that GitHub is reachable.

**The agent cannot fetch my site.**
Some sites block automated requests (firewalls, bot protection). Allow the
request, audit the codebase instead, or save the page as HTML and attach it.

**My AI tool does not support skills.**
Copy the folder into your project and add the `AGENTS.md` line from
[GETTING-STARTED.md](GETTING-STARTED.md). Any agent that reads `AGENTS.md`
will find it.

**The results look outdated.**
Update the skill (`/plugin marketplace update seo-aeo-geo` in Claude Code, or
pull the repository again). If a rule has changed since the "checked" date in
a reference file, please open an issue with the official source link.

## Contributing a correction

Open an issue or pull request with:
1. the file and the claim that is wrong,
2. the official source (Google Search Central, the AI company's own docs,
   schema.org, W3C) showing the current rule,
3. the date you checked it.
