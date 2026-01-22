# CI/CD Using AWS CodePipeline and GitHub

This project demonstrates how to implement a CI/CD pipeline using AWS CodePipeline and GitHub to automate the deployment of a static website.

The objective is to replace a manual deployment process with an automated pipeline that improves speed, consistency, and reliability.

## Project Goal

Implement a CI/CD pipeline so that:
- Website updates are deployed automatically
- Manual deployment errors are reduced
- Code changes are tracked and validated
- Deployment becomes faster and more reliable

## Project Scenario

A team manages a static website, but the manual deployment process is slow and error-prone.  
They need an automated solution that builds and deploys updates whenever changes are made to the source code.

The solution is to use:
- GitHub for source control
- AWS CodePipeline for automation
- Amazon S3 for static website hosting

## Technologies Used

- AWS CodePipeline
- GitHub
- Amazon S3 (Static Website Hosting)
- IAM
- HTML

## Architecture Overview

The solution includes:
- A GitHub repository hosting the website source code
- Branch protection rules to control code changes
- An S3 bucket configured for static website hosting
- An AWS CodePipeline that:
  - Pulls code from GitHub
  - Automatically deploys changes to S3

## Prerequisites

- AWS account
- GitHub account
- Basic understanding of HTML
- Familiarity with CI/CD concepts
- Knowledge of Amazon S3 static website hosting

## Project Steps

### Step 1: Create the GitHub Repository
- Created a GitHub repository to store the website files
- Uploaded the HTML content for the static website
- Set the main branch as the deployment source

### Step 2: Configure Branch Protection
- Added branch protection rules to the main branch
- Required pull requests and approvals before merging
- Enforced review and status checks to prevent unwanted changes

### Step 3: Configure S3 Static Website Hosting
- Created an S3 bucket to host the static website
- Enabled static website hosting
- Verified the website was accessible through the S3 endpoint

### Step 4: Create the CodePipeline
- Created a new AWS CodePipeline
- Selected GitHub as the source provider
- Connected the GitHub repository and branch
- Skipped the build stage for this static site
- Configured S3 as the deployment target

### Step 5: Deploy and Validate
- Successfully deployed the website using the pipeline
- Verified files were automatically transferred from GitHub to S3
- Accessed the website through the browser to confirm deployment

### Step 6: Test Automated Updates
- Modified the website source code in GitHub
- Committed changes to trigger the pipeline
- Confirmed CodePipeline automatically redeployed the updated site
- Verified the changes appeared in the live website

## Results

- CI/CD pipeline successfully deployed a static website
- Website updates were automated through GitHub commits
- Manual deployment steps were eliminated
- Deployment consistency and reliability were improved

## Documentation

A full step-by-step walkthrough of this project, including screenshots, is available on Medium:

**CI/CD Using AWS CodePipeline and GitHub**  
https://medium.com/@labossiere01/ci-cd-using-aws-codepipeline-and-github-f02d259cc1e1

