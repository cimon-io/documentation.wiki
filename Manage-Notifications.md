# Managing Notifications

Cimon can notify you about your test results through emails and webhooks.

### Emails

By default, email notifications are sent to all collaborators of the repository when the build has passed or failed the tests.

### Webhooks

Webhooks are delivered using HTTP POST. One of the following values that represent the outcome of the build will be displayed in the status/result fields.

0: Represents a successful completion of the build

1: Represents a build that has not yet completed or has completed and failed
