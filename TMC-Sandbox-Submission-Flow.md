# TMC Sandbox Submission Flow

TL;DR: User POSTs to `/task`, submission is sent to TMC sandbox, sandbox POSTs to `/submission-result`.

## `/task` in TaskController

This is where the submission process begins when the user hits the Submit button on the task page.

### Flow
Preliminary syntax checking for code should be done before the following steps, but right now it's just ignored.

1. The code is packaged using `SubmissionPackagingService`.
2. Packaged code is sent to the TMC sandbox using `SubmissionSenderService`.
    * `SubmissionSenderService` creates a `TmcSubmission` instance and sets its status to `PENDING`, ie. it has been sent to the sandbox but not run yet.
    * The `id` of the submission object is used as the `token` in the request to the sandbox. This token is used later when the sandbox POSTs the submission results.
3. The user is redirected to `/feedback`, with the submission ID included as a redirect attribute.

## `/submission-result` in TmcSubmissionController

The TMC sandbox POSTs its results here.

### Flow
1. The `TmcSubmission` object corresponding to the given `token` is retrieved.
    * If its status is not `PENDING`, the request is ignored. We already have the results for this submission and something weird happened.
2. Update the values in the `TmcSubmission` object.
3. Publish a STOMP message with the submission results.