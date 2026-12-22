---
title: "Week 9 Worklog"
date: 2026-12-13
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---
# Week 9: Investigating a GitHub pull request timeout (26/11/2026 – 02/12/2026)

### Week 9 Objectives

- Separate invalid input from a missing response.
- Identify when duplicate PRs are possible.
- Assess the limits of simulated tests.

### Tasks to be carried out this week

<div class="worklog-table">
<table>
<thead><tr><th scope="col">Day</th><th scope="col">Task</th><th scope="col">Start Date</th><th scope="col">Completion Date</th><th scope="col">Reference Material</th></tr></thead>
<tbody>
<tr><td>5</td><td>- Compare missing detail, wrong source and wrong alarm name.<br>&emsp;+ Record where each case should stop and which external calls to skip.</td><td>26/11/2026</td><td>26/11/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html">Testing Lambda functions</a></td></tr>
<tr><td>6</td><td>- Read a recovery case where the fix branch already exists.<br>&emsp;+ Distinguish a branch awaiting a PR from one already under review.</td><td>27/11/2026</td><td>27/11/2026</td><td><a href="https://docs.github.com/en/rest/pulls/pulls">GitHub Pull Requests API</a></td></tr>
<tr><td>2</td><td>- Consider GitHub accepting a request while the response times out.<br>&emsp;+ Look for a PR by head and base branch before recommending another write.</td><td>30/11/2026</td><td>30/11/2026</td><td><a href="https://docs.github.com/en/rest/pulls/pulls">GitHub Pull Requests API</a></td></tr>
<tr><td>3</td><td>- Compare a configured target assertion with actual event delivery.<br>&emsp;+ Identify permission or connectivity issues a simulated client could miss.</td><td>01/12/2026</td><td>01/12/2026</td><td><a href="https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html">Testing Lambda functions</a></td></tr>
<tr><td>4</td><td>- Prepare three questions for a demonstration.<br>&emsp;+ Which incident produced the PR, how many proposals share that source, and who can approve it?</td><td>02/12/2026</td><td>02/12/2026</td><td><a href="https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews">GitHub PR reviews</a></td></tr>
</tbody>
</table>
</div>

### Week 9 Achievements

- I learned that a timeout leaves the outcome of a write uncertain.
- If a matching PR exists, I would check its content and status before considering another one.

### References

- [Testing Lambda functions](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html)
- [GitHub Pull Requests API](https://docs.github.com/en/rest/pulls/pulls)
- [GitHub PR reviews](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews)
