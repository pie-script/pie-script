<div align="center">

```
┌────────────────────────────────────────────────────┐
│  root@pie-script:~$ whoami                         │
│  > CS student · AppSec + AI Security               │
│  root@pie-script:~$ cat status.txt                 │
│  > 3rd year · building in public · always learning │
└────────────────────────────────────────────────────┘
```

</div>

### `> about_me.sh`

```bash
$ echo $FOCUS
Application Security · AI/LLM Security · Vulnerability Research

$ echo $CURRENTLY_LEARNING
Prompt Injection & Agentic AI Risk · OWASP Top 10 for LLM Apps

$ cat rank.log
TryHackMe — Top 3%
```

I build small, honest security tools instead of just collecting
certificates — a scanner that actually catches misconfigured headers,
a testbed that actually demonstrates why the fix for prompt injection
lives in application code, not the model. Everything below is real,
working, and documented start to finish, mistakes included.

---

### `> pinned_projects.log`

**🛡️ [HTTP Security Header Scanner](https://github.com/pie-script/http-headers-scanner)**
Python CLI that scans any URL and grades its security headers A–F
against a weighted rules table. Catches missing HSTS, weak CSP,
clickjacking exposure, and more — with a full exit-code contract for
CI use.
`Python` `httpx` `rich`

**🤖 [LLM Agent Security Testbed](https://github.com/pie-script/llm-agent-testbed)**
A deliberately-vulnerable prototype testing whether an LLM agent with
tool access can be manipulated into leaking data. Naive vs. hardened
tool implementations, run against identical attack prompts, to
concretely demonstrate that the fix lives in the application layer —
not the model.
`Python` `Gemini API` `Tool Calling` `Prompt Injection`

---

### `> toolkit.json`

```json
{
  "languages": ["Python", "JavaScript", "C/C++", "Java"],
  "security": ["OWASP Top 10", "OWASP LLM Top 10", "Burp Suite (PortSwigger Academy)"],
  "ai_ml": ["LLM tool/function calling", "prompt injection testing", "agentic risk analysis"],
  "tooling": ["uv", "git", "LM Studio", "Ollama"]
}
```

---

### `> stats.log`

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=pie-script&show_icons=true&theme=chartreuse-dark&hide_border=true&count_private=true" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=pie-script&layout=compact&theme=chartreuse-dark&hide_border=true" />

<img src="https://github-readme-streak-stats.herokuapp.com/?user=pie-script&theme=chartreuse-dark&hide_border=true" />

</div>

> If any card above shows "0" or looks empty, it just means the stat
> hasn't caught up yet, or the repo's private — GitHub's stats APIs
> can take a little time to reflect a brand-new profile.

---

### `> interactive.exe`

<div align="center">

**🌍 [Launch the interactive globe →](https://pie-script.github.io/pie-script/)**

*(a small clickable/spinning world map — because a README can't run real code, but a linked page can)*

</div>

---

### `> connect.txt`

```
LinkedIn  → [add your link]
TryHackMe → [add your profile link]
```

<div align="center">

```
[ note: everything above is either shipped, or being built in the open. ]
```

</div>
