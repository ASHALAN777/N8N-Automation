# FresherKick -- Automated Job Discovery & Content Publishing Workflow

An n8n automation that discovers fresher and entry-level job listings in
India, filters and enriches them with Gemini, stores them in PostgreSQL,
and sends Telegram approval cards. Approved jobs can be turned into a
short-form video through a GitHub Actions workflow, reviewed in
Telegram, and then published to Blogger and Instagram.

> **Status note:** This README is based on the supplied n8n workflow
> export. The export contains credential placeholders and several
> incomplete API URL/parameter values. Treat this as the documented
> workflow design, not proof that every integration is currently
> production-ready.

## Table of contents

-   [Workflow overview](#workflow-overview)
-   [Main features](#main-features)
-   [Execution schedule](#execution-schedule)
-   [Workflow lifecycle](#workflow-lifecycle)
-   [Services and integrations](#services-and-integrations)
-   [Filtering and AI processing](#filtering-and-ai-processing)
-   [PostgreSQL job states](#postgresql-job-states)
-   [Setup requirements](#setup-requirements)
-   [Configuration checklist](#configuration-checklist)
-   [Important implementation checks](#important-implementation-checks)
-   [Security notes](#security-notes)

## Workflow overview

``` text
Scheduled / Manual Trigger
        |
        v
PostgreSQL: Get previously seen job IDs
        |
        v
OpenWebNinja: Fetch LinkedIn job listings
        |
        v
JavaScript: Deduplicate and filter entry-level jobs
        |
        v
Gemini 2.5 Flash: Analyse job description and create content
        |
        v
JavaScript: Parse AI response and apply final experience filters
        |
        v
PostgreSQL: Save job, caption, summary and Blogger HTML
        |
        v
Telegram: Send job card with Approve / Reject buttons
        |
        +---- Reject ----> Update job status
        |
        +---- Approve ---> Claim job and dispatch GitHub Actions
                                |
                                v
                         Video render workflow
                                |
                                v
                         Callback to n8n webhook
                                |
                                v
                         Save reel URL in PostgreSQL
                                |
                                v
                         Telegram: Send video preview
                                |
                   +------------+------------+
                   |                         |
                 Reject                    Approve
                   |                         |
             Update status             Start publishing
                                             |
                                  +----------+----------+
                                  |                     |
                               Blogger              Instagram
                                  |                     |
                                  +----------+----------+
                                             |
                                             v
                                  Save publishing details
                                             |
                                             v
                                  Telegram success notice
```

## Main features

-   **Scheduled job discovery:** Runs at three configured times each
    day.
-   **Multiple job categories:** Randomly selects from a list of IT,
    data, QA, business, support, HR, sales, marketing, finance and
    operations searches.
-   **India-focused search:** Requests listings posted within the
    previous week.
-   **Duplicate prevention:** Checks previously stored job IDs and
    creates a stable internal ID for each listing.
-   **Entry-level filtering:** Removes senior titles and seniority
    labels and filters out jobs requiring more than three years of
    experience.
-   **AI-assisted enrichment:** Uses Gemini 2.5 Flash to extract
    experience details and prepare a summary, Instagram caption and
    SEO-oriented Blogger HTML.
-   **Human approval:** Sends job details to Telegram with Approve and
    Reject actions.
-   **Automated video hand-off:** Sends approved job details to a GitHub
    Actions workflow to generate a reel.
-   **Second approval step:** Sends the rendered video to Telegram for
    review before publishing.
-   **Multi-platform publishing:** Sends the job post to Blogger and
    creates/publishes an Instagram Reel after approval.
-   **Status tracking:** Stores job processing and publishing states in
    PostgreSQL.
-   **Notifications:** Sends Telegram messages for review, rendering,
    publishing success and selected failures.

## Execution schedule

The Schedule Trigger uses this cron expression:

``` cron
0 9,13,17 * * *
```

This means the workflow is scheduled for **09:00, 13:00 and 17:00**
according to the n8n instance's configured timezone.

A Manual Test trigger is also included for manual execution.

## Workflow lifecycle

### 1. Discover jobs

The workflow reads existing job IDs from PostgreSQL, then calls the
OpenWebNinja LinkedIn search endpoint.

The search configuration in the export includes:

-   Location: India
-   Posting date: previous week
-   Sort: date
-   Pages requested: 2
-   Job details: enabled
-   Search terms: selected randomly from a predefined list of 15 job
    categories

### 2. Filter and deduplicate

The JavaScript filtering node:

-   Skips records without a job ID.
-   Generates a stable internal ID from the source job ID.
-   Skips IDs already returned by the PostgreSQL lookup.
-   Excludes titles containing terms such as Senior, Lead, Manager,
    Principal, Architect, Head, Director, Staff, VP and Chief.
-   Excludes selected seniority labels.
-   Excludes jobs requiring more than 36 months of experience.
-   Skips descriptions shorter than 80 characters.
-   Limits the output to 10 jobs per run.

### 3. Analyse jobs and prepare content

Gemini 2.5 Flash receives the job title, company, location, employment
type, seniority label, application URL and a shortened job description.

The prompt asks Gemini to return structured JSON containing:

-   Minimum required years of experience
-   Whether the role is senior
-   Experience label
-   Short role title
-   Salary, if stated in the listing
-   Four-line job summary
-   Instagram caption
-   Detailed Blogger HTML post

The workflow then parses the response and applies a second
experience/seniority check before saving the job.

### 4. Save and request approval

The job details and generated content are saved to the PostgreSQL
`public.jobs` table.

Telegram sends a job card containing the role, company, location,
experience label, salary, summary and application URL. The message
includes:

-   **Approve:** continue to video generation.
-   **Reject:** mark the job as rejected.

### 5. Generate the reel

When the first approval is received, the workflow claims the job in
PostgreSQL and dispatches the `reel.yml` GitHub Actions workflow in the
configured `reel-maker` repository.

The dispatch passes the job ID, role, company, location, experience
label, a blur setting and the n8n callback URL.

The GitHub workflow is expected to call the n8n webhook when rendering
is complete. The callback handler checks for a job ID and video URL,
then saves the reel URL and moves the job into review.

### 6. Review the video

The workflow sends the rendered video to Telegram with a second set of
approval buttons.

-   **Approve:** begin Blogger and Instagram publishing.
-   **Reject:** mark the job as rejected.

### 7. Publish to Blogger and Instagram

After the second approval:

-   The Blogger request creates a post with job details, labels, an
    application link, generated job content and the rendered video URL.
-   The Instagram flow creates a Reel media container, waits, checks the
    container status, and publishes when the status is `FINISHED`.
-   The workflow retrieves the Instagram permalink and stores the
    Blogger and Instagram publishing details in PostgreSQL.
-   Telegram sends a completion message with the published links.

The export also contains failure-handling branches intended to update
the job status and notify Telegram when selected publishing or dispatch
operations fail.

## Services and integrations

  -----------------------------------------------------------------------
  Service                             Purpose
  ----------------------------------- -----------------------------------
  n8n                                 Workflow orchestration, scheduling,
                                      routing and automation

  OpenWebNinja                        LinkedIn job search data source

  Google Gemini 2.5 Flash             Job description analysis and
                                      content generation

  PostgreSQL                          Job records, deduplication and
                                      workflow status tracking

  Telegram Bot API                    Job approval, video review and
                                      notifications

  GitHub Actions                      Triggering the external
                                      reel-generation workflow

  Blogger API                         Publishing job articles

  Instagram Graph API                 Creating and publishing Instagram
                                      Reels
  -----------------------------------------------------------------------

## Filtering and AI processing

The workflow applies code-based filtering before and after AI analysis.
The initial code filter excludes obvious senior roles and jobs requiring
more than three years of experience. Gemini is instructed to extract
facts from the job listing rather than invent missing details. A second
code node checks the AI output and rejects roles identified as senior or
requiring more than three years.

**Important:** AI-generated job content should be reviewed for accuracy.
The source listing remains the authority for the job title, employer,
location, salary, qualifications, experience and application URL.

## PostgreSQL job states

The workflow export uses the following status values in `public.jobs`:

  -----------------------------------------------------------------------
  Status                              Meaning in the workflow
  ----------------------------------- -----------------------------------
  `new`                               Job saved and awaiting the first
                                      Telegram approval

  `sent`                              Initial Telegram job card sent

  `rendering`                         Approved job claimed for reel
                                      generation

  `review`                            Reel callback received and video
                                      awaiting review

  `posting`                           Second approval received and
                                      publishing started

  `posted`                            Instagram publishing completed and
                                      publishing details saved

  `rejected`                          Job rejected at either approval
                                      stage

  `failed`                            Instagram publishing failure branch
                                      executed
  -----------------------------------------------------------------------

The export references a `public.jobs` table with fields for job details,
generated content, status, reel URL, Blogger post details, Instagram
media details and timestamps. Ensure the database schema matches the
columns used by the SQL nodes.

## Setup requirements

Before activating the workflow, configure:

1.  An n8n instance with Schedule Trigger, Code, HTTP Request,
    PostgreSQL, Telegram Trigger and Wait nodes available.
2.  OpenWebNinja API access.
3.  A Google Gemini API key.
4.  A PostgreSQL database and the required `public.jobs` table.
5.  A Telegram bot and the correct chat ID.
6.  A GitHub repository containing the `reel.yml` Actions workflow.
7.  A secured n8n webhook endpoint for the GitHub render-completion
    callback.
8.  Google OAuth credentials with permission to publish to the target
    Blogger blog.
9.  An eligible Instagram professional account and correctly configured
    Meta Graph API access for Reel publishing.

## Configuration checklist

Use n8n Credentials or environment-backed secrets wherever possible. Do
not commit real tokens, API keys or passwords into the workflow JSON or
this README.

  -----------------------------------------------------------------------
  Configuration                       Where it is used
  ----------------------------------- -----------------------------------
  OpenWebNinja API key                Fetch Jobs HTTP Request

  Gemini API key                      Gemini Read JD HTTP Request

  PostgreSQL credentials              Job lookup, save and status-update
                                      nodes

  Telegram bot token and chat ID      Job cards, callback actions, video
                                      preview and notifications

  GitHub token                        Dispatch GitHub Actions workflow

  GitHub repository and workflow name `Dispatch GitHub` node

  Webhook authentication secret       GitHub render-completion callback

  Google OAuth credentials            Blogger publishing

  Instagram access token and account  Instagram Reel creation, status
  details                             check and publishing

  Blogger blog ID                     `Post to Blogger1` node
  -----------------------------------------------------------------------

## Important implementation checks

The supplied export contains placeholders or incomplete values that must
be corrected and tested before live use:

-   Replace all placeholder API keys, bot tokens, chat IDs and access
    tokens using n8n Credentials or secure configuration.
-   Check the Telegram Bot API URLs. Several exported URL values appear
    incomplete or malformed; the expected Telegram API method paths must
    be configured consistently.
-   Check the Instagram Graph API URLs and required parameters. The
    exported publish URL is incomplete, and some access-token query
    parameters have no configured value.
-   Confirm that the Instagram media container status is polled until it
    is ready, with a sensible retry limit and delay.
-   Confirm that the GitHub callback webhook authentication matches the
    secret/header configured in the GitHub workflow.
-   Verify that the GitHub Actions workflow accepts all dispatch inputs
    used by n8n and calls the expected callback URL.
-   Confirm that the PostgreSQL table has a unique constraint on the job
    identifier used by the `ON CONFLICT` clause.
-   Review the `Get Seen IDs` query and deduplication logic against the
    intended retention policy. The query currently returns IDs for jobs
    whose status is not `new`, plus jobs created in the last hour.
-   Test the full workflow with one sample job before enabling the
    schedule.
-   Verify that Blogger and Instagram publishing succeed independently
    before relying on the final success notification.

## Security notes

-   Never publish API keys, OAuth tokens, bot tokens, database passwords
    or webhook secrets in a public repository.
-   If real credentials were ever included in an exported workflow or
    shared file, rotate them.
-   Restrict webhook access and validate callback payloads before
    updating job records.
-   Use least-privilege credentials for each connected service.
-   Review AI-generated job details before publishing to avoid
    misleading candidates.

## Project summary

This project demonstrates an end-to-end automation pipeline combining
scheduled data collection, API integration, JavaScript filtering,
AI-assisted content generation, PostgreSQL persistence,
human-in-the-loop approvals, GitHub Actions orchestration, and
multi-platform publishing.

It also provides practical opportunities to test API responses, validate
data, inspect workflow states, handle errors and verify that each stage
produces the expected result.
