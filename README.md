# yolkolabs/agent-skills

Machine-readable entry points for AI agents that work with [Yolko](https://yolko.xyz): NFTs on Base that hold real tokenized stock.

| File | What it is |
|---|---|
| [`yolko/SKILL.md`](yolko/SKILL.md) | The agent skill: discover what a wallet can mint, mint, redeem, claim and create collections from the user's own wallet through Yolko's Prepare API. Also served at <https://yolko.xyz/skill.md>. |
| [`yolko/catalog.json`](yolko/catalog.json), [`yolko/logo.svg`](yolko/logo.svg) | Listing metadata for Bankr's skill catalog. |
| [`llms.txt`](llms.txt) | Compact description of the SDK, REST and Prepare API and the rules worth knowing. Also served at <https://yolko.xyz/llms.txt>. |

The skill was written for [Bankr](https://bankr.bot) (submitted to [BankrBot/skills](https://github.com/BankrBot/skills) as pull request #910), but any agent that can call HTTP and send a transaction from the user's wallet can follow it. It holds no keys and needs no API key; every transaction is prepared unsigned and simulated, and the user's wallet signs.

The API reference is at <https://yolko.xyz/developers>. The contracts are not audited and stock tokens are not offered in the United States; nothing here is investment advice.

## This repository is a mirror

The files are published from Yolko's private source repository at each release and carry the source commit in the commit message. Issues and pull requests are welcome; accepted changes are carried into the source repository and show up in the next release (see [CONTRIBUTING](https://github.com/yolkolabs/.github/blob/main/CONTRIBUTING.md)). Report vulnerabilities as described in [SECURITY](https://github.com/yolkolabs/.github/blob/main/SECURITY.md).

MIT licensed. The Yolko name, logos and card art are not covered by the license.
