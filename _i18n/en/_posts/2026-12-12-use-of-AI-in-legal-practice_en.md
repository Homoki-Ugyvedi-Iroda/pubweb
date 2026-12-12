---
layout: post
title:  "Using AI tools in legal practice: benefits and pitfalls"
date:   2026-12-12 08:00:00 +0200
author: Dr. Péter Homoki
image: 20261210_AI_in_legal_practice_control.jpg
tags: 
  - ERA
  - AI in legal practice
  - large language models
  - agentic frameworks
  - verification
  - legal technology
---

On 10 December 2026 I spoke at the webinar "[Fundamental Rights and EU Charter-Related Digital Tools](https://www.era.int/event/fundamental-rights-and-eu-charter-related-digital-tools-2/)" of ERA, the Academy of European Law. I was invited to speak about the use of AI tools in legal practice, and I was glad to accept: it was a good occasion to rethink, from a slightly new angle, how one can say something useful about keeping control over AI tools in a relatively short time. This post is a short transcript of the talk. The original slides are available [here](/assets/files/20261210_Homoki_Peter_Use_of_AI_in_legal_practice.pdf).

## "Don't exchange control for comfort!"

Let's start with some simple answers: the marvellous increase in the capability of large language models (LLMs) provides versatile, real benefits in many areas. They can help us produce better work, by enabling us to be more precise, more comprehensive, faster or cheaper, whether in research, analysis, drafting or responding to clients' needs.

They can also make learning faster by streamlining convoluted study materials and doing some of the critical review for us, so that we reach sooner the point where we "only" have to memorise knowledge we can trust.

They can help with illustrations, with creating memory cards, and with many tiny, time-wasting activities that have nothing to do with our legal knowledge, like adapting a text to specific formatting or tackling the everyday IT challenges we face.

So these versatile tools can help us in many areas. But the pitfalls are just as serious. We can lose control over a particular legal activity (the research, the draft, the client relationship), even over our whole practice and our good reputation. Worse still, there is no single solution to these difficulties. We are not using one specific set of AI tools, but many different tools of very different origin, function and pedigree. We cannot measure *control* uniformly, and no third party can ensure control for us.

Retaining control depends primarily on how well we understand what the tool is doing:

- what we can expect from it,
- when the tool is working reliably, doing what we want it to do, and how we can spot a malfunction,
- what the limits of the tool are.

To retain control, we have to know our tools as well as we can. Let's do a high-level overview of the AI-based toolsets available today.

## LLMs, agents, harnesses and agentic frameworks

The LLM is an auto-regressive neural network using the Transformer architecture. This is the "magical part": by generating text from an input and its own earlier output, it can make accurate decisions over a long period, which simulates human intelligence very convincingly.

The loop carries out the decisions of the LLM, but it is the LLM that decides whether it needs another tool call to answer the original request, or whether it can now give the final answer.

Together, the LLM, the loop and the tools the LLM calls make up the *agentic framework*. In this sense, the "harness" is every part of the agentic framework that serves the LLM. Its main job is to provide all the programmatic background the LLM needs to work precisely. The harness is the traditional, software-based helper of the LLM, and the agentic framework is the union of the two: the LLM and its harness. (Many people use "harness" and "agentic framework" as synonyms.)

![LLMs, agents, harnesses and agentic frameworks](/assets/images/original/20261210_AI_legal_dia03.png){:class="img-responsive slide"}

## How do LLMs help AI tools?

### Existing tools with LLM functionality

As lawyers use many tools, we should start by distinguishing them by a very visible characteristic: what was the original purpose of the tool? Does it (1) use an LLM to improve a pre-existing functionality, or (2) is its main job to help us use LLMs as effectively as possible?

In many tools, the LLM is just an addition that improves existing functions. The publisher may not even make it visible whether the tool uses an LLM or not. LLMs can make the existing functionality faster, or make legal research more thorough by helping with synonyms, ranking, filtering or writing summaries. They can help a case management tool create a chronology from the documents, extract data from case files, draft a new submission, and so on.

The problem is how these diverse tools connect with each other and with the data a practitioner is using. Every tool publisher wants to eat the other publishers' lunch, and they will not help each other with integrations. But that should not be the practitioner's concern. We need the most comprehensive tool: one that can access all possible context if we want it to, such as emails, specific files, timesheets, matter information and billing data. The more versatile LLMs become, the more sense it makes to be able to give an LLM all the relevant context. This should be done securely and reliably, by our own choice, and for the particular task at hand. It should not be our human time that does the integration, by copy-pasting information from one tool to another.

![Existing tools with LLM functionality: integration and context](/assets/images/original/20261210_AI_legal_dia04.png){:class="img-responsive slide"}

### AI as a layer across all work

Recently, AI has become much more than an add-on for specific tools. It is becoming a capability that has to be infused into every work process, because so many work processes benefit from reliable, trustworthy LLMs. And how AI has to be integrated, how LLMs have to be supported, differs greatly from one work process to another.

From the 1950s on, computers needed operating systems to flourish: to support the efficient but secure use and sharing of resources, virtual memory, logging, permissions, common functions and subroutines. We are now in a similar situation with LLMs and agents: the industry is trying to work out the same efficient but secure use of LLMs.

And many players compete for their tool to become *the starting point* for all the tools used for a given purpose, type of work or even a whole profession.

![AI as a layer across all work](/assets/images/original/20261210_AI_legal_dia05.png){:class="img-responsive slide"}

### Agentic frameworks for developers, knowledge workers and operating system users

Some agentic frameworks, like Claude Code, OpenAI Codex or Google Antigravity, were developed with technically savvy users, such as programmers, in mind. But even lawyers use these versatile tools, especially if they want to develop, adjust or improve some of their own tools, or run into technical problems on their own. (A side note, but an important one: the commercial terms of these services can restrict what we may build with them. Anthropic's [commercial terms](https://www.anthropic.com/legal/commercial-terms), for example, prohibit using the services "to build a competing product or service" (section D.4). It remains to be seen what competition law will say about such restrictions as these frameworks are used ever more universally.)

Other agentic frameworks focus on different users, such as knowledge workers or everyday users. These frameworks expose fewer technical details to less technically minded people, so that they can focus on the layers they usually work with: information and knowledge, drafting and research. Examples are Claude (the non-Code one) or ChatGPT. The trade-off is that you cannot control the actual technical process you are running. You will not necessarily see the details: it is the framework that decides whether subagents run, what the actual prompts of those agents are, what counts as a failure and so on.

At the same time, publishers of operating systems also want to take over this new layer between the models and the users, and extend their current reach. They offer new functionalities, like Copilot as all-encompassing help for office work, or advanced built-in functions in the operating system, like semantic search or transcription of screen content.

![Agentic frameworks by audience](/assets/images/original/20261210_AI_legal_dia06.png){:class="img-responsive slide"}

### Agentic frameworks for the legal profession and for fully local use

There are even agentic frameworks specialised for the legal profession, like Harvey or Legora. They try to offer the tools lawyers specifically need, like review tables, Word add-ins and access to legal databases.

The question is: can they offer a good bargain for lawyers? Can they withstand the attack from frontier model providers, operating system publishers, legal database publishers and publishers of practice management software?

And some lawyers will need generic tools that ensure that no data ever leaves their fully controlled, local environment. Most of the popular agentic frameworks listed so far do not work that way, so a lawyer may need yet another agentic framework, where all the tools called by the framework, and all the data, remain local, accepting the loss in performance or efficiency. (On this, see also the [CCBE Technical Guide on the use of AI tools and models by lawyers](https://www.ccbe.eu/fileadmin/speciality_distribution/public/documents/IT_LAW/ITL_Guides_recommendations/EN_ITL_20260327_CCBE-technical-guide-on-the-use-of-AI-tools-and-models-by-lawyers.pdf).)

![Legal-specific and fully local frameworks](/assets/images/original/20261210_AI_legal_dia07.png){:class="img-responsive slide"}

## Why transparency is bad for tool publishers, and its absence even worse for lawyers

Before going into the details, let's return to the lack of transparency of commercial tools. As I said, we should never knowingly trade control for comfort, and what we cannot see, we cannot understand or control. If we see only the end result, we have no way of knowing what steps were taken to reach it, and where the weak spots were. For most tools, only the tool's creator can give us the details. But providing more details is also a competitive handicap: the more details they provide, the easier it is for someone else to replicate what makes their tool useful. Marketing also works less well if it turns out that the promised improvement is just, say, 1% on a given benchmark, rather than an "amazing leap in performance".

Because of this, very serious questions go unanswered, and we are expected to trust the results based only on the publisher's brand name. What was the actual process the LLM followed to reach its conclusion? Are these steps typical for the given task in that jurisdiction? While generating the results, did it come close to any technical limit, e.g. in size or in the number of turns in the dialogue with the LLM, or did it have to work from missing data? What sources were used? The brand name of these products or their publishers is not in itself evidence: it does not carry the same weight as the name of a renowned scholar or a long-established legal publisher.

![Lack of transparency](/assets/images/original/20261210_AI_legal_dia08.png){:class="img-responsive slide"}

## Example: "memory limits", that is, the context window

Let me give one example of such a limit, because we will need it later. An LLM can only work with a limited amount of text at once: its *context window*, measured in tokens. A token is a fragment of a word. Everything counts against this limit: our question, the documents we give it, the model's hidden reasoning and its answer.

Frontier models offer 200,000 to one million tokens; models running locally on our own machines often only 32,000 to 64,000. But this is not only a hard ceiling: quality starts to decline well before the window is full. This is called "context rot". Language matters too: the same text in Hungarian takes roughly twice as many tokens as in English.

When a task does not fit into the context window, the tool rarely tells us. Instead, it silently skips sources, or works only from a summary instead of reading the whole text. So we have to know these limits for every tool we use.

![Example: context window length](/assets/images/original/20261210_AI_legal_dia09.png){:class="img-responsive slide"}

## Deterministic and stochastic components

As we have seen, an agentic framework consists of both deterministic and stochastic components. We can rely on the output of deterministic tools just as we have relied on computer software, legal databases and citation indexes for 40 years. We don't have to understand the technical details of how the results came about, because the way they work is *predictable*. But we have to be more prudent with stochastic components, such as the output of LLMs, the text they generate. They are a different kind of "machine": in many respects their reliability resembles that of human-written text, yet they differ greatly from humans:

1. We have learned to trust that other humans will not change very fast, so it often makes sense to invest time in another person: we both benefit from the time spent. The more time we invest in someone, the more we can trust their work. That is not true for LLMs. Model providers can change the models, and a model can change its output considerably because of seemingly trivial differences in the input.
2. LLMs fail differently from humans. Erroneous results from both can look convincing, but their typical failures are different, and so are the ways to detect them.

We also have to be aware that the line between deterministic and stochastic is relative and flexible. The reliability of the output depends on the complexity of the task, the way the tool works, and problems inherent in how we phrase our question or prepare the input. For example, if we search for all the case law citing a specific statute and get only 20 results, we can trust the result if we can then read each hit one by one (provided we believe the search really found every relevant case). But if we receive 200 results, the computer ranks them for us, and we had better understand how the ranking works.

![Deterministic and stochastic components](/assets/images/original/20261210_AI_legal_dia10.png){:class="img-responsive slide"}

## A verification plan

The verification effort has to be proportional to the risks, not to the time invested. In high-risk cases, we have to accept that LLM-assisted generation with effective human verification may take more time than generation by an experienced human, especially for new types of task where we do not yet have enough experience with LLM-led results.

We need a detailed plan of execution and verification in advance. If we have never done this before, we have to spend more time the first time on research, design and analysis of the workflow than a human would spend on doing the task the "usual way". We also need to make sure the LLM produces not only its output, but also more insight into its reasoning, assumptions and sources. This can be part of the output, or a separate log created by the tool that invokes the LLM. It is important that we can verify at least the sources and the business logic behind the output. So far, lawyers and in-house counsel have not needed a detailed risk or hazard analysis before starting their work, nothing like the HACCP plans we currently see mainly in food safety. But we may need that in the future. We may also need new checkpoints in our workflows, and incorrect answers will have to be investigated in detail for their root cause.

In less critical cases, it may be enough to verify random outputs with spot-checks. But more checks are needed where errors are harder to detect, we have to re-check after a tool or model update, and we have to define what a failed check means, e.g. a full review of the batch with some analysis.

![Verification plan](/assets/images/original/20261210_AI_legal_dia11.png){:class="img-responsive slide"}

## Legal building blocks of agentic work, and the missing details

Let's look at some basic building blocks of agentic frameworks written for legal practitioners. The list is illustrative, not exhaustive.

1. **READ:** turns the documents we receive into documents an LLM can read effectively, with stable reference points inside (e.g. page, paragraph, cell). This is mostly deterministic, but some parts, like optical character recognition of PDFs without a text layer, can make this block very complex (and stochastic in nature). In some tools, this block is also expected to turn badly scanned documents and handwritten text into something reliable for the LLM. It should handle tables well, turning them into text with accurate references, and it should report text it could not read instead of simply ignoring it.
2. **FIND:** information retrieval for LLMs. It locates and retrieves relevant material for the LLM, including from the law firm's document management system, or legal research material from legal databases. In most cases its output is predictable, but for more complex searches (e.g. in a dataset of hundreds of thousands of documents, or retrieval based on arguments) the user has to understand how the search works, and any limits of legal database subscriptions or unavailable sources.
3. **DRAFT:** this is where LLMs shine: creating text from instructions, facts and templates. When working inside a word processor, it should also be able to read and write tracked changes and comments reliably. It is the most characteristically stochastic building block of all.
4. **ASK EACH ITEM** (a.k.a. the "GRID"): with one model call per turn, the block iterates through all items in a set and asks the same fixed set of questions of each item (e.g. if an item is a whole document, all the questions about that document go to the LLM in one turn), returning a structured answer for each item separately. This is a typical block of legal agentic frameworks because it is so widely used, and its output is often presented as a table, where rows are items and columns are questions. It is used in due diligence or contract review (each item is a document, each column a question or clause to extract), in playbook reviews (each item is a provision of the contract, each column a rule describing acceptable or unacceptable provisions) and in chronologies (each row is a document, each column a date or event).
5. **COMBINE:** very similar to DRAFT, but used for a wider set of shorter inputs, not full documents. Its main purpose is to combine structured results into a memo or an answer; unlike DRAFT, it works with extracted information, such as the results of ASK EACH ITEM. This is a very important capability for creating convincing-looking output from a huge set of documents that would otherwise not fit into the memory of an LLM. Its reliability is critical.
6. **CHECK:** its only function is to confirm the quotes in the output of another block (such as DRAFT, ASK EACH ITEM or COMBINE). It is one of the most important blocks of a legal agentic framework, so it has to rely on deterministic guardrails, not on another round of questions to an LLM. For example, ordinary software, such as regular expressions, must check that a quotation exists, not the judgment of an LLM.
7. **PLAN:** decides which block to run in what order, and what to verify, to help perform the original request reliably. It has to be able to ask the human for confirmation and clarification when needed, and help the human retain control.

![Seven legal building blocks](/assets/images/original/20261210_AI_legal_dia12.png){:class="img-responsive slide"}

![ASK EACH ITEM: the "GRID"](/assets/images/original/20261210_AI_legal_dia13.png){:class="img-responsive slide"}

The problem is that agentic frameworks published specifically for lawyers do not disclose these details, because of the competitive risks of transparency. We have no way of knowing how they run character recognition, what text they could not extract, how likely context rot is, whether the token count overran the context window (in input or output) and, most importantly, how their citators and quotation-checking mechanisms work. We have to find this out from the output they generate, and evaluate them ourselves.

## Human ways to verify the results

Humans also have to work out their own practices for verifying the output of agentic frameworks. These steps should not depend on a decision made by an LLM: they are steps we take ourselves and fully control, to counterbalance the opaque way most legal agentic frameworks operate.

We have to keep the *prompts* that worked for creation and verification, with all the lessons learned, like logs. We have to build *checklists* to verify a document, whether it is the input of the next step or the output of a task: checklists that show whether specific information is present or missing. Through analysis and experience, we also have to build *direct tests* and indirect *ways to approximate* how these tools produce certain results, even if they remain opaque about how they work. We have to find out important parameters, such as the size limit of documents for each building block. If a document exceeds the context window mentioned earlier, the tool may silently extract only the information it believes relevant to our prompt instead of reading the full document, and we will not even know about this shortcut. That is why we have to build templates of prompts and outputs, and full workflows around agentic frameworks, to make them operate a little more transparently.

## Conclusion

LLMs help us process far more documents and information than was possible with deterministic tools alone, but these new capabilities also raise new challenges. Instead of reading through dozens of documents, lawyers are expected to process hundreds or thousands, and this requires a very different kind of knowledge. We no longer read all the information: we have to mine the valuable information reliably from a much larger set. This transforms the knowledge needed to run these tools effectively, the way we work with documents, and our toolset.

![Conclusion: don't exchange control for comfort!](/assets/images/original/20261210_AI_legal_dia15.png){:class="img-responsive slide"}

I hope I have been able to show why keeping control over such vastly more powerful tools is paramount for our work.
