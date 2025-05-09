# Pre-Development

Generally… in an ideal world, what would we have prior to starting any work on an epic / ticket -

- Ensure epic / ticket adheres to team's "Definition of Ready" (DoR)
- Clarify scope and / or acceptance criteria (AC) if necessary
- Break down work into multiple tickets if appropriate

# Development 

Roughly includes:

- feature flags
- reasonable PR sizes
- accessibility considerations
- telemetry
- automated testing 

# Code Review 

## Code Review Workflow Tips

Code reviews are a critical part of maintaining code quality, enabling knowledge sharing, and ensuring team efficiency. Delayed or incomplete reviews can create bottlenecks and disrupt the workflow of the entire team. Prioritizing timely, thorough reviews helps keep work moving forward while fostering a culture of collaboration and shared accountability.

This document outlines strategies to make code reviews a consistent and efficient part of your workflow. The focus is on building habits, prioritizing review requests, and providing actionable feedback. By following these practices, you’ll help improve code quality, unblock teammates faster, and enhance team collaboration.

> 🗒️ These tips and strategies are designed to provide guidance and reinforce best practices for conducting timely and thorough code reviews. They are not meant to prescribe an exact workflow for everyone. You’re encouraged to adapt these suggestions to your personal style as long as they support the team’s goals of maintaining high-quality code, enabling collaboration, and minimizing delays. If your current approach achieves these outcomes effectively, that’s perfectly fine!

### Make it a Routine

- Block dedicated time on your calendar each day for reviewing pull requests, treating it as a regular part of your workflow. Even a 30-minute daily block can make a big difference.
- Example: begin the day by reviewing any pending PRs before diving into your own work.

### Set Notifications and Prioritize

- Adjust your notifications in GitHub to flag PRs where you’re tagged as a reviewer.
- Use the [Github Slack integration](https://slack.github.com/) to be notified about new review requests and receive reminders about outstanding review requests.
- Github [has a handy view](https://github.com/pulls/review-requested) that will show any PRs that are awaiting your review.
- Prioritize reviews based on urgency, such as PRs blocking other work.

### Feedback Cadence

- If a PR is too complex to review in one sitting, add comments or questions incrementally to maintain momentum and demonstrate engagement.
- Aim to respond to review requests within 24 hours to keep the pipeline flowing.
- If you’re unable to get to a review within 24 hours, let the PR author know so they may find someone else to review more promptly if needed.

## Code Review Best Practices

### Why do we do code reviews?

Code review is a required and critical step in our process that improves code quality and empowers teams to build better software together.

When we do code reviews, we take a look at each other's work and give feedback. We can suggest different ways of doing things, point out potential problems, and make sure that the code is easy to read and maintain.

Well-written PRs enhance our Git history, making it easier to troubleshoot and build upon existing code by providing historical context for changes.

Of course, code reviews help us to catch bugs and vulnerabilities before they cause any trouble. This can save us a lot of time and headaches in the long run.

### So you’re writing a pull request ...

#### Before soliciting reviews

- Follow the PR template if available. Be sure to link the Jira ticket. Write the kind of PR description you would want to read. Explain technical decisions so reviewers have an idea of your thought process or where you think additional context may be useful.
- Tag reviewers as soon as the PR is made. Leave the PR in a draft state until you’re ready for reviewers to take a look. If you’d like thoughts prior to being code complete, let reviewers know that you’re looking for early feedback, not a full review.
- If tagging reviewers outside of your team, be sure to include links (whether in the Jira ticket or on the PR itself) to supporting research docs, product briefs, etc. so the reviewer can easily gather adequate context about the change.
- Add screenshots, example API calls, etc. to the PR when they can help illustrate the problem or solution.
- Add detailed testing instructions with test user accounts (when applicable), so reviewers can assist with testing and QA.
- Review your own code to check for errors and leave helpful comments for your reviewers if needed.
- Ensure tests are added for new code and all tests are passing.
- Important Note: Many of our repos contain auto-tagging for certain teams. To ensure a team is not tagged for formal review before things are ready, be sure to use the “Draft” PR state as you’re wrapping things up.

#### Who should review my code?

- Code reviews aren’t meant to be personal so do your best not to take them personally. Think of them as their attempt to help you, the codebase, and Spring Health.
- Respond to all comments, even if you disagree (emojis can work, too!).
- Explain your decision if you're not making a suggested change. If there is feedback you cannot address but a follow up ticket feels valuable, please comment and include the ticket number in the code + let the reviewer know you will address afterwards.
- Request a re-review after addressing all feedback. This will send a notification to the reviewer to let them know it’s ready for another look.
- If a reviewer took time to leave comments on the PR, consider an approval necessary unless the reviewer states their comments are non-blocking.
- Re-request reviews after significant changes, even if an approval has already been granted.
- When your PR is approved and ready to merge, do so as soon as possible. Merging a PR quickly after approval helps to keep the codebase up-to-date, potentially unblocks other work, and reduces the chances of merge conflicts.

#### So you were tagged on a pull request …

- If you don’t have time to review the PR within 1 business day, reach out to the person that wrote the PR and let them know. They may be fine to wait, but this will give them the opportunity to find a different reviewer if need be.
- If you do have time to review the PR, do so as soon as possible without interrupting a focused task. Code reviews are part of our job as much as writing code, so adequate time should be budgeted each day.
- If a team tag was used and multiple engineers from the team were assigned, work out amongst the team who will take on the review.
- **Pro tip:** You can use [this handy link](https://github.com/pulls/review-requested) to view all open PRs that you’re tagged on at any given time.

#### So you’re reviewing a pull request ...

- Read the description! The PR author took the time to explain the context of their work, so you should take the time to understand it prior to reviewing the code. If you feel inadequate context was provided, reach out to the PR author.
- Make sure to review every line of code you’ve been asked to review (yes, also the tests). If only planning to review a portion of the PR due to your areas of expertise, note that in your review so the author can get full review coverage.
- Utilize an ephemeral environment (if available) or pull the changes locally to assist with testing and QA to ensure the code works as intended.
- Review for functionality, design, complexity, testing, and naming.
- Leave comments expressing suggestions or concerns, but be kind and constructive. Avoid providing explicit solutions (aka writing code) when possible. If making minor syntactical suggestions that involve code, use the “suggested change” functionality built into Github to make the suggestions easy to implement.
- Prefix with [Nit], [Blocking], [Non-Blocking], [Design], etc. so the PR author has a clear idea of the priority of your suggestions.
- If you see something great in the PR, comment on this too!
- Read comments from other reviewers and respond when appropriate.
- Advocate for changes you believe will improve the code, but be willing to compromise.
- If you’ve identified a blocking issue, select the “Request changes” option when submitting your review. This is a standard and recommended practice, and it shouldn’t be viewed as negative by the reviewer or author.

#### What happens when we disagree?

- First and foremost, technical facts and data overrule opinions and personal preferences.
- Seek consensus, but allow yourself to disagree and commit to move things forward when necessary.
- Stay polite and acknowledge that you hear one another, even though you disagree.
- When consensus is difficult to achieve, talk via Slack or Zoom to work things out more efficiently (but do record the results of your talk in the PR for future readers).

# Release

Outline of a high level overview of release process: 

- Perform a bug hunt as a team prior to launch, ensuring all types of customers and users are tested through all work flows.
- Deployment steps: release code, include any work around feature flagging, internal release, validation in prod, coordinate w/ Product, etc.

# Post-Release

- monitoring
- communication w/stakeholders (data, product, etc)

# Jira Workflow Tips

Jira is the primary tool for tracking work, ensuring visibility, and aligning team efforts. Effective Jira management keeps the board accurate, helps identify blockers early, and enables seamless collaboration. A daily cadence ensures that tasks are up-to-date and reflects the reality of work being done, which is crucial for team alignment and efficient execution.

This document provides strategies for incorporating Jira management into your daily routine. It emphasizes updating tickets in real-time, reviewing your board at the start and end of each day, and leveraging tools like notifications and dashboards. These practices will help maintain clarity, improve prioritization, and keep everyone aligned on project progress.

> 🗒️ These tips and strategies are intended as guidance to help maintain clear communication, accurate task tracking, and alignment within the team. They are not prescriptive rules. You’re encouraged to adapt these suggestions to your personal workflow as long as they support the broader goals of keeping Jira up-to-date, reflecting the current status of tasks, and providing visibility to the team. If your current approach is effective and meets these objectives, feel free to stick with it!

## Start Your Day with Jira

- Begin each day by reviewing your assigned tickets:
    - Move tickets to the correct status (e.g., “In Progress,” “Blocked”).
    - Check for updates, comments, or new assignments.
- Plan your tasks for the day based on ticket priority. Prioritize getting in flight work to the next step / merged before starting new work.

## Update Tickets as You Work

- Treat ticket updates as part of completing the task.
- If not captured on the ticket, document intermediate steps, such as pull requests or dependencies, to provide visibility.
- Transition tickets as soon as they change states (e.g., from “In Progress” to “Code Review”).

## End-of-Day Check-In

- Before wrapping up your workday, take 5-10 minutes to review your Jira board:
    - Ensure tickets accurately reflect your progress.
    - Tag stakeholders for any needed follow-ups.

## Use Notifications to Stay Current

- Set up Jira notifications or dashboards to highlight updates on tickets you’re responsible for. Check these as part of your routine (e.g., after lunch or between meetings).

## Tools

- The Your Work page via `../jira/your-work` in Jira is a great resource to see everything that is in flight as well as recent activity that may be relevant to you.
- Keep your team's sprint dashboard handy as a great place to get an overall view of what’s going on in the current sprint.