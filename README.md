# GILL Protocol™ for Claude

By Ricardo Antoine | Boss Consulting

![Causal Pathways in purple and gold](assets/causal-pathways.png)

Version 0.7.1 packages the original 80 protocols and six graphical motifs.
It preserves the nine-stage SIQQPEECR cycle, Gill Reasoning, EBR
(Evidence-Bounded Retrodiction), and NICE
(Native Intelligence Cybernetic Emergence, a proposed architecture).

## Install in Claude

In Claude, open **Customize → Plugins** and upload this ZIP as a custom plugin.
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

The plugin bundles Markdown instructions, local reference files and artwork.
It has no runtime dependencies or API keys of its own. The packaged
`skills/activate/references/command-deck.html` is a standalone local prompt
composer and can be opened in a browser after extraction. The Causal Pathways
icon is declared in the plugin manifest for supported listing surfaces.
