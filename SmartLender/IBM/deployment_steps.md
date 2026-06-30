# IBM Cloud Deployment Steps

This guide provides steps for deploying the "Smart Lender - Loan Eligibility Prediction System" to IBM Cloud (Cloud Foundry / Code Engine).

## Prerequisites
1. IBM Cloud Account.
2. Installed IBM Cloud CLI.
3. Access to Code Engine or Cloud Foundry space.

## Step-by-Step Instructions

1. **Log in to IBM Cloud CLI:**
   ```bash
   ibmcloud login
   ```
   Select your region and resource group.

2. **Target the Cloud Foundry or Code Engine Space:**
   ```bash
   ibmcloud target --cf
   # Or for Code Engine
   ibmcloud ce project select --name <your-project-name>
   ```

3. **Deploy using manifest.yml (for Cloud Foundry):**
   Create a `manifest.yml` file in the root directory:
   ```yaml
   ---
   applications:
   - name: smart-lender
     memory: 512M
     instances: 1
     buildpacks:
     - python_buildpack
     command: gunicorn --bind 0.0.0.0:$PORT Flask.app:app
   ```
   Push the app:
   ```bash
   ibmcloud cf push
   ```

4. **Deploy to IBM Code Engine (as a container):**
   * Build a docker image:
     ```bash
     docker build -t <your-registry>/smart-lender:latest .
     docker push <your-registry>/smart-lender:latest
     ```
   * Deploy the image to Code Engine:
     ```bash
     ibmcloud ce app create --name smart-lender --image <your-registry>/smart-lender:latest --port 5000
     ```

5. **Verify Deployment:**
   Get the URL of the deployed application and verify it loads correctly in a browser.
