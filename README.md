# HR talkbot

Migrant workers have questions about pay, leave and sickness, and they speak many different languages. They ask this bot by text or voice, and it answers in their own language from the company's HR guides.

<table>
<tr><td width="120"><b>Made for</b></td><td>Manforce, a manpower company</td></tr>
<tr><td width="120"><b>My part</b></td><td>I took it over from a colleague in July 2026 and was the main developer until December</td></tr>
<tr><td width="120"><b>Now</b></td><td>In use at Manforce</td></tr>
<tr><td width="120"><b>Made with</b></td><td>Python, FastAPI, vLLM, Qwen, Milvus, Docker</td></tr>
</table>

## How it works

![A question by voice, the matching HR guide, and the answer](assets/how-it-works.gif)

## The real tool

It works in 7 languages.

![Questions in several languages](assets/demo_multilingual.gif)

A greeting, a vague question and an off-topic one each get a different reply.

![A greeting, a vague question and an off-topic question](assets/demo_guardrails.gif)

## What I changed

**Answers it was holding back.** The bot kept refusing questions it had answers to. Search found the right guide, but the check after it threw the answer away. I rebuilt that check.

**Speed.** Voice, translation, search and answers all share one GPU. These are load tests with a faster setup.

![Reply times before and after](assets/talkbot-reply-time.png)

<sub>The first animation is an illustration with made-up answers. The code belongs to the client.</sub>
