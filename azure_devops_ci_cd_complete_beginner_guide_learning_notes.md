# 🚀 Azure DevOps CI/CD Complete Beginner Guide & Learning Notes

**Project:** React YouTube Clone (`rajveer-youtube-clone`)

**Goal:** Automatically build and deploy a React application from a local computer to a live website on Azure Cloud using Azure DevOps—and then clean up the cloud resources afterward to avoid unnecessary billing.

---

## 1. How Does This Entire System Work? (Explained Simply)

Imagine you built a website (React YouTube Clone) on your laptop. Now you want anyone in the world to open it on the internet, and whenever you update your code, you want the live website to update automatically.

To make this happen, we used 4 main components:

1. **Local Computer (Your Laptop/PC):** Where you write code and run `git push`.
2. **Azure Repos (Your Code Cupboard):** A safe place inside Azure DevOps where your code is stored online.
3. **Azure Pipelines (The Automatic Factory):** As soon as you run `git push`, this factory wakes up automatically, builds your React code, and packs it into a `.zip` file.
4. **Azure Web App (The Live Showroom):** The hosting space on Azure Portal where your packaged website runs live on the internet for users to visit.

---

## 2. Step-by-Step: What We Did and Why

### Step 1: Setting Up Hosting Space on Azure Portal (Infrastructure Setup)

Before pushing our website online, we prepared a place for it to live on Azure Portal:

* **Resource Group (`rg-youtube-clone`):**
  * **What is it?** Think of it like a folder or a box.
  * **Why did we create it?** So that all resources belonging to this project (the Web App, App Service Plan, etc.) stay organized in one box. The biggest advantage is that when we finish practicing, deleting this single box deletes everything inside it at once.
* **App Service Plan (`F1` Free $\rightarrow$ `B1` Basic):**
  * **What is it?** This is the computing power (CPU and RAM) behind your website.
  * **Why did we upgrade it?** We started on the Free (`F1`) tier, which has a strict daily usage limit. Repeated deployments and restarts exhausted the free daily quota, so we scaled up to **Basic (`B1`)** so the app could run smoothly without interruption.
* **Web App (`rajveer-youtube-clone`) — Linux + Node.js:**
  * **What is it?** The actual live home of your website (`https://rajveer-youtube-clone.azurewebsites.net`).
  * **Why Linux + Node.js?** Because our app is built with React, and compiling/serving React apps requires a **Node.js** runtime environment.

### Step 2: Connecting Azure DevOps to Azure Portal (Service Connection)

* **What we created:** A **Service Connection** named `azure-webapp-connection`.
* **What is it?** A secure "digital key" or bridge between Azure DevOps and Azure Portal.
* **Why is it needed?** Azure DevOps and Azure Portal are two separate systems. When Azure Pipelines tries to send your website to Azure Portal, the Portal asks: *"Do you have permission?"* This Service Connection safely grants permission without hardcoding passwords or secrets into your YAML file.

### Step 3: Build Factory vs. Live Website (A Crucial Concept!)

Beginners often think that writing `ubuntu-latest` and `Node 24.x` inside the YAML file creates the live server where the website runs. **That is not true!** They serve two completely different purposes:

| Feature | Inside YAML (`ubuntu-latest` + `Node 24.x`) | Inside Azure Portal (`rajveer-youtube-clone`) |
| :--- | :--- | :--- |
| **Actual Role** | A **temporary factory (Build Agent)**. It takes your source code, compiles it, and creates a `.zip` package. | Your **permanent showroom (Live Hosting)**. The `.zip` file arrives here, unpacks, and runs live for users. |
| **What happens afterward?** | As soon as the pipeline job finishes, this temporary build machine is destroyed. | It stays running continuously so users can visit the site (until you stop or delete it). |

### Step 4: Why Was `npx serve -s build -l 8080` Needed to Run React Live?

This is the most important lesson from the entire project. Here is how it works in simple terms:

1. **Raw Code vs. Cooked/Ready Code (`npm run build`):**
   * The React code you write on your laptop is like raw ingredients—web browsers (like Chrome) cannot directly understand raw React files.
   * When the pipeline runs `npm run build`, React compiles and bundles everything into ready-to-use files (`index.html`, CSS, JS) inside a folder called **`build/`**.
2. **Why didn't the default `start` script in `package.json` work?**
   * Your `package.json` has `"start": "react-scripts start"`. That command is designed **only for local development on your own laptop**—not for serving a live website on Azure Linux App Service.
3. **What does `npx serve -s build -l 8080` do?**
   * To show the ready files inside the `build/` folder to visitors on the internet, we need a lightweight web server (like a waiter serving food to guests).
   * **`npx`:** Runs a Node tool directly without extra global installation steps.
   * **`serve`:** A fast, lightweight static file server that delivers your files to visitors' browsers.
   * **`-s`:** Single Page Application (SPA) mode—ensures React routes/pages load properly through `index.html` without "Not Found" errors.
   * **`build`:** The folder containing the compiled files to serve.
   * **`-l 8080`:** Listens on port `8080` inside the Linux container.

---

## 3. All Errors We Faced and How We Fixed Them (Troubleshooting Log)

The real learning in DevOps happens when builds turn red and you read the logs to fix them step by step. Here is every error we encountered in chronological order:

### ❌ Error 1: `No package found with specified pattern: .../drop/2.zip`
* **Simple Meaning:** The pipeline created the `.zip` file, but the deployment step couldn't find it because it was looking inside the wrong folder (`drop/`).
* **Fix:** Updated the `package` path in the `AzureWebApp@1` task to `'$(Build.ArtifactStagingDirectory)/$(Build.BuildId).zip'`.

### ❌ Error 2: `Error 403 - This web app is stopped`
* **Simple Meaning:** The Web App was in a stopped state (or cached while stopped), so the browser couldn't open it.
* **Fix:** Went to Azure Portal, started/restarted the Web App, and checked it in a fresh browser session.

### ❌ Error 3: `Quota Exceeded`
* **Simple Meaning:** Repeated test deployments used up the daily free compute quota allowed on the `F1` Free App Service Plan.
* **Fix:** Scaled the App Service Plan up from Free (`F1`) to **Basic (`B1`)**.

### ❌ Error 4: `503 Service Unavailable` (Pipeline Was Green, Yet the Site Didn't Open!)
* **Simple Meaning:** The files arrived at the Web App, but the Linux container didn't know how to serve the static `build/` folder because `package.json` only had the local development script (`react-scripts start`).
* **Fix:** Decided to leave `package.json` untouched and configure a proper production startup command (`npx serve -s build -l 8080`) directly from the pipeline.

### ❌ Error 5: `Script failed with exit code: 2` and `unrecognized arguments: --startup-command`
* **What happened?** We tried adding a separate `AzureCLI@2` task to set the startup command and went through three attempts:
  1. Tried `az webapp config set ... --startup-command "npx serve -s build -l 8080"` $\rightarrow$ **Failed!** (`config set` does not recognize `--startup-command`).
  2. Tried `az webapp update set ...` $\rightarrow$ **Failed!** (The old `set` keyword was accidentally left in the command).
  3. Removed `set` and ran `az webapp update ... --startup-command ...` $\rightarrow$ **Failed again!** (In Azure CLI, the valid flag is `--startup-file`, not `--startup-command`).
* **Final & Cleanest Fix:**
  * Removed the extra `AzureCLI@2` task completely!
  * Passed **`startUpCommand: 'npx serve -s build -l 8080'`** directly inside the built-in **`AzureWebApp@1`** task inputs.
  * The pipeline turned **Green** and the live website loaded immediately! 🎉

---

## 4. Final Working `azure-pipelines.yml`

Here is the complete, working YAML configuration that automated the build and deployment:

```yaml
# Automatically triggers whenever code is pushed to the main branch
trigger:
- main

# Temporary Ubuntu Linux build agent
pool:
  vmImage: ubuntu-latest

# Reusable pipeline variables
variables:
  webAppName: 'rajveer-youtube-clone'
  azureSubscription: 'azure-webapp-connection'

steps:
# 1. Install Node.js 24 on the build agent
- task: NodeTool@0
  inputs:
    versionSpec: '24.x'
  displayName: 'Install Node.js'

# 2. Install dependencies and build the React static files into build/
- script: |
    npm install
    npm run build
  displayName: 'npm install and build'

# 3. Package the project files into a .zip archive
- task: ArchiveFiles@2
  displayName: 'Archive files'
  inputs:
    rootFolderOrFile: '$(System.DefaultWorkingDirectory)'
    includeRootFolder: false
    archiveType: 'zip'
    archiveFile: '$(Build.ArtifactStagingDirectory)/$(Build.BuildId).zip'
    replaceExistingArchive: true

# 4. Publish the .zip archive as a pipeline artifact
- task: PublishBuildArtifacts@1
  displayName: 'Publish Artifact'
  inputs:
    PathtoPublish: '$(Build.ArtifactStagingDirectory)/$(Build.BuildId).zip'
    ArtifactName: 'drop'
    publishLocation: 'Container'

# 5. Deploy the .zip to Azure Web App and set the startup command
- task: AzureWebApp@1
  displayName: 'Deploy to Azure Web App'
  inputs:
    azureSubscription: '$(azureSubscription)'
    appType: 'webAppLinux'
    appName: '$(webAppName)'
    package: '$(Build.ArtifactStagingDirectory)/$(Build.BuildId).zip'
    startUpCommand: 'npx serve -s build -l 8080'
```

---

## 5. Resource Cleanup After Practice (To Avoid Unexpected Billing!)

Once testing and learning are complete, cleaning up cloud resources is essential—especially after scaling up to a paid tier like **Basic (`B1`)**.

### What We Deleted vs. What We Safely Kept

1. **What We Deleted (To Stop Billing):**
   * Deleted the entire **Resource Group (`rg-youtube-clone`)**.
   * Deleting the Resource Group automatically removed both the **Web App (`rajveer-youtube-clone`)** and the **`B1` App Service Plan** inside it.
   * **Verification Check:** Opened both **App Services** and **App Service plans** in Azure Portal and confirmed they show **"No app services to display"** and **"No App Service Plans to display"**.
2. **What We Did Not Delete (And Why):**
   * **Local `azure-pipelines.yml`, Azure Repo, and Azure Pipeline:** No need to delete them. They do not generate compute charges, and the pipeline will not run again unless you push new code to `main` or trigger it manually.
   * **Service Connection (`azure-webapp-connection`):** It is only an authentication link, not a billable server, and can be reused for future projects.
   * **`Visual Studio Online` Resource Group:** Unrelated to our YouTube Clone deployment (system/integration-managed), so it was left untouched.

---

## 6. Golden Rules for Future Reference (Quick Revision)

1. **Don't Panic on Red Builds:** Always open the failed step's **Logs** and read the last 5–10 lines—the exact error message is right there.
2. **React on Linux App Service:** Use `startUpCommand: 'npx serve -s build -l 8080'` inside `AzureWebApp@1` to cleanly serve the `build/` folder generated by `npm run build`.
3. **Billing Safety First:** After finishing a lab, delete your **Resource Group** and double-check **App Service plans** to ensure no paid plan (`B1`, etc.) is left running.