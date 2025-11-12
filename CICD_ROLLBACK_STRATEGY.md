AWS Deployment & Rollback Guide

Overview
This document explains the deployment and rollback processes for the frontend application using GitHub Actions and AWS S3.

Deployment Process

1. Trigger

* Deployment workflow runs on push to the `main` branch.

2. Steps

* Checkout: Fetch full repository history including tags.
* Setup Node.js: Install Node.js 20.x.
* Clean: Remove `node_modules` and `package-lock.json`, clean npm cache.
* Install dependencies: `npm install`.
* Build: `npm run build`.
* Get version from package.json: Reads `version` field and stores it in environment variable `VERSION`.
* Get latest Git tag: Fetch tags and determine latest tag `TAG_VERSION`.
* Verify versions match: Ensure `package.json` version matches latest Git tag. If mismatch, deployment is aborted.
* Configure AWS credentials: Set AWS access using GitHub secrets.
* Deploy to S3: Sync `dist/` folder to `s3://<bucket>/$VERSION`.
* Update latest: Copy deployed version to `latest` folder on S3 (optional).
* Track deployed version: Update `version.txt` in S3.
* CloudFront Invalidate: Invalidate cache for all paths to reflect new deployment.

Rollback Process

1. Trigger

* Rollback workflow is triggered manually using `workflow_dispatch` with a `version` input.

2. Steps

* Checkout: Fetch full repository history.
* Set version: Parse input version, remove 'v' prefix if exists, set environment variable `VERSION`.
* Configure AWS credentials: Set AWS access using GitHub secrets.
* Deploy version to production:

  * Remove existing `latest` folder in S3.
  * Copy specified version folder to `latest`.
* Track deployed version: Update `version.txt` in S3.
* CloudFront Invalidate: Invalidate cache for all paths to reflect reverted deployment.

Key Points

* Deployments are only allowed when package.json version matches the latest Git tag.
* Production deployments always update S3 `latest` folder.
* Rollbacks can deploy any previous version by specifying the version (Git tag or folder).
* CloudFront cache invalidation ensures users see the updated version immediately.

Usage

* Deployment: Push to `main` triggers the deployment workflow.
* Rollback: Manually trigger the rollback workflow via GitHub Actions and provide the version to deploy.
