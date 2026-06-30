# Smart Lender Deployment Documentation

## Overview
This document supplements `deployment_steps.md` and provides a practical checklist to deploy the Flask ML app on IBM Cloud.

## Artifacts Required
- `requirements.txt`
- `runtime.txt`
- `Flask/app.py`
- `Flask/rdf.pkl`
- `Flask/scale.pkl`
- `Flask/templates/*`
- `Flask/static/*`

## Cloud Foundry Checklist
1. Create `manifest.yml` in project root.
2. Ensure startup command points to Flask app module.
3. Push app with `ibmcloud cf push`.
4. Validate app URL and inference endpoint behavior.

## Code Engine Checklist
1. Build and push container image.
2. Create app in selected Code Engine project.
3. Set target port to `5000`.
4. Validate service URL and prediction page.

## Post-Deployment Validation
- Home page loads successfully.
- Prediction form validation works.
- Submit returns Approved/Rejected response.
- Model confidence and risk band are visible.
