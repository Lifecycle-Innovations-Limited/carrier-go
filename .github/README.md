# Review in this repository

Every pull request from this repository gets an AI review, whoever wrote it. The workflow in `workflows/ai-review.yml` reads the diff through the GitHub API, checks that the model accounted for every changed path, and posts the review itself. When any of that fails, the AI Review check stays red, so green really means a review happened.

Forks and drafts don't get a review, because the workflow runs on `pull_request_target` and refuses both before it touches a secret. A push to an open pull request waits fifteen minutes in the review-debounce environment where the plan supports a wait timer, so a burst of pushes buys one review instead of five. The `ai-review` label and a `/ai-review` comment both ask for one right away.
