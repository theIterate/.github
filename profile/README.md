### theiterate

**CI for prompts.**

Every team shipping AI edits prompts by feel. We run each change against real
cases and tell you the truth — what improved, what quietly broke — then let you
promote the winner and serve it live.

**[theiterate.com](https://theiterate.com)** ·
**[Discussions](https://github.com/orgs/theIterate/discussions)** (how you reach us)

---

#### The loop

1. **Paste a prompt** — we draft a starter test set (empty, adversarial, weird formats).
2. **Run versions** — score with rules + an LLM judge; regressions surface first.
3. **Promote & serve** — fetch the live prompt over the API; shipping an edit ≠ redeploy.

#### Fetch a live prompt

```ts
import { Theiterate, interpolate } from "theiterate";

const ti = new Theiterate({ apiKey: process.env.THEITERATE_API_KEY! });
const prompt = await ti.getPrompt("support-classifier");
const text = interpolate(prompt.body, { ticket: "I was double charged" });
```

```python
import os
from theiterate import Theiterate, interpolate

ti = Theiterate(api_key=os.environ["THEITERATE_API_KEY"])
prompt = ti.get_prompt("support-classifier")
text = interpolate(prompt.body, {"ticket": "I was double charged"})
```

#### Fail the PR if it regressed

```yaml
- uses: theIterate/theiterate-action@main
  with:
    api-key: ${{ secrets.THEITERATE_API_KEY }}
    prompt: support-classifier
    body-file: prompts/support-classifier.md
```

---

#### Public repos

| | |
|---|---|
| [theiterate-sdk](https://github.com/theIterate/theiterate-sdk) | JS / TypeScript client |
| [theiterate-py-sdk](https://github.com/theIterate/theiterate-py-sdk) | Python client |
| [theiterate-action](https://github.com/theIterate/theiterate-action) | GitHub Action for prompt CI |
| [theiterate-discussions](https://github.com/theIterate/theiterate-discussions) | Support & community |

No public support email — [ask in Discussions](https://github.com/orgs/theIterate/discussions).
