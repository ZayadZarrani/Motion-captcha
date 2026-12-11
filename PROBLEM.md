# The problem

Websites need to tell people from bots at sign-up, login, contact forms and checkout.
The tools they use today were built against scripts, not against AI agents that see
the screen and click like a person.

## What is true today (with sources)

1. **AI agents pass the common challenges.** Researchers at FIU tested reCAPTCHA v2,
   reCAPTCHA v3 and Cloudflare Turnstile against commercial solver services and eight
   LLM browser agents. Solver services reached 100% on challenge-based defenses; agents
   passed once they had an established browser profile.
   Source: Ousat et al., "Broken Gates: Re-evaluating Web Bot Defenses in the Age of
   LLM Agents", arXiv 2607.18659. https://www.alphaxiv.org/abs/2607.18659

2. **Motion-only text stops today's AI agents.** Researchers at Shanghai Jiao Tong
   University built MVCAP: text drawn as dots that move one way over dots that move
   the other way. Humans: 100% on the text level (99.6% overall). Browser-use agents on
   ten models: 13.8% to 16.8%; best computer-use agent 20.8%, on a 6-choice test
   where guessing gives 16.7%. With the moving background removed, agents rose to
   about 61-68%: the moving background is what hides the text.
   Source: Zhang et al., "Invisible in Space, Visible in Time: Motion Vision CAPTCHA
   against GUI Agents", arXiv 2609.27461, Sep 2026. https://arxiv.org/pdf/2609.27461

3. **Older moving CAPTCHAs fell to classic computer vision.** NuCaptcha (moving
   letters) was broken 77% of the time with optical flow plus a classifier. An
   "emerging images" variant resisted that attack.
   Source: Xu et al., "Security and Usability Challenges of Moving-Object CAPTCHAs",
   USENIX Security 2012. https://www.cs.unc.edu/~yix/VideoCaptcha

4. **Overlaying a few frames can reveal motion-hidden contours,** and human relay
   farms can be slowed but not fully stopped.
   Source: Gao, Mohamed, Saxena, Zhang, "Emerging Image Game CAPTCHAs for Resisting
   Automated and Human-Solver Relay Attacks", ACSAC 2015.
   https://nsaxena.engr.tamu.edu/wp-content/uploads/sites/238/2019/12/gmsz-acsac15.pdf

5. **The idea is not new.** Yahoo filed a patent in 2010 on text visible only through
   the different motion of dot patterns (US8893034). Google Patents lists it as
   "Expired - Fee Related"; that is Google's assumption, not a legal conclusion.
   https://patents.google.com/patent/US8893034

## What this project is, honestly

- A free, self-hosted, open specification of a motion CAPTCHA, so any site can run
  its own without sending its visitors to Google or Cloudflare.
- Strong today against general AI agents that look at screenshots (fact 2).
- Weak against a programmer who writes a dedicated solver (facts 3 and 4, and our
  own test in SECURITY.md). Server-side layers are part of the design for that reason.
- Not a replacement for all bot protection: it is one layer.
