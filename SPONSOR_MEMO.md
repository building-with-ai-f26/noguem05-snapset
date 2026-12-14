# Sponsor Memo: SnapSet

**From:** Marisa Nogueira · **Decision: Continue**
**Live app:** https://noguem05-snapset.onrender.com · **Product Page:** https://building-with-ai-f26.github.io/noguem05-snapset/

## The decision

I'm continuing SnapSet. At the very least, I'll keep using it myself, because it's genuinely useful at the gym. I'm already sharing it with friends and relatives to test. It may stay a pet project, and that's fine. It's also a real UX experiment for me. Getting testers during November and December (Thanksgiving, finals, the holidays) was hard. I want more time to test, collect feedback from a broader group, and refine it based on what they tell me.

## What I realistically need

**Not more "AI."** The only AI part of SnapSet is one step: photo in, machine name out. Everything else (logging sets, "last time," personal bests, REWIND history, the CSV download) is plain code I can keep building with Claude Code. The AI part already works. My evals went from 7% to 63% to 96% passing (18 real gym photos × 3 runs), with zero confidently wrong answers on GPT-6.1 Terra.

**What I do need:**
1. **More testers and more time.** I'm starting with a realistic goal: **5–10 regular users** over the next 3 months, beginning with the friends and relatives already testing it and friends from my jiu-jitsu gym. Once that group is using it steadily, I'll try to grow through online fitness forums and communities, and use what I learn there to decide whether it's worth building for a bigger audience.
2. **Photos from other gyms.** SnapSet was tuned on the 32 machines at my gym. Different brands and layouts will break it in new ways, so I need new eval photos before I trust it elsewhere.
3. **A way to hear from users.** A short in-app feedback link, plus the PostHog tracking I already have.

## Fixed costs (paid no matter how many people use it), for 3 months

| Item | Per month | 3 months |
|---|---|---|
| Claude subscription (to keep building) | ~$20 | ~$60 |
| Hosting: Render paid tier (so the app doesn't "sleep" and load slowly) | ~$7 | ~$21 |
| Database (Supabase) and analytics (PostHog), free tiers | $0 | $0 |
| Domain name (optional) | ~$1 | ~$12/year |
| **Total** | **~$28** | **~$93** |

## Variable costs (per user)

I'm pricing the model my evals say is good enough: **GPT-6.1 Terra through OpenRouter**, not DeepSeek, which only passed 63% and was confidently wrong 3 times.

- **One photo:** ≈ $0.0016 (about a sixth of a cent)
- **One workout** (~6 machines): ≈ $0.01
- **One active user per month** (3 workouts a week): ≈ $0.13
- **My 5–10 user goal:** ≈ $0.65–$1.30 per month
- **If it grew to 100 active users:** ≈ $13 per month

My whole build so far cost about $0.71 in AI calls. A $10 spending cap, server-side keys, and rate limits keep a surprise bill from happening.

## Domain expertise

I already have a strong source. My boyfriend is a **certified personal trainer, certified strength and conditioning coach, and certified athletic trainer**, and he has volunteered (willingly or not) to review SnapSet. We'll work on it together over the holiday break. He'll check that machine names and exercise info are accurate across different brands, and tell me what serious lifters actually want tracked.

## Stakeholder help

A big chain like Planet Fitness isn't realistic, since decisions there go through corporate. Two better places to start:
1. **My jiu-jitsu community.** My friends there are fitness enthusiasts, so I'll ask them to try SnapSet and give me feedback.
2. **A local, independent gym.** An owner who makes their own decisions might put a QR code on the machines ("Snap this machine to log your sets") and offer SnapSet as a member perk. Help getting an introduction to a local gym owner would be the most useful support.
