# BBB Community Documentation

## Project Overview
A gated boutique documentation site for blockchain researchers and traders.
Built with GitBook. Original: https://docs.bbb.community/

## Stack
- Platform: GitBook (connected to this GitHub repo)
- Format: Markdown (.md files)
- Navigation: SUMMARY.md controls sidebar structure

## Agent Instructions
- To add a new page: create a .md file and add it to SUMMARY.md
- To add a new blockchain suite: create a new folder with README.md + subpages
- Keep content concise, structured, and trader-focused
- Use GitBook syntax for hints/warnings: {% hint style="info" %} ... {% endhint %}
- Images go in .gitbook/assets/

## Content Structure
- Each suite covers: alerts, tracking tools, launch monitoring
- Getting Started covers: Guard (payment), Invitations, Applications, Setup Tips
- Target audience: onchain traders and researchers

## Deploy
Push to main branch → GitBook auto-syncs if connected
