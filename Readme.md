# Automated Node.js Application Deployment using Jenkins CI/CD

##  Introduction

This project demonstrates a complete CI/CD pipeline for deploying a Node.js application from GitHub to a Target Server using Jenkins.

The workflow includes:

-  Setting up CI/CD infrastructure  
-  Hosting the website on a target Ubuntu server  
-  Automatic deployment using GitHub Webhooks  
-  Process management using PM2  

---

##  Architecture Overview
![CI/CD Architecture](images/Architecture.png)

Developer → GitHub → Jenkins Master → Target Server → Live Application  

### 🔹 Server Configuration

| Server | Open Ports | Installed Software |
|--------|------------|-------------------|
| Jenkins Master | 22, 80, 8080 | Java, Jenkins |
| Target Server | 22, 80, 3000 | Java, Node.js, npm, PM2 |

- Port 8080 → Jenkins Web UI  
- Port 3000 → Node.js Application  
- Port 22 → SSH  
- Port 80 → HTTP  

![images](images/instances.png)


---

##  Step 1: Jenkins Master Setup (Ubuntu)

### 1️ SSH into Jenkins Master


ssh ubuntu@< jenkins-master-public-ip >


### 2️ Install Java


sudo apt update
sudo apt install openjdk-17-jdk -y


### 3️ Install Jenkins


curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
 | sudo tee
/usr/share/keyrings/jenkins-keyring.asc > /dev/null

echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc]
https://pkg.jenkins.io/debian-stable
 binary/ | sudo tee
/etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update
sudo apt install jenkins -y


### 4️ Access Jenkins

Open browser:


http://< jenkins-master-public-ip >:8080

![images](images/Screenshot%202026-02-26%20165510.png)


### 5️ Unlock Jenkins


sudo cat /var/lib/jenkins/secrets/initialAdminPassword


- Install Suggested Plugins  
- Create Admin User  

---

## Required Jenkins Plugins

If not already installed, ensure:

-  Git Plugin  
-  Pipeline Plugin  
-  SSH Agent Plugin  

 The SSH Agent Plugin is required because your pipeline uses:


sshagent([SSH_CREDENTIAL])


If this plugin is missing, the pipeline will fail.

Install from:

Manage Jenkins → Plugins → Available Plugins → Search "SSH Agent"

---

## Step 2: Target Server Setup (Ubuntu)

### 1️ SSH into Target Server


ssh ubuntu@< target-server-public-ip >


### 2️ Install Node.js & npm


sudo apt update
sudo apt install nodejs npm -y


### 3️ Install PM2 (Global)


sudo npm install -g pm2


PM2 is used to:

- Keep app running  
- Restart automatically if crashed  
- Run app in background  

![images](images/target_node_installation.png)
---

## Step 3: Configure SSH Credentials in Jenkins

Since both servers use the same key pair:

Go to:

Manage Jenkins → Credentials → Global  

Add Credentials:

- Kind: SSH Username with Private Key  
- ID: Virginia  
- Username: ubuntu  
- Private Key: Paste your .pem key  

---

## Step 4: Application Code

### app.js


const express = require('express');
const app = express();
const port = 3000;

app.get('/', (req, res) => {
res.send('Hello from jenkins, added webhook, this is the sixth version of node');
});

app.listen(port, () => {
console.log(App listening at http://localhost:${port});
});


---

## Step 5: Jenkins Pipeline (Jenkinsfile)


pipeline {
agent any

environment {
    SERVER_IP      = '172.31.2.172'
    SSH_CREDENTIAL = 'Virginia'
    REPO_URL       = 'https://github.com/pratik-ghondage/node-js-app-CICD.git'
    BRANCH         = 'master'
    REMOTE_USER    = 'ubuntu'
    REMOTE_PATH    = '/home/ubuntu/node-app'
}

stages {
    stage('Clone Repository') {
        steps {
            git branch: "${BRANCH}", url: "${REPO_URL}"
        }
    }

    stage('Upload Files to target-server') {
        steps {
            sshagent([SSH_CREDENTIAL]) {
                sh """
                    ssh -o StrictHostKeyChecking=no ${REMOTE_USER}@${SERVER_IP} 'mkdir -p ${REMOTE_PATH}'
                    scp -o StrictHostKeyChecking=no -r * ${REMOTE_USER}@${SERVER_IP}:${REMOTE_PATH}/
                """
            }
        }
    }

    stage('Install Dependencies & Start App on the target server') {
        steps {
            sshagent([SSH_CREDENTIAL]) {
                sh """
                    ssh -o StrictHostKeyChecking=no ${REMOTE_USER}@${SERVER_IP} '
                        cd ${REMOTE_PATH} && npm install && pm2 start app.js --name node-app || pm2 restart node-app
                    '
                """
            }
        }
    }
}

post {
    success {
        echo '✅ Application deployed successfully!'
    }
    failure {
        echo '❌ Deployment failed.'
    }
}

}


---

## Step 6: Create Jenkins Pipeline Job

- Click New Item  
- Name: node-cicd-pipeline  
- Select: Pipeline  

Under Pipeline:

- Definition: Pipeline script from SCM  
- SCM: Git  
- Repository URL:  


https://github.com/pratik-ghondage/node-js-app-CICD.git


- Branch: */master  
- Script Path: Jenkinsfile  

Click Save → Build Now  

Build should be successful.

---

## Step 7: Enable Automatic Deployment (Webhook)

### 1️ Configure GitHub Webhook

Go to:

GitHub Repo → Settings → Webhooks → Add Webhook  

Payload URL:


http://< jenkins-master-public-ip >:8080/github-webhook/


Content type:


application/json


Select:

Just the push event  

---

### 2️ Configure Jenkins Trigger

Go to:

Job → Configure → Build Triggers  

Enable:

GitHub hook trigger for GITScm polling  

Save.
---

![images](images/output_before%20changes.png)

## Step 8: Test Automatic Deployment

Modify code:


res.send('Hello from jenkins, added webhook, this is the sixth version of node');


Push to GitHub:


git add .
git commit -m "Updated to sixth version"
git push origin master


- Jenkins automatically triggered  
- Pipeline executed  
- Target server updated  
- Changes reflected on port 3000  

---

##  Access the Application

Open:


http://< target-server-public-ip >:3000

![images](images/output_after_changes.png)

---

## - Final Workflow

Code Change → Git Push → GitHub Webhook →  
Jenkins Trigger → Build →  
SSH to Target → Deploy →  
PM2 Restart → Live Application Updated  

---

## - Project Outcome

- Fully automated CI/CD pipeline  
- Secure SSH-based deployment  
- Zero manual deployment steps  
- Production-ready Node.js hosting  
- Webhook-based automatic build trigger  

---

## 🏆 Conclusion

This project successfully demonstrates a complete DevOps CI/CD pipeline using:

- Jenkins  
- GitHub  
- Ubuntu Servers  
- Node.js  
- PM2  
- SSH-based secure deployment  


Any new push to GitHub automatically updates the live application without manual intervention.
