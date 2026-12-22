# AIOpt

A safety gate and evidence layer the operator owns. It decides whether an
AI-proposed change may touch a live network, and it records why.

AI is starting to change live mobile networks. Safety-critical industries
separate the party that makes a change from the party that verifies it. AIOpt
applies that principle to network changes:

1. **Check.** Seven data-driven gates test every proposed change before it runs.
2. **Decide.** Allowed, sent to a person, or refused with a stated reason.
   Anything unknown fails closed.
3. **Record.** Every verdict becomes signed evidence the operator keeps and can
   verify offline with a public tool.

## Check our evidence yourself

[aiopt-verify](https://github.com/aiopt-se/aiopt-verify) is our free,
open-source verifier (MIT licence). It checks an AIOpt evidence pack on your own
computer, with no account and no network: every record present, unchanged and
signed. The same repository holds the co-signing tool, with which an operator
adds its own signature to every record using a key AIOpt never sees.

## Where we are

Ready for a read-only pilot on an operator's exported change data. The
production closed loop is deliberately not available yet.

AIOpt AB · Gothenburg, Sweden · [aiopt.se](https://aiopt.se) · support@aiopt.se
