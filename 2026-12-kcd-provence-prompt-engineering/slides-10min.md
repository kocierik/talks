---
theme: default
title: "Prompt Engineering for Developers: Reliable Results from LLMs"
info: KCD Provence 2026 
author: Erik
keywords: LLM, prompt engineering, context engineering, skills, agents, harness, evals, cloud-native
mdc: true
colorSchema: dark
fonts:
  sans: IBM Plex Sans
  serif: IBM Plex Serif
  mono: IBM Plex Mono
transition: slide-left
defaults:
  class: deck-10
---

<div class="kcd-cover">
  <img class="kcd-cover-art" src="/kcd-cover-bg.png" alt="Kubernetes Community Days Provence cover artwork." />
  <div class="kcd-cover-title kcd-cover-title-main">Prompt Engineering</div>
  <div class="kcd-cover-title kcd-cover-title-sub">for Developers</div>
  <div class="kcd-cover-title-tagline">How to Get Reliable Results from LLMs</div>
  <div class="kcd-cover-speaker">Erik Koci</div>
  <div class="kcd-cover-role">DevOps Engineer · Amadeus</div>
  <div class="kcd-cover-date">10 December 2026 · Aix-en-Provence</div>
</div>

---

<div class="eyebrow">SPEAKER</div>

<div class="speaker-intro-layout">
  <img class="speaker-intro-photo" src="/speaker-erik-koci.png" alt="Erik Koci" />
  <div class="speaker-intro-copy">
    <!-- <h1 class="speaker-intro-name">Erik</h1> -->
    <p class="speaker-intro-role">DevOps Engineer · Amadeus</p>
    <div class="speaker-intro-highlights">
      <div><span class="step-num" style="color:var(--acid)">1</span><span>Passionate about AI, cloud, and open-source</span></div>
      <div><span class="step-num" style="color:var(--coral)">2</span><span>Double master's degree from Polytech Sophia Antipolis and University of Bologna</span></div>
      <div><span class="step-num" style="color:var(--teal)">3</span><span>Speaker at WeAreDevelopers World Congress 2026 in Berlin and HashiCorp conferences</span></div>
    </div>
    <div class="speaker-intro-contact">github.com/kocierik · erik.man.ovh</div>
  </div>
</div>

<div class="footer-note"><span></span><span>{{ $page }}</span></div>

---

<div class="eyebrow">AGENDA</div>

<h2>Where does a <span style="color:var(--acid)">reliable answer</span> come from?</h2>

<div style="display:grid;gap:.5rem;margin-top:.4rem">
  <div style="display:grid;grid-template-columns:auto 7.5rem 1fr;align-items:center;gap:1rem;padding:.45rem .9rem;border-left:4px solid var(--pink);background:#17232b">
    <span class="step-num" style="color:var(--pink);margin:0">1</span>
    <span style="color:var(--pink);font:700 .85rem 'IBM Plex Mono',monospace">PROMPT</span>
    <span style="color:var(--ink);font-size:1rem">Turn a guess into an investigation</span>
  </div>
  <div style="display:grid;grid-template-columns:auto 7.5rem 1fr;align-items:center;gap:1rem;padding:.45rem .9rem;border-left:4px solid var(--violet);background:#17232b">
    <span class="step-num" style="color:var(--violet);margin:0">2</span>
    <span style="color:var(--violet);font:700 .85rem 'IBM Plex Mono',monospace">CONTEXT</span>
    <span style="color:var(--ink);font-size:1rem">Load the evidence, keep the state outside</span>
  </div>
  <div style="display:grid;grid-template-columns:auto 7.5rem 1fr;align-items:center;gap:1rem;padding:.45rem .9rem;border-left:4px solid var(--teal);background:#17232b">
    <span class="step-num" style="color:var(--teal);margin:0">3</span>
    <span style="color:var(--teal);font:700 .85rem 'IBM Plex Mono',monospace">SKILLS</span>
    <span style="color:var(--ink);font-size:1rem">Reuse the team's method</span>
  </div>
  <div style="display:grid;grid-template-columns:auto 7.5rem 1fr;align-items:center;gap:1rem;padding:.45rem .9rem;border-left:4px solid var(--coral);background:#17232b">
    <span class="step-num" style="color:var(--coral);margin:0">4</span>
    <span style="color:var(--coral);font:700 .85rem 'IBM Plex Mono',monospace">AGENTS</span>
    <span style="color:var(--ink);font-size:1rem">Let it choose the next step</span>
  </div>
  <div style="display:grid;grid-template-columns:auto 7.5rem 1fr;align-items:center;gap:1rem;padding:.45rem .9rem;border-left:4px solid var(--sky);background:#17232b">
    <span class="step-num" style="color:var(--sky);margin:0">5</span>
    <span style="color:var(--sky);font:700 .85rem 'IBM Plex Mono',monospace">HARNESS</span>
    <span style="color:var(--ink);font-size:1rem">Control the action, prove the outcome</span>
  </div>
</div>

<div class="footer-note"><span></span><span>{{ $page }}</span></div>

---

<div class="eyebrow" style="color:var(--pink)">1 / PROMPT</div>

<h2>A clear brief turns a guess into <span style="color:var(--acid)">an investigation.</span></h2>

<div style="display:grid;grid-template-columns:1.15fr .85fr;gap:1.6rem;margin-top:.4rem">
  <div style="display:flex;flex-direction:column;gap:.55rem">
    <div class="kicker" style="font-size:.72rem;color:var(--muted)">BEFORE · ONE LINE</div>
    <div class="terminal" style="font-size:.85rem;padding:.75rem 1rem;min-height:0">
      <div class="prompt">$ developer@laptop:~$</div>
      <div style="margin-top:.4rem;color:#f2f0e9">Why is my Kubernetes pod crashing? Fix it.</div>
    </div>
    <div class="terminal" style="font-size:.78rem;padding:.75rem 1rem;min-height:0">
      <div class="warn">model ›</div>
      <div style="margin-top:.4rem;color:#f2f0e9">Probably the memory limit. Raise it to 2Gi and redeploy.</div>
    </div>
  </div>
  <div style="display:flex;flex-direction:column;gap:.55rem">
    <div class="kicker" style="font-size:.72rem;color:var(--pink)">AFTER · CLEAR BRIEF</div>
    <div class="prompt-card prompt-card-simple" style="gap:.4rem">
      <div class="prompt-section" style="grid-template-columns:5rem 1fr;border:0;border-left:4px solid var(--pink);background:#17232b"><span class="prompt-tag" style="color:var(--pink)">GOAL</span><span class="prompt-value">Find the root cause</span></div>
      <div class="prompt-section" style="grid-template-columns:5rem 1fr;border:0;border-left:4px solid var(--pink);background:#17232b"><span class="prompt-tag" style="color:var(--pink)">EVIDENCE</span><span class="prompt-value">3 pods · "invalid config"</span></div>
      <div class="prompt-section" style="grid-template-columns:5rem 1fr;border:0;border-left:4px solid var(--pink);background:#17232b"><span class="prompt-tag" style="color:var(--pink)">LIMITS</span><span class="prompt-value">Read-only</span></div>
      <div class="prompt-section" style="grid-template-columns:5rem 1fr;border:0;border-left:4px solid var(--pink);background:#17232b"><span class="prompt-tag" style="color:var(--pink)">OUTPUT</span><span class="prompt-value">Facts · hypotheses · checks</span></div>
      <div class="prompt-section" style="grid-template-columns:5rem 1fr;border:0;border-left:4px solid var(--pink);background:#17232b"><span class="prompt-tag" style="color:var(--pink)">VERIFY</span><span class="prompt-value">How to confirm each one</span></div>
    </div>
  </div>
</div>

<div class="footer-note"><span></span><span>{{ $page }}</span></div>

---

<div class="eyebrow" style="color:var(--violet)">2 / CONTEXT</div>

<h2>The prompt is only one part of the context.</h2>

<div class="workflow-chain" style="margin-top:1.5rem">
  <div class="workflow-column">
    <div class="node c-violet">INSTRUCTIONS</div>
    <div class="workflow-block block-neutral"><div class="kicker" style="color:var(--violet)">GOAL</div><p class="small">intent + boundaries</p></div>
  </div>
  <div class="arrow" style="color:var(--violet)">+</div>
  <div class="workflow-column">
    <div class="node c-violet">EVIDENCE</div>
    <div class="workflow-block block-neutral"><div class="kicker" style="color:var(--violet)">STATE</div><p class="small">logs + config + changes</p></div>
  </div>
  <div class="arrow" style="color:var(--violet)">+</div>
  <div class="workflow-column">
    <div class="node c-violet">CAPABILITIES</div>
    <div class="workflow-block block-neutral"><div class="kicker" style="color:var(--violet)">TOOLS</div><p class="small">shell + APIs + MCP</p></div>
  </div>
  <div class="arrow" style="color:var(--violet)">+</div>
  <div class="workflow-column">
    <div class="node c-violet">PROCEDURE</div>
    <div class="workflow-block block-neutral"><div class="kicker" style="color:var(--violet)">SKILLS</div><p class="small">the team's method</p></div>
  </div>
</div>

<div class="grid grid-cols-3 gap-3" style="margin-top:1.05rem">
  <div class="panel panel-violet" style="padding:.65rem .8rem;min-height:0"><div class="kicker" style="color:var(--violet)">BEADS</div><p class="small" style="margin:.2rem 0 0">Task graph · what is next?</p></div>
  <div class="panel panel-violet" style="padding:.65rem .8rem;min-height:0"><div class="kicker" style="color:var(--violet)">CLAUDE-MEM</div><p class="small" style="margin:.2rem 0 0">Session memory · what happened?</p></div>
  <div class="panel panel-violet" style="padding:.65rem .8rem;min-height:0"><div class="kicker" style="color:var(--violet)">SPEC KIT</div><p class="small" style="margin:.2rem 0 0">Specs and plans · why?</p></div>
</div>

<div class="panel panel-violet" style="margin-top:.75rem;padding:.65rem .9rem;min-height:0">
  <p style="color:var(--ink);margin:0"><b>Keep state outside the model:</b> load evidence on demand, save decisions for later.<br>
  <a class="skill-link" style="font-size:.9rem" href="https://github.com/rtk-ai/rtk" target="_blank" rel="noopener noreferrer">RTK</a> compresses CLI output before the model reads it.</p>
</div>

<div class="footer-note"><span></span><a class="skill-link" href="https://github.com/thedotmack/claude-mem" target="_blank" rel="noopener noreferrer">CLAUDE-MEM</a><span>{{ $page }}</span></div>

---

<div class="eyebrow" style="color:var(--teal)">3 / SKILLS</div>

<h2>Manage skills <span style="color:var(--acid)">like code.</span></h2>

<div class="workflow-chain" style="margin-top:1.2rem">
  <div class="workflow-column"><div class="node c-teal">FIND</div><div class="workflow-block block-neutral"><div class="kicker" style="color:var(--teal)">REUSE</div><p class="small">search first</p></div></div>
  <div class="arrow" style="color:var(--teal)">→</div>
  <div class="workflow-column"><div class="node c-teal">CREATE</div><div class="workflow-block block-neutral"><div class="kicker" style="color:var(--teal)">SCOPE</div><p class="small">one clear job</p></div></div>
  <div class="arrow" style="color:var(--teal)">→</div>
  <div class="workflow-column"><div class="node c-teal">TEST</div><div class="workflow-block block-neutral"><div class="kicker" style="color:var(--teal)">EVAL</div><p class="small">with / without</p></div></div>
  <div class="arrow" style="color:var(--teal)">→</div>
  <div class="workflow-column"><div class="node c-teal">SHARE</div><div class="workflow-block block-neutral"><div class="kicker" style="color:var(--teal)">VERSION</div><p class="small">pin + review</p></div></div>
</div>

<div class="panel panel-teal" style="margin-top:1.1rem;padding:.8rem 1rem;min-height:0">
  <div class="kicker" style="color:var(--teal)">INSTALL A LOCAL SKILL</div>
  <div class="terminal" style="margin-top:.45rem;padding:.55rem .75rem;line-height:1.3;white-space:nowrap;min-height:0">
<span class="prompt">$ npx -y skills add [PATH] --skill k8s-triage</span>
  </div>
</div>

<div class="panel panel-teal" style="margin-top:.7rem;padding:.6rem .9rem;min-height:0">
  <p style="color:var(--ink);margin:0"><b>Treat it as a dependency:</b> a skill changes agent behavior, so pin it, review it and diff it.</p>
</div>

<div class="footer-note"><span></span><a class="skill-link" href="https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md" target="_blank" rel="noopener noreferrer">ANTHROPIC SKILL CREATOR</a><span>{{ $page }}</span></div>

---

<div class="eyebrow" style="color:var(--coral)">4 / AGENTS</div>

<h2>Skills, tools and agents do different jobs.</h2>

<div class="panel panel-coral" style="padding:.65rem .9rem;min-height:0">
  <p style="font-size:.9rem;line-height:1.35;color:var(--ink);margin:0"><b>An agent is a loop with a goal:</b> it picks the next step, runs a tool, checks the result, all within its permissions.</p>
</div>

<div class="grid grid-cols-3 gap-3" style="margin-top:1.2rem">
  <div class="panel panel-coral" style="padding:.7rem .85rem;min-height:0">
    <div class="big-step" style="color:var(--coral);font:700 1.15rem 'IBM Plex Mono',monospace">SKILL</div>
    <p class="small" style="margin:.25rem 0 0">How to do the task</p>
    <div class="terminal" style="margin-top:.5rem;padding:.4rem .6rem;min-height:0;font-size:.66rem;line-height:1.3"><span class="prompt">k8s-triage</span><br>events → logs → config diff</div>
  </div>
  <div class="panel panel-coral" style="padding:.7rem .85rem;min-height:0">
    <div class="big-step" style="color:var(--coral);font:700 1.15rem 'IBM Plex Mono',monospace">TOOL</div>
    <p class="small" style="margin:.25rem 0 0">What the system can do</p>
    <div class="terminal" style="margin-top:.5rem;padding:.4rem .6rem;min-height:0;font-size:.66rem;line-height:1.3"><span class="prompt">$ kubectl logs / describe</span><br>read-only access</div>
  </div>
  <div class="panel panel-coral" style="padding:.7rem .85rem;min-height:0">
    <div class="big-step" style="color:var(--coral);font:700 1.15rem 'IBM Plex Mono',monospace">AGENT</div>
    <p class="small" style="margin:.25rem 0 0">What to do next</p>
    <div class="terminal" style="margin-top:.5rem;padding:.4rem .6rem;min-height:0;font-size:.66rem;line-height:1.3"><span class="warn">"config error" in logs</span><br>→ inspect the ConfigMap next</div>
  </div>
</div>

<div class="flow" style="margin-top:1.5rem;justify-content:center">
  <div class="node c-coral">OBSERVE</div><div class="arrow">→</div>
  <div class="node c-coral">CHOOSE</div><div class="arrow">→</div>
  <div class="node c-coral">INSPECT</div><div class="arrow">→</div>
  <div class="node c-coral">EVALUATE</div><div class="arrow">→</div>
  <div style="display:flex;flex-direction:column;gap:.3rem;text-align:center">
    <span class="badge badge-mute">↺ continue</span>
    <span class="badge badge-coral">■ stop</span>
  </div>
</div>

<div class="footer-note"><span></span><span>{{ $page }}</span></div>

---

<div class="eyebrow" style="color:var(--sky)">5 / HARNESS</div>

<h2>The harness gives agents <span style="color:var(--acid)">rules and a sandbox.</span></h2>

<div class="panel panel-sky" style="padding:.65rem .9rem;min-height:0">
  <p style="font-size:.9rem;line-height:1.35;color:var(--ink);margin:0"><b>Model + harness = agent.</b> The harness is everything around the model: its tools, its permissions and the checks on its work.</p>
</div>

<div class="terminal" style="margin-top:1rem;font-size:.8rem;line-height:1.6;padding:.9rem 1.1rem;min-height:0;display:flex;flex-direction:column;gap:.8rem">
  <div style="display:flex;justify-content:space-between;align-items:flex-start;border-left:3px solid var(--sky);padding-left:.8rem">
    <div>
      <div style="color:#f2f0e9"><span style="color:var(--sky)">⏺</span> <b>Run command?</b></div>
      <div style="color:#f2f0e9;margin-left:1.1rem">kubectl apply -f configmap-fix.yaml</div>
      <div style="color:var(--muted);margin-left:1.1rem">writes to the cluster · needs approval</div>
      <div style="margin:.35rem 0 0 1.1rem;color:var(--muted)"><span style="color:var(--sky);font-weight:700">❯ Yes</span>&nbsp;&nbsp;&nbsp;No&nbsp;&nbsp;&nbsp;Edit</div>
    </div>
    <div style="text-align:right"><span class="badge badge-sky" style="margin:0">CONTROL</span><div style="color:var(--muted);font-size:.68rem;margin-top:.35rem">scoped RBAC · own namespace</div></div>
  </div>
  <div style="display:flex;justify-content:space-between;align-items:flex-start;border-left:3px solid var(--sky);padding-left:.8rem">
    <div>
      <div class="prompt">✓ pods Running · 0 restarts</div>
      <div class="prompt">✓ health check 200 · tests green</div>
    </div>
    <div style="text-align:right"><span class="badge badge-sky" style="margin:0">PROOF</span><div style="color:var(--muted);font-size:.68rem;margin-top:.35rem">CI tests · rollout status · health checks</div></div>
  </div>
</div>

<div class="panel panel-sky" style="margin-top:1.1rem;padding:.75rem 1rem;min-height:0">
  <p style="font-size:1.1rem;color:var(--ink);margin:0">The agent writes the change. <b>The developer reviews it and verifies the outcome.</b></p>
</div>

<div class="footer-note"><span></span><span>{{ $page }}</span></div>

---

<div class="eyebrow">TAKEAWAY</div>

<div class="statement">
Start with the prompt.<br>
<span style="color:var(--acid)">Engineer the system around it.</span>
</div>

<div class="flow" style="margin-top:1.6rem;justify-content:center">
  <div class="node" style="border-color:var(--pink)">PROMPT</div><div class="arrow">→</div>
  <div class="node c-violet">CONTEXT</div><div class="arrow">→</div>
  <div class="node c-teal">SKILLS</div><div class="arrow">→</div>
  <div class="node c-coral">AGENTS</div><div class="arrow">→</div>
  <div class="node c-sky">HARNESS</div><div class="arrow">→</div>
  <div class="node">PROOF</div>
</div>

<div class="panel panel-coral" style="margin-top:2.4rem">
  <p style="font-size:1.25rem;color:var(--ink);margin:0"><b>Developers write less code directly — and review more of what agents build.</b></p>
  <p style="margin:.45rem 0 0">The work shifts toward judgment, review and verification.</p>
</div>

<div class="footer-note"><span></span><span></span><span>{{ $page }}</span></div>

---

<div class="eyebrow">RESOURCES</div>

<h2 style="margin-bottom:.4rem">Thank you!</h2>

<div class="grid grid-cols-3" style="column-gap:2rem;row-gap:.6rem;margin-top:.2rem">
  <div><p class="small" style="margin:0">SKILLS · VERCEL FIND SKILLS</p><a class="skill-link resource-url" href="https://github.com/vercel-labs/skills" target="_blank" rel="noopener noreferrer">github.com/vercel-labs/skills</a></div>
  <div><p class="small" style="margin:0">SKILLS · ANTHROPIC SKILL CREATOR</p><a class="skill-link resource-url" href="https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md" target="_blank" rel="noopener noreferrer">github.com/anthropics/skills</a></div>
  <div><p class="small" style="margin:0">CONTEXT · CLAUDE-MEM</p><a class="skill-link resource-url" href="https://github.com/thedotmack/claude-mem" target="_blank" rel="noopener noreferrer">github.com/thedotmack/claude-mem</a></div>
  <div><p class="small" style="margin:0">CONTEXT · BEADS</p><a class="skill-link resource-url" href="https://github.com/gastownhall/beads" target="_blank" rel="noopener noreferrer">github.com/gastownhall/beads</a></div>
  <div><p class="small" style="margin:0">CONTEXT · GITHUB SPEC KIT</p><a class="skill-link resource-url" href="https://github.com/github/spec-kit" target="_blank" rel="noopener noreferrer">github.com/github/spec-kit</a></div>
  <div><p class="small" style="margin:0">CONTEXT · RTK</p><a class="skill-link resource-url" href="https://github.com/rtk-ai/rtk" target="_blank" rel="noopener noreferrer">github.com/rtk-ai/rtk</a></div>
</div>

<div style="display:flex;flex-direction:column;align-items:center;margin-top:3.5rem">
  <img src="/qr-talk.svg" alt="QR code to the talk folder on GitHub: slides and links" style="width:12rem;height:12rem;display:block" />
  <p class="small" style="margin:.5rem 0 0;color:var(--ink);font-family:'IBM Plex Mono',monospace">SCAN FOR SLIDES + LINKS</p>
</div>

<div class="footer-note"><span></span><span>{{ $page }}</span></div>
