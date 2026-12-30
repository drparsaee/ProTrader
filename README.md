# ProTrader

Technical whitepaper · Edition 1.0 · 30 December 2026

[Read the PDF](ProTrader-Whitepaper.pdf)

## ProTrader Panel 1.6.0 for MetaTrader 5

[Download the compiled panel from Releases](https://github.com/drparsaee/protrader-whitepaper/releases/tag/v1.6.0)

**[Buy a ProTrader license on Telegram](https://t.me/ProTraderPanelBot)**

- Choose fixed lots, cash risk or fractional risk under **Guard > Sizing**.
- Apply optional portfolio, pyramiding and correlation limits to new entries. Risk parity sizing limits the proposed entry without rebalancing existing positions.
- Review Guard rules, edit pending orders and select a trailing method per position.

In MT5, open **File > Open Data Folder**, copy the EX5 into **MQL5/Experts** as **ProTrader Panel.ex5**, then refresh Expert Advisors in Navigator. Attach it to a demo chart first. Access requires a valid license or an eligible five-day trial.

## Affiliate Program

**[Become an Affiliate on Telegram](https://t.me/ProTraderPanelBot)**

Open **My Account → Affiliate** to copy your personal invite link or code. The same dashboard shows your referrals and earned rewards.

| Qualifying referral number this month | Commission on eligible sales |
| --- | ---: |
| 1–20 | 20% |
| 21–100 | 30% |
| 101 onward | 40% |

For example, referral 20 earns you 20% and referral 21 earns you 30%. Higher rates apply only to new referrals. Earlier rewards stay unchanged.

- **Eligible orders.** Earn commission on each referral’s first two qualifying orders after code registration. Earlier purchases do not count.
- **Buyer bonus.** The first qualifying purchase includes 10 extra days per month purchased. A three-month purchase adds 30 days.
- **Reward review.** Eligible rewards are reviewed every five days. Payment timing may vary. Confirm payout arrangements with ProTrader support through Telegram.

The GitHub source archives contain documentation only. The agent interface described below is a proposal.

---

## Who can commit account risk?

ProTrader proposes a shared risk check for orders submitted by people and software agents in MetaTrader 5.

### Two valid requests can exceed one limit

A trader and an automated strategy each request 60 units of risk. Both see 100 units available. Each request passes in isolation. If both orders fill, the account takes on 120 units. The error occurs between checking the budget and committing it.

### The current starting point

ProTrader Panel brings order sizing, position management and configurable Guard rules into a MetaTrader 5 workflow. A trader can set limits and review orders in the same environment used to manage positions.

### The design proposal

Give every connected order source the same budget. Reserve capacity before sending a request, then compare the reservation with the broker response. A second request must see the first reservation even if the broker has yet to respond.

**FIGURE 1   /   Proposed path for a new order**

```mermaid
flowchart LR
  A["Trade intent"] --> B["Risk reservation"] --> C["Order request"] --> D["Reconciliation"]
```

### Scope of this paper

The shared reservation service, agent interface and evaluation plan are proposals. This paper makes no claim about measured performance, profitability or universal control over orders placed outside ProTrader.

## One budget across order sources

A connected strategy may propose a trade. The account owner defines the limits. The execution component handles only approved requests.

### 01    Capture intent

The proposed interface accepts a unique request ID, account reference, instrument, side, quantity, order type and protective stop. An agent submits its proposal without authority to change account limits. Requests with missing risk inputs return for review.

### 02    Reserve against a fresh account snapshot

Read positions, pending orders, equity and applicable limits. Estimate additional exposure in account currency. Deduct existing commitments once, including unconfirmed orders. Check and reserve in one operation per account so competing requests cannot spend the same capacity.

### 03    Track what the broker actually did

An acknowledgement may precede a fill. On partial execution, move the filled portion into position exposure and retain capacity for the remainder. Release unused capacity after confirmed cancellation or rejection. An ambiguous timeout triggers reconciliation before any retry.

**FIGURE 2   /   Recovery after an uncertain submission**

```mermaid
flowchart LR
  A["Timeout"] --> B["Hold capacity"] --> C["Check broker"] --> D["Resolve state"]
```

### Where enforcement ends

A manual order from another terminal can bypass this path. Detect it on the next account update and reassess available capacity. If the snapshot is stale, pause new exposure through the connected path and preserve access to risk-reducing actions.

## A decision that can be audited

Worked example with synthetic values. The budget is a simplified internal limit in account currency. Actual losses can exceed estimates.

### Starting state

An account has a 500-unit budget. Realized losses consume 250 units and open positions account for 150 more at their stops. That leaves 100 units for new requests. Assume no other commitments and no change in market prices.

| Event | New request | Held | Available | Decision |
|---|---|---|---|---|
| Initial snapshot | - | 0 | 100 | Ready |
| Trader A submits | 60 | 60 | 40 | Reserve A |
| Agent B submits | 60 | 60 | 40 | Decline B |
| A fills in full | - | 0 | 40 | Reconcile A |

### Why the balance stays at 40

When A fills at the expected risk, open exposure rises from 150 to 210. The 60-unit hold disappears at the same time. B can submit a revised request with a new ID. Replaying its original ID must return the original decision without placing an order.

### Evidence for review

Record the request ID, policy version, snapshot time, capacity before and after, reason for the decision and broker reference where available. A reviewer should be able to reconstruct why B was declined without access to the strategy behind A.

### Limits of the estimate

Gaps, slippage, fees and currency conversion can change realized losses. A stop price cannot guarantee an exit price. Each account needs explicit rules for resets, floating losses and trailing drawdown.

## From panel to agent integration

Each proposed stage has a test that can disprove its readiness. These milestones carry no release dates.

### Stage 1    Replay decisions

Build a set of synthetic account histories covering daily resets, missing stops and overlapping requests. Replay the same ordered events with the same policy. Require identical decisions and balances, including at the exact budget boundary.

### Stage 2    Observe without submitting

Run an adapter in observation mode on a demo account. Compare proposed decisions with recorded order events. Investigate every unexplained mismatch. Track snapshot age, decision latency and how long account state remains uncertain after disconnection.

### Stage 3    Test delegated execution

Allow a single approved adapter to submit demo orders. Inject duplicate requests, partial fills, restarts and lost acknowledgements. Require zero duplicate submissions in the test set and a traceable resolution for every hold. Test revocation while an order is pending.

### An invitation to developers

Open a GitHub issue with a synthetic failure case. Include the starting balance, active rule, ordered events, expected decision and what would make the decision unsafe. The most useful examples involve two independent order sources or an interrupted connection.

### Public scope

This repository hosts the design paper. The Releases section provides the compiled panel only. No production agent API or commercial source code is included. Keep credentials, account numbers, real trading records and proprietary strategy logic out of public issues.
