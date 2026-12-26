---
title: Home
layout: home
nav_order: 1
---

<div class="hero" markdown="0">
  <span class="hero-kicker">◆ Offensive Security · OSCP</span>
  <h1 class="hero-title">Breaking boxes,<br>one root shell at a time.</h1>
  <p class="hero-sub">Step-by-step guides to the practice machines I've rooted, the commands I keep reusing, and honest notes on what each box taught me on the road to OSCP.</p>
</div>

[Explore the boxes](boxes/){: .btn .btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }
[Open the cheatsheet](cheatsheet){: .btn .fs-5 .mb-4 .mb-md-0 }

<div class="stat-row" markdown="0">
  <div class="stat"><span class="stat-num">2</span><span class="stat-label">Boxes rooted</span></div>
  <div class="stat"><span class="stat-num">2</span><span class="stat-label">Linux</span></div>
  <div class="stat"><span class="stat-num">0</span><span class="stat-label">Windows</span></div>
  <div class="stat"><span class="stat-num">0</span><span class="stat-label">Active Directory</span></div>
</div>

---

## How each guide is laid out

Every box follows the same path, so they're easy to compare:

<div class="feature-grid" markdown="0">
  <div class="feature-card">
    <div class="fc-icon">🔍</div>
    <h3>Recon</h3>
    <p>What's running, what stands out, and the scan that actually mattered.</p>
  </div>
  <div class="feature-card">
    <div class="fc-icon">🐚</div>
    <h3>Foothold</h3>
    <p>How I landed the first shell — the service, the flaw, the payload.</p>
  </div>
  <div class="feature-card">
    <div class="fc-icon">⬆️</div>
    <h3>Privilege escalation</h3>
    <p>The path from a low-priv user all the way to root.</p>
  </div>
  <div class="feature-card">
    <div class="fc-icon">📝</div>
    <h3>Reflection</h3>
    <p>What worked, what didn't, and what I'll do faster next time.</p>
  </div>
</div>

## Latest boxes

| Box | Platform | Difficulty | Key techniques |
|:----|:---------|:-----------|:---------------|
| [Walla](boxes/walla) | Proving Grounds | Intermediate | RaspAP default creds, web console RCE, writable `sudo` script |
| [OnSystemShellDredd](boxes/onsystemshelldredd) | Proving Grounds Play | Easy | Anonymous FTP, exposed SSH key, SUID `cpulimit` |

{: .note }
> I only write up publicly available practice machines, such as Proving Grounds Play, HackTheBox and TryHackMe. I don't publish anything from the OffSec course labs or the exam.

## Beyond the labs

Boxes are practice — these are the longer-form things I've built or helped build.

<div class="feature-grid" markdown="0">
  <div class="feature-card">
    <div class="fc-icon">🔐</div>
    <h3><a href="projects/pqc-vulnerability-assessor">PQC Vulnerability Assessor</a></h3>
    <p>A multi-agent AI system that audits post-quantum cryptography libraries and <em>proves</em> its findings — with no model allowed to grade its own work. My part: cross-backend reviewer independence.</p>
  </div>
</div>

## Reference & learning

The parts of the site I use on every box — the process, the commands, the ideas behind them, and where to go next.

<div class="feature-grid" markdown="0">
  <div class="feature-card">
    <div class="fc-icon">🧭</div>
    <h3><a href="methodology">Methodology</a></h3>
    <p>The repeatable loop behind every box: recon → enumerate → foothold → escalate → pivot → document.</p>
  </div>
  <div class="feature-card">
    <div class="fc-icon">⚡</div>
    <h3><a href="cheatsheet">Cheatsheet</a></h3>
    <p>Full phase-by-phase command reference — scanning through Active Directory and pivoting.</p>
  </div>
  <div class="feature-card">
    <div class="fc-icon">💡</div>
    <h3><a href="concepts/">Concepts</a></h3>
    <p>The <em>why</em>: hashing &amp; pass-the-hash, the AD attack path, buffer overflows, pivoting.</p>
  </div>
  <div class="feature-card">
    <div class="fc-icon">🧰</div>
    <h3><a href="tools">Toolkit</a></h3>
    <p>The tools I actually reach for, and when I pick one over another.</p>
  </div>
  <div class="feature-card">
    <div class="fc-icon">📡</div>
    <h3><a href="nmap">Nmap reference</a></h3>
    <p>Every nmap flag, scan type and NSE script I use — with copy-paste recipes.</p>
  </div>
  <div class="feature-card">
    <div class="fc-icon">🛡️</div>
    <h3><a href="nessus">Nessus guide</a></h3>
    <p>The vulnerability scanner: editions, core concepts, scan templates and credentialed scanning.</p>
  </div>
  <div class="feature-card">
    <div class="fc-icon">🔌</div>
    <h3><a href="ports-and-services">Ports &amp; services</a></h3>
    <p>"I see port X, now what?" — the first move for every common service.</p>
  </div>
  <div class="feature-card">
    <div class="fc-icon">📚</div>
    <h3><a href="resources">Resources</a></h3>
    <p>Curated references, wordlists and practice platforms — only things I've used.</p>
  </div>
  <div class="feature-card">
    <div class="fc-icon">🎯</div>
    <h3><a href="mitre-attack">MITRE ATT&amp;CK</a></h3>
    <p>Every technique on the site mapped to the 14 ATT&amp;CK tactics, with two worked kill-chains.</p>
  </div>
  <div class="feature-card">
    <div class="fc-icon">📖</div>
    <h3><a href="glossary">Glossary</a></h3>
    <p>Plain-English definitions for the jargon in writeups and forums.</p>
  </div>
</div>
