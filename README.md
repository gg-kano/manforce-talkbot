# HR talkbot

## What is it?

Migrant workers have questions about pay, leave and sickness, and they speak many different languages.

They ask this bot by text or voice, and it answers in their own language from the company's HR guides. It works in 7 languages and is in use at Manforce, a manpower company.

## What I built

I took the bot over in July 2026 and was the main developer until December. The picture shows the steps in order. The blue ones are the parts I built or changed.

![Nine steps, from a worker's question to a reply in the same language](assets/overview.png)

| Part | What I did |
|:--|:--|
| **Understanding the question** | Replaced two translation models with one better one, and made short follow-up questions work |
| **Finding the right guide** | Rebuilt the check that decides if a guide really matches the question, and moved the search to a better model |
| **Replying** | Gave greetings, unclear questions and off-topic questions their own replies |
| **Making it faster** | Moved the answers to a smaller model that can serve many people at once |

This is the real tool, answering in several languages:

![Questions in several languages](assets/demo_multilingual.gif)

## Understanding the question

People write short messages, and make spelling mistakes.

<table>
<tr><td width="120"><b>What I did</b></td><td>Chose and tested the new translator, and built the step that completes a follow-up question.</td></tr>
<tr><td width="120"><b>Made with</b></td><td>Qwen, llama.cpp, Python</td></tr>
<tr><td width="120"><b>Result</b></td><td>Correct translations, 30 real messages: 9 before, <b>20</b> after<br>Follow-up questions completed correctly: 9 of 16 before, <b>13 of 16</b> after</td></tr>
</table>

### How I did it

**1. Translate.** A voice message is turned into text first. The text is then translated into English, because the guides are searched in English.

<p><img src="assets/ask.gif" width="720" alt="A voice message becomes text, and the text is translated into English"></p>

**2. Complete the question.** "And if I am sick?" means nothing alone. The bot looks at the last 10 turns of the chat and writes the full question before it searches.

<p><img src="assets/follow-up.gif" width="720" alt="A short follow-up becomes a complete question"></p>

## Finding the right guide

The bot was often refusing questions that its guides could answer.

<table>
<tr><td width="120"><b>What I did</b></td><td>Found the cause and rebuilt the check. The search was already finding the right guide, but the check after it threw the answer away. I also moved the search to a better model.</td></tr>
<tr><td width="120"><b>Made with</b></td><td>Qwen3 Embedding, Milvus</td></tr>
<tr><td width="120"><b>Result</b></td><td>In tests, work questions get an answer, and off-topic ones are turned away</td></tr>
</table>

### How I did it

Each question is turned into numbers that stand for its meaning, and compared with the questions in the guides. Five ways to judge a match were tested. Only one could tell work questions from the rest: how far away the closest guide is. The bot now answers only when that distance is small enough.

<p><img src="assets/find-guide.gif" width="720" alt="The closest guide is found, and the reply is written from it"></p>

## Replying

"Hi" should not get "I cannot answer that".

<table>
<tr><td width="120"><b>What I did</b></td><td>Built separate replies for greetings, rude messages, unclear questions and off-topic questions.</td></tr>
<tr><td width="120"><b>Made with</b></td><td>Qwen, FastAPI</td></tr>
<tr><td width="120"><b>Result</b></td><td>Each kind of message gets a reply that fits</td></tr>
</table>

### How I did it

**1. Say so when there is no answer.** If no guide is close enough, the bot does not make one up.

<p><img src="assets/no-guess.gif" width="720" alt="An off-topic question gets a polite reply"></p>

**2. Choose the right kind of reply.** The model first decides what kind of message it is, and then the matching reply is sent. This is the real tool:

<p><img src="assets/demo_guardrails.gif" width="720" alt="A greeting, a vague question and an off-topic question in the real tool"></p>

## Making it faster

Voice, translation, search and answers all share one GPU, so everyone waited when many people asked at once.

<table>
<tr><td width="120"><b>What I did</b></td><td>Moved the answers to a smaller model on a faster engine, and measured it with many users at the same time.</td></tr>
<tr><td width="120"><b>Made with</b></td><td>Qwen 4B, vLLM, Docker</td></tr>
<tr><td width="120"><b>Result</b></td><td>Load tests with 50 users, typical text reply: 26.0 s before, <b>0.6 s</b> after<br>90% of text replies: within 50.9 s before, <b>1.4 s</b> after<br>Typical voice reply, 25 voice users: 29 s before, <b>8 s</b> after</td></tr>
</table>

### How I did it

The smaller 4B model did as well as the 9B one or better in our tests, and leaves room on the GPU for speech. vLLM answers many people together instead of one after another. This setup is in load tests.

<p><img src="assets/talkbot-reply-time.png" width="720" alt="Reply times before and after"></p>

## How it runs

![The app sends a question to the chat service, which calls four models on one GPU and searches the HR guides](assets/how-it-runs.png)

<sub>The animations are illustrations with made-up answers. The faster setup and the new translator are in load tests. The code belongs to the client.</sub>
