# GILL Protocol™ for Claude

By Ricardo Antoine | Boss Consulting

![Causal Pathways in purple and gold](assets/causal-pathways.png)

Version 0.7.1 packages the original 80 protocols and six graphical motifs.
It preserves the nine-stage SIQQPEECR cycle, Gill Reasoning, EBR
(Evidence-Bounded Retrodiction), and NICE
(Native Intelligence Cybernetic Emergence, a proposed architecture).

## Install in Claude

In Claude, open **Customize → Plugins** and add GILL Protocol™ once its directory listing is available.
Open GILL Protocol™ from the skill menu to activate it. The actual tools available
depend on your Claude surface, account and permissions.

## Load in Claude Code

Extract the ZIP to a directory named `gill-protocol`. From its parent directory:

```sh
claude --plugin-dir ./gill-protocol
```

Activate with `/gill-protocol:activate`. To run or stack protocols, add them as
arguments to the same skill:

```text
/gill-protocol:activate /Help
/gill-protocol:activate /EBR /RedTeam Compare the explanations supported by these notes.
```

The plugin bundles Markdown instructions, local reference files and artwork. It has no runtime dependencies or API keys of its own. The [command deck](skills/activate/references/command-deck.md) lists the 80 registered protocols and what they do. The Causal Pathways icon is configured for the directory listing.
## Data handling and support

GILL uses the conversation, files, or research sources that you authorize Claude to access. It may prepare files in a user-approved destination when you ask. It has no publisher-operated server, account database, or telemetry.

Research uses Claude's native search when available. Perplexity is optional and is used only when you explicitly authorize an available integration or supply its results. Private context and personal data must not be sent in public research queries. See the [privacy notice](PRIVACY.md) for details.

Report plugin issues through the repository's GitHub Issues page. Keep personal information and private conversation excerpts out of public issue reports.
