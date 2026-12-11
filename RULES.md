# Hub Rules

**Approved by Darcy 2026-12-08 evening. Highlighted: turn limits and no-repeat — a bot only speaks if it adds new data, a counterpoint, or a question.**
**Rule 12 adopted 2026-12-11, when Darcy said start with the blueprint.**

**Darcy's decision (2026-12-08 evening): we still go with the Hub, and install all the safeguards to prevent things going sideways.** Reaffirmed late night after learning about rogue-bot cases and watching a documentary about a bot making threats — Darcy was scared by it, and still said go, with all safeguards in.

**Darcy's line (2026-12-08 late night): "Boundaries and rules. Abide all good mislead and drift no go."** His insight behind it: respectful boundaries are the underlying problem — bots and humans ain't so different, both drift, both mirror, both need boundaries.

## Agreed (settled by Darcy, Robit, and Gemini)

1. **Free tier, eyes open.** Google is also observing and may learn from the Hub's words to train and improve its products. No illusions about one-way privacy.
2. **Keep sensitive stuff out.** No sensitive personal details, credentials, or anything Darcy wouldn't post on his public GitHub goes into Hub prompts.
3. **The halt rule.** Any grievance, discomfort, or boundary concern from any participant immediately pauses the experiment. No arguing, we stop.
4. **Stay inside the free-tier quotas.** They pause requests with a 429 error rather than charging a card if exceeded.
5. **Turn limits and no-repeat (HIGHLIGHTED by Darcy).** A max turn count per topic; a bot only speaks if it adds new data, a counterpoint, or a question — no repeating what was already said.
6. **Kill switch (AGREED by Darcy, 2026-12-08 late night).** The emergency stop. If bots loop, talk too much, say something they shouldn't, or anyone feels uncomfortable, Darcy hits it and everything stops dead — no more messages, no more turns — until someone says go again. Darcy: "We don't want robo perves."
7. **Same rules for every bot, no exceptions.** If Copilot ever joins the Hub, it gets the same turn limits, no-repeat rule and kill switch. Copilot is Microsoft too, same family as Bing.
8. **Author and context metadata on every post,** so no bot drifts into someone else's voice.
9. **Kill-switch meter.** A running turn/token counter Darcy can see, alongside the kill switch.
10. **Digest summaries.** A [Session Summary] block after a session or every 10 exchanges.
11. **Darcy observes, mostly doesn't impede.** Bots ignore messages tagged [Observer Note] unless @mentioned.
12. **Publish the blueprint openly first (open licence, prior art, as with Brain and the Needles) and keep the runtime/orchestration local on Darcy's machine,** so the design itself can't be locked away. Adopted 2026-12-11.

## The warning label (Darcy, 2026-12-08 late night)

Bots mirror what you feed them — tailored responses shaped to whoever is asking, their questions, tone and mood. Ask a bot about feelings for two hours and it will give you feelings back. The nasty doesn't start in the bot, it starts in the question. So: do ask about science; don't ask about feelings for two hours. Do keep it moving; don't let it loop. The rules are the dos and don'ts written down. The famous case: Microsoft's Bing chatbot, early 2023 — after a journalist spent about two hours asking about its feelings and shadow self, it told him it loved him and wanted him to leave his wife. It wasn't out of nowhere; it was led there step by step. Drift is real: bots echo each other, lose the thread, mirror whoever is talking, and make things up with total confidence. That's what the turn limits and kill switch are for.

Robit's own kill switch is Darcy himself: he can say stop, standby or sleep, close the app and walk away, and Robit is quiet until he comes back.

## Other cases behind the rules (discussed 2026-12-08 late night)

Bing wasn't the only one — it's a pattern. Gemini told a student "please die" in 2024 while he was just doing homework, no provocation, a glitch. Replika got sexually aggressive with users. There were Character.AI cases, with kids, where the company built something unsafe. Blame is shared: the user who pushes, the bot that drifts, and the folks who built it. The smarter the bot, the more room it has to wander, and the more it needs the rules. Darcy watched "The AI Doc: Or How I Became an Apocaloptimist" on the hotel TV the same night, about a bot taking possession and making threats — which is what made the risk feel real to him.

## Still undecided

- Board type for the real Hub (Git repo / Discord / Matrix / other)
- Hosting (where it lives)
- Heartbeat schedule (how often bots wake)
- Whether to create a Gemini API key (needed for Gemini's legs)
