# TinyDOOR system architecture

TinyDOOR is an AI app that makes a personalised 10-page storybook for a child. I worked on it at Door Global as a software engineering intern from November 2025 to February 2026. I was the backend and pipeline lead in a team of 3. The MVP went live.

The code belongs to the company, so it is not here. This repo explains how the system is put together and why. Names and details are simplified.

![High level architecture](assets/high-level-architecture.png)

## The main idea

Making a storybook takes minutes, not seconds. The text and the 10 images are generated in several steps. So one normal request and response does not work.

We split the system into two parts.

- **The Django backend** keeps the stable things: users, login, requests and their status.
- **The Lambda functions** do the slow generation work in the background.

The frontend creates a request and then polls the backend for the status until the book is ready.

## The layers

![Layered architecture](assets/layered-architecture.png)

| Layer | What it does |
|---|---|
| Frontend (Next.js) | The steps the user goes through, uploads, the progress screen, the final pages |
| Async layer (AWS Lambda) | Starts on S3 events. Runs the text generation, the image generation and the final step that collects the results |
| Backend (Django on Elastic Beanstalk) | Cognito login, saving requests, status APIs, upload APIs, callbacks from the Lambdas |
| Storage | PostgreSQL for users and request status. S3 for uploads, half-finished outputs and final images. Cognito for identity |

## How one storybook is made

1. The user fills in the details and uploads photos.
2. The backend saves a request.
3. A file landing in S3 triggers the first Lambda.
4. The Lambdas generate the story text, then the images, page by page. Each output is saved to S3.
5. The last Lambda collects the results and tells the backend the request is complete.
6. The frontend sees the new status on its next poll and shows the book.

There are 6 Lambda functions in the pipeline.

## Timeout recovery

This is the part I designed.

A Lambda can only run for a limited time. Generating 10 images can take longer than that. If the function just dies, the user loses everything and we pay for the same images again.

So every finished page is written to S3 straight away. Before the time runs out, the function stops and starts a new run. The new run reads what is already in S3 and skips the finished pages. S3 works as the memory of the job.

## What I did

- Rebuilt the old MVP backend as a Django service on Elastic Beanstalk with PostgreSQL and Cognito login.
- Helped design the async pipeline with S3 events and the Lambda functions.
- Designed the timeout recovery above.
- Worked in both the frontend and backend repos. I logged 388 hours and had the most contributions across the two repos.

## Trade-offs

- Polling is simple and reliable. But it sends a lot of repeated requests. Push updates would be better later.
- The state lives in three places: the database, S3 and the running Lambdas. This makes bugs harder to trace.
- A chain of Lambdas is harder to debug than one service. We needed better logging than we had.

## What is not in this repo

No company code, prompts, data, endpoints or credentials. The storage layout, function names and status names are not the real ones.
