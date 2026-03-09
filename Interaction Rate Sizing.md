# Interaction Rate Sizing

## Reproduction Prompt

> **To reproduce this analysis from scratch**, use the following prompt with Claude Code and the `/calculate-interaction-rates` skill:
>
> 1. Pull Feb 2026 chatbot interaction rates using `/calculate-interaction-rates`
> 2. Query `PRODUCTION.ANALYTICS_DASHBOARDS.FCT_CS_INTERACTIONS` for Feb 2026 (`BP_MONTH = '2026-02-01'`), filtering to `DAYS_FROM_T BETWEEN -1 AND 29` or NULL. Group by `INTERACTION_CHANNEL` (collapse chatbot variants via `IFF(CONTAINS(INTERACTION_CHANNEL, 'chatbot'), 'Chatbot', INTERACTION_CHANNEL)`). Split authenticated (non-null `CUSTOMER_PUBLIC_ID`) vs unauthenticated.
> 3. Drill into 172,695 authenticated chatbot interactions (`INTERACTION_CHANNEL = 'Lorikeet_chatbot'`). Join to `CUSTOMER_BP_MONTH_STATS` (deduped, prioritizing `PRODUCT_TYPE = 'SplitRent'`) for account status. Join to `AE_FULFILLMENT_OUTCOMES` (`EXECUTION_STATUS = 'CANCELED'` AND `EXECUTION_STATUS_CODES IS NOT NULL`) for service issues. Categorize into: MVP Actions, Service Issues, Account State Issues, Uncategorized.
> 4. For MVP Actions, apply MECE Tier 3 logic from `Self Help MVP Actions - v.3.5.csv`: BP period filter (`DAYS_FROM_T BETWEEN -1 AND 4`), autopay status from STATS, first payment completion via `CUSTOMER_BILL_ACCESS.BP_TS`, repayment state via `FCT_USER_PAYMENT`. 50/50 splits for Make 2nd Payment / Make Partial Payment.
> 5. For Service Issues, use priority waterfall LIKE matching on `EXECUTION_STATUS_CODES` (first match wins, no double-counting): `PAYMENT_INSUFFICIENT_FUND` > `PAYMENT_GENERIC_DECLINE` > `PAYMENT_UPDATE_CARD` > `PAYMENT_DEFAULT_FAILURE` > `RISK_BTH` > `RISK_BTL` > `BILL_PULL_ZERO`/`BILLING_PULL_ZERO` > `USER_RELINK`/`BILLING_NOT_FOUND_IN_INTEGRATION` > `BILLING_PAST_DUE_RENT` > `BILLING_NO_RENT_POSTED` > etc.
> 6. Output as styled HTML with collapsible sub-rows, Source column, Logic column, and TAM ceiling callout.
>
> **Key Snowflake tables**: `FCT_CS_INTERACTIONS`, `CUSTOMER_BP_MONTH_STATS`, `AE_FULFILLMENT_OUTCOMES`, `CUSTOMER_BILL_ACCESS`, `FCT_USER_PAYMENT`, `CUSTOMER_BP_MONTH_TRANSACTIONS`
>
> **Output file**: `Interaction Rate Sizing/Interaction Rate Sizing.html`

---

## Overview

**Period**: Feb 2026
**Total CS Interactions**: 230,487
**Focus**: Authenticated chatbot interactions (172,695 = 74.9% of total)

> **TAM (ceiling)**: Each row shows interactions from users who were *eligible* for this action at the time they contacted CS, not users who confirmed they contacted CS about this issue. Actual intent requires conversation-level topic data not yet available in Snowflake.

---

## Table 1: CS Interactions by Channel

Source: `PRODUCTION.ANALYTICS_DASHBOARDS.FCT_CS_INTERACTIONS` -- INTERACTION_CHANNEL, CUSTOMER_PUBLIC_ID (non-null = authenticated)

| Channel | Interactions | % | Authenticated | Auth % | Unauthenticated | Unauth % |
|---|---|---|---|---|---|---|
| **Chatbot** | **213,383** | **92.6%** | **172,695** | **74.9%** | **40,688** | **17.7%** |
| Email | 7,940 | 3.4% | 7,058 | 3.1% | 882 | 0.4% |
| Web | 5,232 | 2.3% | 4,993 | 2.2% | 239 | 0.1% |
| Voice | 3,447 | 1.5% | 2,889 | 1.3% | 558 | 0.2% |
| Other API | 287 | 0.1% | 224 | 0.1% | 63 | 0.0% |
| Any Channel | 198 | 0.1% | 6 | 0.0% | 192 | 0.1% |
| **Total** | **230,487** | **100%** | **187,865** | **81.5%** | **42,622** | **18.5%** |

---

## Table 2: Authenticated Chatbot Drilldown (172,695)

Source: `FCT_CS_INTERACTIONS` joined to `CUSTOMER_BP_MONTH_STATS` (account status, autopay), `AE_FULFILLMENT_OUTCOMES` (service issues), `CUSTOMER_BILL_ACCESS` (BP_TS = downpayment timestamp), `FCT_USER_PAYMENT` (repayment state).

Service Issue = active users with `EXECUTION_STATUS = 'CANCELED'` and non-null `EXECUTION_STATUS_CODES`. Priority waterfall: first LIKE match wins (no double-counting).

MVP Actions use MECE Tier 3 logic: BP period = DAYS_FROM_T between -1 and 4. 50/50 splits for Make 2nd / Partial where no Snowflake proxy distinguishes them.

### MVP Actions -- 64,726 (37.5%)

| Bucket | Interactions | % | Source | Logic |
|---|---|---|---|---|
| Pay Early (Autopay) | 26,165 | 15.1% | `STATS.USER_ACCOUNT_STATUS` + `BILL_ACCESS.BP_TS` | Active + autopay ON + BP period + before 1st payment |
| Make 1st Payment (Episodic) | 22,237 | 12.9% | `STATS.USER_ACCOUNT_STATUS` + `BILL_ACCESS.BP_TS` | Active + autopay OFF + BP period + before 1st payment |
| Reschedule 2nd Payment | 14,753 | 8.5% | `BILL_ACCESS.BP_TS` + `FCT_USER_PAYMENT.STATUS` | After 1st payment + has scheduled repayment |
| Make 2nd Payment | 786 | 0.5% | `BILL_ACCESS.BP_TS` + `FCT_USER_PAYMENT` | After 1st pmt + balance > 0 + not scheduled (50/50) |
| Make Partial Payment | 785 | 0.5% | Same as Make 2nd | Same pool as Make 2nd (50/50 split) |

### Service Issues -- 32,026 (18.5%)

| Bucket | Interactions | % | Source | Logic |
|---|---|---|---|---|
| Insufficient Funds | 13,254 | 7.7% | `AE_FULFILLMENT_OUTCOMES.EXECUTION_STATUS_CODES` | Contains `PAYMENT_INSUFFICIENT_FUND` |
| Past Due Rent | 3,006 | 1.7% | `AE_FULFILLMENT_OUTCOMES.EXECUTION_STATUS_CODES` | Contains `BILLING_PAST_DUE_RENT` |
| No Rent Posted | 2,263 | 1.3% | `AE_FULFILLMENT_OUTCOMES.EXECUTION_STATUS_CODES` | Contains `BILLING_NO_RENT_POSTED` |
| Generic Decline | 2,173 | 1.3% | `AE_FULFILLMENT_OUTCOMES.EXECUTION_STATUS_CODES` | Contains `PAYMENT_GENERIC_DECLINE` |
| Balance Too High | 1,321 | 0.8% | `AE_FULFILLMENT_OUTCOMES.EXECUTION_STATUS_CODES` | Contains `RISK_BTH` |
| Zero Balance | 1,311 | 0.8% | `AE_FULFILLMENT_OUTCOMES.EXECUTION_STATUS_CODES` | Contains `BILL_PULL_ZERO` or `BILLING_PULL_ZERO` |
| Payment Not Accepted | 923 | 0.5% | `AE_FULFILLMENT_OUTCOMES.EXECUTION_STATUS_CODES` | Contains `BILLING_PAYMENT_NOT_ACCEPTED` |
| Flex Anywhere | 844 | 0.5% | `AE_FULFILLMENT_OUTCOMES.EXECUTION_STATUS_CODES` | Contains `ANYWHERE` |
| Update Card Required | 727 | 0.4% | `AE_FULFILLMENT_OUTCOMES.EXECUTION_STATUS_CODES` | Contains `PAYMENT_UPDATE_CARD` |
| Relink Property | 380 | 0.2% | `AE_FULFILLMENT_OUTCOMES.EXECUTION_STATUS_CODES` | Contains `USER_RELINK` or `BILLING_NOT_FOUND_IN_INTEGRATION` |
| Early Pay / DP Issue | 378 | 0.2% | `AE_FULFILLMENT_OUTCOMES.EXECUTION_STATUS_CODES` | Contains `SF_DP_OPT_IN_EXPIRED` or `SF_EARLY_PAY` |
| Embargo | 343 | 0.2% | `AE_FULFILLMENT_OUTCOMES.EXECUTION_STATUS_CODES` | Contains `BILLING_EMBARGO` |
| Payment Pending | 296 | 0.2% | `AE_FULFILLMENT_OUTCOMES.EXECUTION_STATUS_CODES` | Contains `PAYMENT_PENDING_ON_DUE_DAY` |
| Balance Too Low | 229 | 0.1% | `AE_FULFILLMENT_OUTCOMES.EXECUTION_STATUS_CODES` | Contains `RISK_BTL` |
| Default Payment Failure | 199 | 0.1% | `AE_FULFILLMENT_OUTCOMES.EXECUTION_STATUS_CODES` | Contains `PAYMENT_DEFAULT_FAILURE` |
| Property Denylisted | 135 | 0.1% | `AE_FULFILLMENT_OUTCOMES.EXECUTION_STATUS_CODES` | Contains `BILLING_PROPERTY_IN_DENYLIST` |
| In Eviction | 81 | 0.0% | `AE_FULFILLMENT_OUTCOMES.EXECUTION_STATUS_CODES` | Contains `BILLING_IN_EVICTION` |
| Unknown Payment Failure | 76 | 0.0% | `AE_FULFILLMENT_OUTCOMES.EXECUTION_STATUS_CODES` | Contains `PAYMENT_UNKNOWN` |
| In Collections | 71 | 0.0% | `AE_FULFILLMENT_OUTCOMES.EXECUTION_STATUS_CODES` | Contains `BILLING_IN_COLLECTIONS` |
| Other (uncategorized) | 1,595 | 0.9% | `AE_FULFILLMENT_OUTCOMES.EXECUTION_STATUS_CODES` | Remaining codes not matching above patterns |
| Unmatched (no STATS row) | 2,421 | 1.4% | `AE_FULFILLMENT_OUTCOMES` | Service issue user with no SplitRent STATS row |

### Account State Issues -- 13,555 (7.8%)

| Bucket | Interactions | % | Source | Logic |
|---|---|---|---|---|
| Suspended | 7,255 | 4.2% | `STATS.USER_ACCOUNT_STATUS` | = `suspended` |
| Canceled | 6,300 | 3.6% | `STATS.USER_ACCOUNT_STATUS` | IN (`canceled_from_active`, `canceled_from_suspended`) |

### Uncategorized -- 62,388 (36.1%)

Active users outside BP period, no SplitRent row, or post-all-payments.

### Summary

| Super Category | Interactions | % of Auth Chatbot |
|---|---|---|
| **MVP Actions** | **64,726** | **37.5%** |
| **Service Issues** | **32,026** | **18.5%** |
| **Account State Issues** | **13,555** | **7.8%** |
| **Uncategorized** | **62,388** | **36.1%** |
| **Total** | **172,695** | **100%** |

---

## Key Assumptions and Limitations

1. **TAM ceiling, not intent**: All numbers represent interactions from users *eligible* for a given action -- not confirmed intent. To get actual intent, we need conversation-level topic data from `FCT_LORIKEET_CONVERSATIONS.PAYLOAD` (exists but extracted columns are NULL; `PARSE_JSON` blocked by permissions).

2. **Service issue source**: Using `AE_FULFILLMENT_OUTCOMES.EXECUTION_STATUS_CODES` (end-of-month fulfillment outcome). More granular runtime `serviceIssueCode` lives in `FCT_LORIKEET_CONVERSATIONS.PAYLOAD` but is not queryable. `LORIKEET_METADATA_RESPONSE_INTERMEDIATE.SERVICE_ISSUE` stopped populating after Jan 8, 2026.

3. **Priority waterfall for service issues**: When `EXECUTION_STATUS_CODES` contains multiple codes (comma-separated), the first LIKE match in the waterfall wins. This prevents double-counting but means some interactions may be attributed to a higher-priority code when the user's actual issue was a lower-priority one.

4. **50/50 splits**: Make 2nd Payment / Make Partial Payment share the same eligibility pool -- split evenly since no Snowflake proxy distinguishes them.

5. **BP period definition**: `DAYS_FROM_T BETWEEN -1 AND 4` used for MVP Action attribution. Both start and end dates are customer-specific (not fixed T-1 to T+4), but this is the best available proxy.

6. **SplitRent filter**: MVP Actions and Service Issue sub-categories require `PRODUCT_TYPE = 'SplitRent'` in STATS. ~43K active interactions have no SplitRent row and fall into Uncategorized.

---

## Snowflake Tables Used

| Table | What it provides | Key columns |
|---|---|---|
| `PRODUCTION.ANALYTICS_DASHBOARDS.FCT_CS_INTERACTIONS` | Base interaction data | INTERACTION_ID, CUSTOMER_PUBLIC_ID, INTERACTION_CHANNEL, BP_MONTH, DAYS_FROM_T, CREATED_AT_ETZ, IS_TICKET |
| `PRODUCTION.ANALYTICS.CUSTOMER_BP_MONTH_STATS` | Account status, autopay | CUSTOMER_PUBLIC_ID, BP_MONTH, USER_ACCOUNT_STATUS_START_OF_BP, PRODUCT_TYPE |
| `PRODUCTION.ANALYTICS_ENGINEERING.AE_FULFILLMENT_OUTCOMES` | Service issues | CUSTOMER_PUBLIC_ID, BP_MONTH, EXECUTION_STATUS, EXECUTION_STATUS_CODES |
| `PRODUCTION.ANALYTICS.CUSTOMER_BILL_ACCESS` | 1st payment timestamp | CUSTOMER_PUBLIC_ID, BP_MONTH, BP_TS (downpayment timestamp) |
| `PRODUCTION.ANALYTICS.FCT_USER_PAYMENT` | Repayment state | CUSTOMER_PUBLIC_ID, BILL_TRANSACTION_ID, USER_PAYMENT_STATUS, USER_PAYMENT_SETTLED_AT_UTC |
| `PRODUCTION.ANALYTICS.CUSTOMER_BP_MONTH_TRANSACTIONS` | Repayment owed | CUSTOMER_PUBLIC_ID, BP_MONTH, BILL_TRANSACTION_ID, REPAYMENT_OWED |
