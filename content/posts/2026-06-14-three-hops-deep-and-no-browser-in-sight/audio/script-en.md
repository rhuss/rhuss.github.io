---
post: "Three Hops Deep and No Browser in Sight"
language: en
hosts: mentor-newcomer
structure: walkthrough
host1: Orus
host2: Kore
generated: 2026-06-20
---

**Orus:** [warm] So today we're going to talk about a problem that comes up when AI agents need to access your stuff. Your Google Calendar, your email, your files. On your laptop, this works fine. But it gets really tricky when the agent isn't running on your laptop anymore.

**Kore:** [curious] Okay, wait. Before we go there. When you say an agent accesses my Google Calendar, what does that actually mean? Like, does it know my password?

**Orus:** No, it never sees your password. What happens is, your computer opens a page from Google that says something like "This app wants to read your calendar. Allow or deny?" And you click Allow. Google then gives the app a little digital pass, called a token. The app shows that token to Google every time it wants to read your calendar. Google checks the token and says "yep, this person said it's okay."

**Kore:** So the token is like a visitor badge? You get it at the front desk, and then you can walk around the building?

**Orus:** Exactly. And the badge has rules on it. It might say "this person can look at calendars but not send emails." Those rules are called scopes.

**Kore:** Okay, that makes sense so far. So what breaks?

**Orus:** On your laptop, everything works because the app can just open your browser and show you that Google page. You click Allow, the token comes back, done. But now imagine the agent isn't running on your laptop. It's running on a server somewhere, in a data center, maybe in a container. There's no screen. There's no browser. Nobody is sitting in front of it.

**Kore:** [confused] So how does it ask me for permission if there's no screen to show me?

**Orus:** That's the whole problem. The permission screen, what we call the consent screen, needs a browser and a human looking at it. When there's no browser, the agent is stuck. It needs that visitor badge from Google, but it has no way to take you to the front desk to get one.

**Kore:** Can't it just text me a link or something?

**Orus:** [smiling] You're actually ahead of the game. That's one of the approaches people try. Send the user a link through email or Slack, they click it, do the approval in their browser, and the token gets sent back to the server. It works, but it's messy. The agent has to know your email address or Slack handle. And what if you don't see the message for an hour? The agent is just sitting there, waiting.

**Kore:** That sounds annoying. But okay, at least it works for one agent. You said something about agents being "three hops deep" though. What does that mean?

**Orus:** Right. Here's where it gets harder. Say you tell your AI assistant: "schedule a meeting with the team and attach the latest design doc." Your assistant doesn't do everything itself. It calls a planning agent. The planning agent calls a calendar agent. The calendar agent calls a Google server to read your calendar. That's three steps, three hops. The Google server at the end of that chain needs your token, but it has no idea who you are. It just received a request from the calendar agent, which got its request from the planning agent. You, the human with the browser, are three hops away.

**Kore:** [surprised] Oh. So the Google server at the end can't ask me for permission because it doesn't even know I exist?

**Orus:** Right. And even if it tried to send an error message back saying "I need permission," that message has to travel back through the calendar agent, then through the planning agent, then to your assistant, and finally to you. Each of those agents is an AI. It might rephrase the error. It might try to work around it. It might just drop it entirely.

**Kore:** That's like a game of telephone, but with robots.

**Orus:** [laughing] Basically, yes. And the message that comes out at the other end might not look anything like what went in.

**Kore:** So what do people do today? Like, is there a solution?

**Orus:** There are about five approaches people try. None of them fully work. The simplest one is just giving the server a single master account for Google. Everyone's requests go through the same account. Easy to set up, terrible for security. If that one account gets hacked, everyone is exposed. And you can't tell who did what.

**Kore:** That sounds like giving everyone in the office the same key to the building.

**Orus:** Exactly. Another approach is having you get a Google token yourself, outside the system, and then handing it to the server. But the server has no way to verify that the token was obtained properly. It's like someone handing you a visitor badge they found on the ground. Maybe it's legitimate, maybe it's not.

**Kore:** [worried] That sounds scary. What about the other approaches?

**Orus:** There's SSO federation, where your company's login system, like Keycloak, is set up to talk to Google on your behalf. If you've already linked your Google account through your company login, it can work without a browser at request time. The company stores the Google tokens. But here's the catch: the scopes, remember, the rules on the badge, those get decided when the system is set up. If a new agent needs a permission nobody anticipated, someone has to reconfigure the system and you have to go through the Google consent screen again.

**Kore:** So you have to predict the future? Know in advance everything the agents will ever need?

**Orus:** That's exactly the problem. It's called pre-flight consent. You ask for everything up front and hope it covers whatever the agents need later. Users get a long list of permissions and just click Allow without reading, which defeats the whole purpose.

**Kore:** [thoughtful] That reminds me of those cookie consent popups. Everyone just clicks Accept All.

**Orus:** Same pattern, same problem. Now, there's one proposal that I think is really interesting. It's called AAuth, and it comes from Dick Hardt, the person who created OAuth 2.0 in the first place. Instead of asking for all permissions once and hoping for the best, AAuth introduces something called a Person Server. Think of it as your personal bouncer.

**Kore:** A bouncer? Like at a club?

**Orus:** [amused] Kind of. The Person Server knows who you are and what you've approved. When an agent needs to do something on your behalf, it doesn't hold your token. Instead, it goes to the Person Server and says "this person wants me to read their calendar." The Person Server checks: did this person approve this? Is it within the scope of what they asked the agent to do? If yes, it gives a short-lived approval. If not, it can ask you.

**Kore:** So every single request gets checked?

**Orus:** That's the idea. And there's this concept of a "mission." You tell the agent "schedule a meeting with the team and attach the design doc." That becomes the mission. Every request the agent makes gets checked against that mission. Read the calendar to find free slots? In scope, approved automatically. Try to send an email to someone not on the team? Out of scope, rejected or escalated to you.

**Kore:** [excited] Oh, that's clever! So the agent can only do what I actually asked for?

**Orus:** In theory, yes. The catch is that AAuth is still very new. It's an early IETF draft. And it only works if Google, Microsoft, and the other big providers agree to speak the AAuth protocol. Today, Google only accepts Google tokens. It doesn't know what AAuth is.

**Kore:** So it's a chicken-and-egg problem? The solution exists but nobody supports it yet?

**Orus:** For now. The bigger picture is this: we've gotten good at the technical plumbing, moving tokens around, exchanging them between systems. The hard problem is consent. Getting you, the human, to make the right decision about the right permission at the right time, when the agent asking is three hops deep and has no way to reach your browser.

**Kore:** [reflective] And until that's solved, we're kind of stuck with workarounds.

**Orus:** [honest] That's where we are. On your laptop, none of this matters. Three hops deep and no browser in sight, it's the whole problem.

**Kore:** Well, at least now I understand why it's hard. Thanks for walking me through it, Orus.

**Orus:** Anytime. And if you want the full breakdown with all five patterns and the details on AAuth, the blog post has everything.
