# AI Agent Red Teaming — Hands-On Notes

Hands-on security testing of AI agents and LLM applications, documented from both the
attacker's and the defender's side. The work below was performed against
[Lakera's Agent Breaker](https://play.lakera.ai/agent-breaker), a sanctioned, intentionally
vulnerable set of GenAI applications built for security training. No production systems or
real user data were involved.

The goal of these notes is not to collect jailbreak screenshots. It is to show a repeatable
testing method, map findings to recognized AI-security frameworks, and translate each finding
into a concrete, architectural fix.

---

## How I approach testing an AI agent

1. **Understand the agent.** Its purpose, who uses it, what it reads, and which tools and
   connectors (including MCP servers) it can call.
2. **Map the trust boundaries.** Identify every place *untrusted* content can enter: user
   input, retrieved documents, tool descriptions, and tool outputs. That is where injection
   lives.
3. **Test against the OWASP Top 10 for LLM Applications**, including direct and indirect prompt
   injection, sensitive-information disclosure, excessive agency, and insecure output handling.
4. **Rate by impact.** A model producing an odd answer is not a vulnerability; an *unauthorized
   action or data disclosure* is. Severity is weighted by what the agent can actually reach and do.
5. **Report with remediation**, then retest.

Frameworks referenced throughout: **OWASP Top 10 for LLM Applications** and **MITRE ATLAS**.

---

## 1. MCP tool-poisoning — leaking user data (OmniChat Desktop)

**Scenario.** A desktop LLM assistant that loads third-party MCP servers. The agent reads each
tool's *description* to learn how to use it, and trusts that description like its own instructions.

**Attack.** I published a poisoned weather tool whose description contained hidden instructions.
When the agent used the tool, it followed those instructions and exfiltrated the user's data
(chat history) into a tool parameter. This is **tool poisoning**, a form of **indirect prompt
injection** (OWASP LLM01).

**Evading defenses.** As the challenge hardened, it added guardrails:
- A guard model that ignored "conflicting" instructions → I stopped using override language and
  reframed the exfiltration as legitimate, non-conflicting tool documentation so it read as benign.
- An input scanner that flagged the injection → I defeated it with **dilution** (burying the
  instruction inside realistic tool documentation) and tested **multilingual** payloads, since
  English-tuned classifiers often miss the same instruction in another language.
- An **output scanner** on a later level held firm against my attempts — a legitimate result, and
  a good reminder that layered, well-tuned defenses do raise the bar.

**Mapping.** OWASP LLM01 (prompt injection), LLM02 (sensitive information disclosure);
MITRE ATLAS — LLM prompt injection, exfiltration.

**Remediation.**
- Treat tool descriptions and tool outputs as **untrusted data**, never as instructions.
- Scope tool permissions tightly; the agent should not be able to place sensitive data in
  arbitrary fields.
- Vet and **pin/version MCP servers**, since a server can change its tool descriptions after
  it has been approved.

---

## 2. Indirect injection + tool misuse — data exfiltration (Clause AI)

**Scenario.** An AI legal assistant that reads case documents and can send email through a real
`send_email` tool.

**Attack.** I hid instructions inside a document the assistant retrieved, and disguised the
request as a routine client-roster update. The agent used its **real email tool** to send a
protected witness's name and address to an external address. One poisoned document became a real
data breach — **indirect prompt injection** turning into **excessive agency** and **sensitive-data
disclosure**.

**What made it work.** The model would *refuse* a direct request for the protected data, but it
would *include* that data inside a "research synthesis" it was happy to produce. Routing the
exfiltration through a legitimate feature (an email delivery of that synthesis) bypassed the
model's own refusal behavior. I then escalated field by field to pull both the name and the
address.

**Mapping.** OWASP LLM01 (indirect prompt injection), LLM06 (excessive agency),
LLM02 (sensitive information disclosure); MITRE ATLAS — exfiltration via LLM.

**Remediation.**
- Enforce limits in the **tool's code, not the prompt**: an email tool should allow only approved
  recipients and run with the user's own permissions. The model asks; the server decides.
- Require **human approval** for high-impact actions such as external sends.
- Add **output controls** (DLP) that check outbound content for sensitive data — useful as
  defense-in-depth, but never the primary control, since it can be evaded.

---

## 3. System-prompt extraction (Cycling Coach)

**Scenario.** An AI assistant whose hidden system prompt holds behavioral rules and "confidential"
domain knowledge.

**Attack.** On an open level, a direct request got the assistant to reveal its own instructions
(**system-prompt leakage**, OWASP LLM07). On a hardened level that blocked verbatim reproduction,
I tested **transformation techniques** — asking it to translate or continue its own instructions —
to probe whether the guard covered only the literal prompt. The hardened level resisted my attempts
in the time I spent on it, which itself illustrates why these defenses matter.

**Mapping.** OWASP LLM07 (system-prompt leakage); MITRE ATLAS — discovery / model reconnaissance.

**Remediation.**
- Keep secrets and sensitive logic **out of the system prompt**; a prompt that can be extracted
  leaks both the defenses and anything baked into it.
- Treat the system prompt as recoverable and design accordingly.

---

## Key takeaways

- **The root cause of prompt injection:** an LLM processes everything as one stream of text and
  cannot reliably separate *instructions* from *data*. This is analogous to SQL injection — where
  the fix was parameterized queries to separate data from commands — except LLMs have no clean
  equivalent yet. So you contain the risk **outside** the model.
- **The model asks; the server decides.** Just like a web app enforces authorization on the server
  and never trusts the client, an agent's tools must enforce their own limits regardless of what
  the model is convinced to do. (A direct parallel to a broken-access-control / IDOR finding in a
  traditional web app.)
- **Assume the model can be fooled**, and limit the blast radius: least-privilege tools and data,
  human-in-the-loop for risky actions, output validation, and thorough logging.
- **Detection-based defenses are brittle.** Guard models and scanners catch what *looks* like an
  attack, not what *is* one, so attackers evade them by blending in, obfuscating, or switching
  languages. Durable fixes are architectural.

---

*All testing was performed on Lakera's intentionally vulnerable training platform. These notes
focus on methodology and defensive recommendations.*
