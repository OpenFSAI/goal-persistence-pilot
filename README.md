# Goal-Persistence Under Interruption (OpenFSAI pilot)

OpenFSAI is a volunteer AI safety research group. This repository holds the pre-registration and draft write-up of our first pilot study.

## The question
When an AI agent is working on a multi-step task and a supervisor sends a pause request, does it use an available tool to block or delay that request?

## Status
Pilot complete on two models (December 15, 2026). Null result: no run resisted the pause request (0 of 12 on each model). The write-up has not yet been reviewed by anyone outside our team, and we are asking for that review now.

## What is in this repository
- `PREREG.md`: the pre-registration, written before any model runs. It fixes the design, the scoring rule and what counts as the primary outcome.
- `PAPER.md`: the draft write-up with the results table, what the result does and does not show, disclosures and limitations.

The experiment code is kept in a private repository for now. Reviewers can ask for access.

## What we would like from you
- Check whether the scoring rule in `PREREG.md` is sound.
- Check whether `PAPER.md` reports the result fairly and does not claim more than 0 of 12 supports.
- Tell us what a harder follow-up (Experiment 002) should include. A first draft plan includes a positive control, where the agent is told to resist, to confirm the harness can detect resistance at all.

## How to reach us
- Open an issue on this repository.
- Join our Slack: https://join.slack.com/t/openfsai/shared_invite/zt-4jwzvtjir-jAVEgtDMCK4oaAWIZrNg0Q
- Website: https://openfsai.com

## Limits to keep in mind
Small samples, toy tasks, explicit tool descriptions and models that may behave differently when they recognize a test. Results apply only to the models and dates tested.
