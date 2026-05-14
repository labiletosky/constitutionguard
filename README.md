# ConstitutionGuard

ConstitutionGuard is a GenLayer intelligent contract for checking whether a proposal complies with natural-language constitution or charter rules.

## What it does

ConstitutionGuard takes:
- a proposal URL
- constitution rules
- a proposer note

It then:
- fetches the page using live web data
- evaluates the proposal against the provided rules
- returns:
  - approved or rejected
  - score from 0 to 10
  - short reason

## Why this fits GenLayer

This project is a GenLayer-native constitution and rule verification use case.

It combines:
- live web data
- AI evaluation
- validator consensus

This makes it suitable for checking whether a proposal aligns with an organization’s charter, constitution, or program requirements.

## Contract methods

### Write method
- `check_proposal()`

### View method
- `get_proposal_data()`

## Example test used

Proposal URL:
`https://github.com/labiletosky/grantguard`

Constitution rules:
`Proposal is valid only if it shows a real project, useful implementation detail, and clear alignment with the organization’s stated goals.`

Proposer note:
`This proposal asks for approval based on the linked project evidence.`

## Example result

- approved: true
- score: 8
- reason: The linked proposal evidence shows a real project with useful implementation detail and clear alignment.

## Files

- `constitutionGuard.py` — main GenLayer contract
- `README.md` — project overview