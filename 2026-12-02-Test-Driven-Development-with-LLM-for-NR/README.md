# 2026-12-02: Test-Driven Development with LLM for Numerical Relativity

## Grill-me skills

* [grill-me](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me)

* [grill-with-docs](https://github.com/mattpocock/skills/tree/main/skills/engineering/grill-with-docs)

## Use loops

* codex: [`/goal`](https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex)

* claude: [`/goal`](https://code.claude.com/docs/en/goal)

## Schedule tasks

* codex:  [prompt](https://learn.chatgpt.com/docs/automations?surface=cli)

* claude: [`/loop`](https://code.claude.com/docs/en/scheduled-tasks)

## Use LLM on HPC with ssh proxy

```
ssh -4 -o ControlMaster=auto -S ~/.ssh/codex-control/%C -o ControlPersist=24h -o ServerAliveInterval=30 -o ServerAliveCountMax=3 -fN user@cluster
```

```
Host rostam
    #remoteforward 127.0.0.1:8000 127.0.0.1:8000
    # job runner
    # work dir: /work/sbrandt
    hostname rostam.cct.lsu.edu
    ProxyJump bounce
    forwardx11 yes
    forwardx11trusted yes
    ControlMaster auto
    ControlPath ~/.ssh/cm-%r@%h:%p
    ControlPersist 24h
    ServerAliveInterval 60
    ServerAliveCountMax 5
```

```
ssh -O exit rostam
```

## Slides

* [Test-Driven-Development-with-LLM-for-NR.pdf](Zhu-Test-Driven-Development-with-LLM-for-NR.pdf)
