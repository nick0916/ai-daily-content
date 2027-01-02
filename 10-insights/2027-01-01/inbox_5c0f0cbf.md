---
id: inbox_5c0f0cbf
date: 2027-01-01
source_ref: "[[00-inbox/2027-01-01/0327-lobsters-ai-agents-dont-hallucinate-9ace]]"
title: "Agents Don’t Hallucinate"
url: https://lucumr.pocoo.org/2027/1/1/agents-dont-hallucinate/
source: lobsters-ai
published_at: 2027-01-01T09:22:21-06:00
fetched_at: 2027-01-02T03:36:20.745023+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "LLM 在 agent 迴圈中的「幻覺」其實是可修正的試錯成本，好的錯誤訊息能把它收斂。 **Why** 作者認為「LLM 不擅長 X」的常見看法忽略了 in-context learning，也低估了 agent 迴圈與一次性回答的差異。 **How** 作者只給模型一個自創語言編譯器的二進位檔，模型以 --help、字串與符號抽取，再用批次小程式測試，約五分鐘就產出語言文件與範例。 **What** 文件中不準確的部分（如 unit 的字面值 () 原先被誤記為不存在）經測試後修正；DeepSeek V4.1 Flash 也能走完同樣流程。作者指出良好的錯誤訊息（直譯器、格式驗證器、Lean 等）是收斂的關鍵，並認為同樣能力也使 agent 能有效攻擊既有系統。"
key_points:
  - "「LLM 不擅長 X」的看法忽略 in-context learning；agent 迴圈中的幻覺多為可回收的試錯成本"
  - "僅給編譯器二進位檔，模型即可逆向推導自創語言並產出文件與可執行程式，約五分鐘完成初版"
  - "收斂關鍵在於錯誤訊息品質；沒有回饋的錯誤（如 unit 字面值）需靠額外測試才能修正"
tags: [in-context-learning, agent-loop, reverse-engineering, error-feedback]
topics: [agents.coding_agents, engineering.evals]
importance: 3
novelty: 3
insight_quality: 5
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## Agents Don’t Hallucinate

LLM 在 agent 迴圈中的「幻覺」其實是可修正的試錯成本，好的錯誤訊息能把它收斂。

**Why** 作者認為「LLM 不擅長 X」的常見看法忽略了 in-context learning，也低估了 agent 迴圈與一次性回答的差異。

**How** 作者只給模型一個自創語言編譯器的二進位檔，模型以 --help、字串與符號抽取，再用批次小程式測試，約五分鐘就產出語言文件與範例。

**What** 文件中不準確的部分（如 unit 的字面值 () 原先被誤記為不存在）經測試後修正；DeepSeek V4.1 Flash 也能走完同樣流程。作者指出良好的錯誤訊息（直譯器、格式驗證器、Lean 等）是收斂的關鍵，並認為同樣能力也使 agent 能有效攻擊既有系統。

### 重點
- 「LLM 不擅長 X」的看法忽略 in-context learning；agent 迴圈中的幻覺多為可回收的試錯成本
- 僅給編譯器二進位檔，模型即可逆向推導自創語言並產出文件與可執行程式，約五分鐘完成初版
- 收斂關鍵在於錯誤訊息品質；沒有回饋的錯誤（如 unit 字面值）需靠額外測試才能修正

**原文：** [lobsters-ai](https://lucumr.pocoo.org/2027/1/1/agents-dont-hallucinate/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Agents Don’t Hallucinate

How It Does It

This Is Not Surprising

Evaluating The Results

written on January 01, 2027

“LLMs are bad at X” is a pretty common trope I see very often when it comes to
people talking about what LLMs can do. I personally have adopted the view of
“LLMs are good at everything that lends itself to in-context learning”, which
turns out to be a ton.

In-context learning is the ability of a model to adapt its behavior based on
information in its current input. This can either come from the initial prompt
or as a result of tool calls in the conversation history. In practice, it means
that on current-generation models, a ton of problems can be solved with
in-context learning even if they are completely unknown to the LLM.

You can, for instance, create a novel programming language that compiles to native
code and only present an LLM with a compiler and ask it to create the
documentation for that language from the compiler alone. You can then either
continue that conversation or prime it from that created documentation alone and
you can have an agent program in it.

This is a generally very reproducible situation that you can try yourself. Have
one agent and one model create your favorite language as per your specification
and then pass that binary compiler to another model.

It roughly goes like this: the model starts with the binary and will try to run
it with --help to see what it has to work with. It then dumps the strings and
symbols from the compiler and its runtime library if there is one.

This gives away quite a bit; in particular, this will reveal keywords and error
messages. In the case of a recent try I did, it also found the source of the
standard library embedded in the binary. From the error messages alone it
picked up that the language has operations with handlers, which it took for
algebraic effects, and something called a “callback binding”.

From there, it starts guessing. Its first hello world compiled right away
because it had just read the standard library. The callback binding was harder.
It tried let x i64 = f(3); , which is exactly what the language
wants.

Once it has something working, the model writes itself a script and runs tons of
batches of tiny programs to answer questions about what works and doesn’t work.
It immediately tried to figure out arithmetic, if integer overflows wrap, if
recursive calls of local functions are possible and more.

Unsurprisingly, not everything it writes compiles or runs, but the mistakes tend
to be recoverable. Every error it encountered, it utilized to narrow down the
search. This shows in-context learning at work: the model knows a lot about
languages already and it uses that for the guesses, but the answers to those
guesses narrow down further tries and also supply it with truly novel
information it has never seen before that it can use going forward.

After about five minutes of trial and error the model knows enough to write an
example program and preliminary documentation.

To give you an idea of what the model was up against, this is a small program
that shows off some of the more unusual parts of the language:

This language obviously borrows from many languages but crucially it does not
map cleanly onto any one in particular. For example, functions only exist as let name = fn(...) -> T { ... }; , sum types name their fields but are
constructed and matched positionally and concurrency is structured through scope , spawn and await . There is only a while loop, generics are
quite simplistic and there is the concept of “operations” which are functions
that are dynamically injected into scopes. And there is special syntax for
passing a function body as callable argument to another function ( with_book ).

You can see an example run of this here. The model was not used to create the
language in the first place.

The session, from a binary to documentation

The whole session with Claude Opus 5.6 in pi . Open a phase to see its tool calls, a call to see the reasoning before it, the exact command and its output. Very long outputs are shortened.

In a second session I asked it to write programs in the language from that
documentation, and to fix the documentation where it turned out to be wrong:

The follow-up, from documentation to programs

A new session with Claude Opus 5.6 that starts from the LANGUAGE.md the first one wrote.

So how good are the results? Every complete program in the documentation
compiles and runs but the initial documentation from the reverse engineering
came out somewhat imprecise. Some things from the first session were left as
open questions. Once it started building some example programs against that
documentation it answered most of them.

As an example the initial documentation claimed that unit has no literal but
it eventually figured out that () works too. You can click through the
annotated sessions above to see the ways this unfolded.

Crucially you can run the same experiment with DeepSeek V4.1 Flash and you will
find that it does well too. It takes a very different trajectory but it also
completes in about the same amount of time with an initial documentation and
also successfully builds programs with it.

I mostly want to point out that none of this is surprising and it shouldn’t have
been surprising for a very long time. What is surprising is how there is still
such a fundamental miscalculation by many programmers about what LLMs in agent
harnesses can do because they tend to assume that there is not much of a
difference in behavior between one-shot attempts and agent loops.

In a loop, hallucinations are better thought of as potentially wasted tokens
while solving a problem, and not an issue that prevents a solution from being
found. In fact, a whole range of tasks, particularly unknown ones, really
benefit from the LLM making things up. The wrong callback bindings were
made up, and ruling them out is how it found the right one. You want an LLM to
be a bit creative when figuring stuff out and not give up.

What makes this work is good error messages. Good interpreters, validators for
strict file formats and increasingly formal verification systems like Lean produce enough pushback to even weak models that for a surprisingly
large corpus of problems getting it wrong doesn’t matter much. Even if the LLM
were to make stuff up, within a few iterations of tool calls it has usually
resolved that problem. What survives is what nothing pushed back on, like the
claim about unit . It took one program that tested it to fix it.

This also means that you can end up in situations where it’s better to be less
descriptive and rely on the error messages from bad tool calls. Errors from bad
tool calls are a great way to put progressive disclosure of capabilities into
agents without having to waste tokens upfront describing every possible
scenario, even if those might not matter at all for some tasks.

At this point I think it’s crucial for engineers to adjust their priors
accordingly when it comes to what these machines are capable of. “LLMs can’t do
that” is not a default position one should have. There are still plenty of
things they fail at, but that is something to find out by actively trying and
not something to assume. When you give an agent the right tools and a way to
notice that it’s wrong you will find an increasingly shrinking set of problems
that can’t be solved. And if it failed at something a year ago give it another
try.

This matters beyond your own productivity. The ingenuity of these machines in
reverse engineering and then using that information in further iterations and
turns is also why they are so effective at attacking existing systems. They
don’t just work well understanding Open Source code that is in their training set
but also proprietary systems that they can only poke at from the outside, even
without source access as demonstrated in the example above.

If you want to have your favorite agent and model play around with it, the toy
language is on GitHub and there is also documentation for
it . But please don’t use it for anything.

Postscriptum: keen readers will have noticed that the strings in the binary
included the source of the standard library, doc strings and all which helps the
agent tremendously. I chose this trajectory for the blog post because it’s
nicer to read. I also ran the same experiment with a compiler that hides all of
that and it succeeds as well but takes a bit longer but equally successful.

From a binary to documentation, the hard way

The same prompt with Claude Opus 5.6, but the source of the standard library in the compiler is encoded and has no doc strings.

The follow-up, from documentation to programs

A new session that starts from the LANGUAGE.md of the one above.

This entry was tagged ai , engineering and thoughts 

 copy as / view markdown

© Copyright 2027 by Armin Ronacher.

Content licensed under the Creative Commons
 Attribution-NonCommercial 4.0 International License .

Contact me via mail , bluesky , x , or github .

You can sponsor me on github .

More info: imprint & AI transparency .
 Subscribe via atom / RSS .

Color scheme: auto , light , dark . 

blog 

archive 

projects 

talks 

about 

import "std/io" ; import "std/result" ; type Book = Empty | Entry ( name : str , number : str , rest : Book ); // An operation: it has no body, the caller's scope provides one. let log : fn ( str ) -> unit ; let lookup = fn ( book : Book , name : str ) -> result . Result { match book { Empty => result . Err ( name + " is not listed" ), Entry ( entry , number , rest ) => if entry == name { result . Ok ( number ) } else { lookup ( rest , name ) }, } }; let connect = fn ( book : Book , from : str , to : str ) -> result . Result { result . Ok ( log ( lookup ( book , from ) ? + " calls " + lookup ( book , to ) ? )) }; let with_book = fn ( use : fn ( Book ) -> i64 ) -> i64 { use ( Entry ( "Ada" , "101" , Entry ( "Lin" , "102" , Empty ))) }; let main = fn () -> i64 { // The rest of the block becomes the callback passed to with_book. let fn ( book : Book ) -> i64 = with_book (); scope ( log = fn ( line : str ) -> unit { io . write ( line + "\n" ); }) { spawn connect ( book , "Ada" , "Lin" ); match await spawn connect ( book , "Lin" , "Sam" ) { result . Ok ( _ ) => (), result . Err ( message ) => log ( message ), } } 0 };

</details>