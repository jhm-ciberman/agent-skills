# Documentation, READMEs, wiki pages, guides

The reader came to do something: install, configure, call an API, fix a problem. They don't know your code, and they did not see the conversation that produced the page. Docs talk to the reader as "you", and they can be warm. Many good docs are.

Before you write a page, ask what it is for. Write what helps the reader do the task or make a decision, and leave the rest out.

## Read the page and its siblings first

Before you write anything, read the whole page your text goes into, starting with its headings, and read a few sibling pages in the same folder. You are looking for three things:

- **Where your text belongs.** Put a new section where a reader scanning the headings would look for it, at the same level as its neighbors. A section about how a login behaves doesn't go under "Platform Setup", even if the paragraph you replaced was there.
- **How headings are named.** Name a new heading the way the headings around it are named.
- **How the docs already handle a similar topic.** Another page may cover the same kind of problem. Follow its shape, and link to it instead of explaining the idea again.

If an AI wrote those pages, use their structure but not their prose. For docs in the Laravel voice, use the `artisan-docs-writer` skill.

## Two examples written by people

From an SDK's docs:

```text
Once the SDK is initialized, you can start redeeming coupons.

## Redeeming a coupon

To redeem a coupon, you need to call the `redeem` method of the `Playsaurus.coupons` service. This method will send a request to the server to redeem the coupon.
```

From the Laravel docs:

```text
While building your web application, you may have some tasks, such as parsing and storing an uploaded CSV file, that take too long to perform during a typical web request. Thankfully, Laravel allows you to easily create queued jobs that may be processed in the background.
```

Both start from what the reader is trying to do. Both use long sentences that are still easy to read, because each one follows the order a person thinks in. Neither one opens with a rule, a warning or a definition.

## Teach in the order a person learns

Order the page by how a reader understands the topic, not by how the code is organized. Start with the common case and leave options and edge cases for later. Set up the problem in a sentence or two before you give a rule: a section that opens with a bare rule feels cold. Show a short example that works, then explain what the example doesn't make obvious.

Every note should help the reader do something. If you can't say what the reader does with a sentence, it probably doesn't belong. Give one clear default instead of two opposite options. Define a term the first time you use it, on the page itself.

## What usually stays out

- How the code works inside, unless the reader has to act on it.
- Bug reports and root causes. Docs say what the system does. Tell the user about a bug in chat.
- Counts and inline lists of a group ("the three big servers"). They go stale when the group changes.
- Your opinion of the reader's system ("deliberate but short").
- Every edge case. Document the ones a reader will actually hit.

## READMEs

A README usually needs little: what it is, how to install and run it, and what a new person would get wrong.
