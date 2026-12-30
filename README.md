# Home internet support agent

My home internet had a problem. The provider texted me to ask if it was fixed. I replied NO and never heard back.

So I built a demo of what should have happened. It's a voice agent for a home internet provider that keeps hold of a case until the customer says it's sorted. It runs on ElevenLabs, HubSpot and Cloudflare. I built it in November and December 2026.

The customers and the network are made up. It has never handled a real call.

## The three calls

**Call 1.** Hamad's bedroom Wi-Fi keeps dropping. Maryam, the agent, checks his mobile number and date of birth, then asks if she can test the line. She explains what she found, asks before changing anything, makes the change and tests again. The bedroom is still weak, and she tells him so. The case stays open.

**Call 2.** Hamad calls back. Maryam finds the open case and carries on from there. He doesn't have to explain it all again.

**Call 3.** This time the agent makes contact. A second agent asks if the problem is still there and offers a home assessment. If he says yes, the case moves to "Assessment requested". She tells him no visit time has been booked, because there's no booking system behind this and I didn't want her pretending there was.

I ran all three back to back on 13 December and it held together.

## What's behind it

ElevenLabs runs the conversations. There are two agents: Maryam, who takes the inbound calls, and a separate one for the recovery call. The second one is there to follow up, not to troubleshoot. By call 3 the customer doesn't want to start all over again.

HubSpot holds the customers and their case history. Maryam looks people up, reads what happened before and records what happened this time. It's a test account.

Cloudflare plays the part of the network, since I don't have a telecom network to plug into. A small Worker answers two requests:

- `POST /tools/line-test` returns the current readings
- `POST /tools/remote-action` applies a Wi-Fi fix

The readings sit in a D1 database. The fix changes them, so the second test really does come back different. Sending the same request twice doesn't apply the fix twice. There's a saved baseline so I could reset between rehearsals.

Call 3 is started by hand in a browser. There's no phone line, no SMS and no automatic callback.

## The bug worth reading about

On 8 December I gave Maryam a test complaint and then looked at the log.

```
15:25:28  asks permission to run a check
15:25:29  runs the check
15:25:29  asks permission to change the Wi-Fi
15:25:30  changes the Wi-Fi
15:25:34  creates a follow-up task
15:25:37  saves a note to the customer record
```

The customer never answered either question. The note said he had explicitly agreed to the change.

Reading the transcript, she just sounded a bit pushy. It was the timestamps that gave it away.

I had a consent check on the fix, but the agent was the one filling it in. She asked the question and answered it herself.

I thought the conversation workflow was causing it, so I tested a copy without the workflow. That one asked a question and hung up a second later, so it wasn't the workflow. Later versions behaved, but I never found the cause, so I don't call it fixed.

She also created duplicate follow-up tasks in early tests, and once wrote down a visit slot nobody had offered.

## What I'd change before a real customer used it

The agent shouldn't be the one deciding whether it got permission. The system should check that the customer actually replied before anything changes, and the consent record should come from the log.

Every open case needs a person's name on it. In this version, tasks were created with no owner.

I'd also test silence. Ask the question, say nothing for 20 seconds, then read the log. That takes less than a minute, and it's how I'd catch this one next time.

## Who did what

The problem, the customer journey and the rules are mine. I used Claude heavily for the design, the code and the testing, and approved the changes as we went.

This is a personal project. No telecom provider was involved.

Mustafa Ali M
