# Contributing to FinSentry

Thank you for considering a contribution. These guidelines apply across the
FinSentry organization unless a repository provides more specific instructions.

## Before opening an issue

Search existing issues and discussions. For a security vulnerability, do not
open a public issue; use the repository's private vulnerability reporting flow.

## Pull requests

1. Create a focused branch from the repository's default branch.
2. Keep changes small enough to review and explain the user or engineering
   problem being solved.
3. Add or update tests for behavior changes.
4. Update documentation when APIs, configuration, workflows or user behavior
   change.
5. Run the checks documented by the repository before requesting review.
6. Include migration, compatibility, security and operational impact where
   relevant.

## Financial correctness

Changes affecting balances, postings, transfers, reconciliation, reports or
financial calculations must preserve accounting invariants. Include examples
for edge cases, rounding, currencies, dates and reversals where applicable.
Never use real customer financial data in tests or issue attachments.

## Review expectations

Be prepared to explain trade-offs and respond constructively to review feedback.
Do not merge changes that bypass required checks or repository rulesets.
