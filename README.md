# DialUp

**Reach your AI agent from any phone, with no app and no data. Dial a USSD code to ask, and the answer comes back by SMS.**

DialUp is a plugin for [Hermes Agent](https://github.com/NousResearch/hermes-agent). Hermes normally lives in chat apps, which need a smartphone and mobile data. USSD menus, like the ones used to check airtime, work on every GSM phone.

> **Where the code is.** The plugin is on the [`claude/dialup-ussd-sms-plugin-1sob6g`](https://github.com/Emediong-Etuk/DialUp/tree/claude/dialup-ussd-sms-plugin-1sob6g) branch and hasn't been merged into `main` yet. That branch has the full setup guide.

## How it works

```mermaid
flowchart LR
  A[Any phone] -- dials a USSD code --> B[Mobile network]
  B --> C[Africa's Talking]
  C --> D[DialUp]
  D --> E[Hermes agent]
  E --> D
  D -- SMS --> A
```

- **Ask by USSD.** Choose from a menu or type a question.
- **Get the answer by SMS.** Long answers are shortened, and the full text can be read page by page on the USSD screen.
- **Approve actions from the menu** when the agent needs permission.
- **Control costs.** Hourly limits cap the messages one number can cause, and only numbers you allow can use it.

## How it was built

**1. Reading Hermes first.** The plan was checked against the Hermes source code, which differed from its documentation in several places. The findings are in `PLAN.md`.

**2. Small, separate parts.** The menu, SMS and phone number code doesn't depend on Hermes, so it can be tested alone.

**3. A pretend phone.** A simulator plays the part of the phone, and a local mode writes messages to a file. The whole conversation can be tried without an account or any cost.

**4. The real provider.** The Africa's Talking connection was compared with their official library, then tested by sending through their sandbox.

**5. Approvals.** The last feature lets you accept or refuse an agent's request from the USSD menu.

**Still to do:** a live run with a real phone and a public release.

## Try it

The [full guide](https://github.com/Emediong-Etuk/DialUp/blob/claude/dialup-ussd-sms-plugin-1sob6g/README.md) has a two-minute quick start that uses the simulator, then the steps for a real USSD code.
