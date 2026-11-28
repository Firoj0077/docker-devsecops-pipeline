# End-to-End DevSecOps CI/CD Pipeline
A Jenkins pipeline that takes a Java web application from source code to a running, monitored deployment. Code quality, security scanning and artifact management are built into every build.

**Tech stack** Jenkins · Maven · SonarQube · Nexus · Docker · Docker Compose · Trivy · New Relic · AWS EC2 · Git/GitHub

---

## Architecture
|---|
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1060 690" font-family="Arial, Helvetica, sans-serif">
  <defs>
    <marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="#37474f"/>
    </marker>
  </defs>

  <rect width="1060" height="690" fill="#ffffff"/>
  <text x="530" y="42" text-anchor="middle" font-size="24" font-weight="bold" fill="#1a237e">DevSecOps CI/CD Pipeline Architecture</text>

  <!-- Developer & GitHub -->
  <rect x="30" y="290" width="130" height="70" rx="10" fill="#e3f2fd" stroke="#1565c0" stroke-width="2"/>
  <text x="95" y="322" text-anchor="middle" font-size="16" font-weight="bold" fill="#0d47a1">Developer</text>
  <text x="95" y="342" text-anchor="middle" font-size="12" fill="#37474f">writes code</text>

  <rect x="200" y="290" width="150" height="70" rx="10" fill="#f5f5f5" stroke="#212121" stroke-width="2"/>
  <text x="275" y="322" text-anchor="middle" font-size="16" font-weight="bold" fill="#212121">GitHub</text>
  <text x="275" y="342" text-anchor="middle" font-size="12" fill="#37474f">source repository</text>

  <!-- AWS cloud -->
  <rect x="380" y="80" width="410" height="590" rx="14" fill="#fff8e1" stroke="#ff9800" stroke-width="2.5" stroke-dasharray="10 6"/>
  <text x="395" y="104" font-size="15" font-weight="bold" fill="#e65100">AWS Cloud</text>

  <!-- SonarQube -->
  <rect x="400" y="120" width="170" height="100" rx="10" fill="#e8f5e9" stroke="#2e7d32" stroke-width="2"/>
  <text x="485" y="155" text-anchor="middle" font-size="15" font-weight="bold" fill="#1b5e20">SonarQube</text>
  <text x="485" y="176" text-anchor="middle" font-size="12" fill="#37474f">code analysis</text>
  <text x="485" y="194" text-anchor="middle" font-size="12" fill="#37474f">+ quality gate</text>

  <!-- Nexus -->
  <rect x="590" y="120" width="170" height="100" rx="10" fill="#ede7f6" stroke="#4527a0" stroke-width="2"/>
  <text x="675" y="155" text-anchor="middle" font-size="15" font-weight="bold" fill="#311b92">Nexus</text>
  <text x="675" y="176" text-anchor="middle" font-size="12" fill="#37474f">artifact repository</text>
  <text x="675" y="194" text-anchor="middle" font-size="12" fill="#37474f">(versioned WAR)</text>

  <!-- EC2 Jenkins & App server -->
  <rect x="400" y="250" width="360" height="400" rx="12" fill="#fffdf7" stroke="#ff9800" stroke-width="2"/>
  <text x="415" y="272" font-size="13" font-weight="bold" fill="#e65100">EC2: Jenkins + App</text>

  <!-- Jenkins pipeline -->
  <rect x="420" y="285" width="320" height="145" rx="10" fill="#ffebee" stroke="#c62828" stroke-width="2"/>
  <text x="580" y="312" text-anchor="middle" font-size="16" font-weight="bold" fill="#b71c1c">Jenkins Pipeline</text>
  <text x="580" y="340" text-anchor="middle" font-size="12.5" fill="#37474f">Checkout → SonarQube → Quality Gate</text>
  <text x="580" y="362" text-anchor="middle" font-size="12.5" fill="#37474f">Nexus upload → Maven build</text>
  <text x="580" y="384" text-anchor="middle" font-size="12.5" fill="#37474f">Docker build → Trivy scan</text>
  <text x="580" y="406" text-anchor="middle" font-size="12.5" fill="#37474f">→ Docker Compose deploy</text>

  <!-- Docker Compose deployment -->
  <rect x="420" y="470" width="320" height="165" rx="10" fill="#e1f5fe" stroke="#0277bd" stroke-width="2"/>
  <text x="580" y="493" text-anchor="middle" font-size="14" font-weight="bold" fill="#01579b">Docker Compose (deployed app)</text>

  <rect x="435" y="505" width="140" height="50" rx="8" fill="#ffffff" stroke="#0277bd" stroke-width="1.5"/>
  <text x="505" y="526" text-anchor="middle" font-size="13" font-weight="bold" fill="#01579b">App container</text>
  <text x="505" y="544" text-anchor="middle" font-size="11.5" fill="#37474f">Tomcat + WAR</text>

  <rect x="600" y="505" width="125" height="50" rx="8" fill="#ffffff" stroke="#0277bd" stroke-width="1.5"/>
  <text x="662" y="526" text-anchor="middle" font-size="13" font-weight="bold" fill="#01579b">DB container</text>
  <text x="662" y="544" text-anchor="middle" font-size="11.5" fill="#37474f">MySQL</text>

  <line x1="577" y1="530" x2="598" y2="530" stroke="#37474f" stroke-width="1.5" marker-start="url(#arr)" marker-end="url(#arr)"/>

  <rect x="435" y="570" width="290" height="45" rx="8" fill="#ffffff" stroke="#00897b" stroke-width="1.5"/>
  <text x="580" y="590" text-anchor="middle" font-size="13" font-weight="bold" fill="#00695c">New Relic Infrastructure Agent</text>
  <text x="580" y="606" text-anchor="middle" font-size="11.5" fill="#37474f">host + container metrics</text>

  <!-- Right column -->
  <rect x="830" y="270" width="200" height="70" rx="10" fill="#fce4ec" stroke="#ad1457" stroke-width="2"/>
  <text x="930" y="300" text-anchor="middle" font-size="15" font-weight="bold" fill="#880e4f">Email</text>
  <text x="930" y="320" text-anchor="middle" font-size="12" fill="#37474f">build status alert</text>

  <rect x="830" y="400" width="200" height="70" rx="10" fill="#f5f5f5" stroke="#455a64" stroke-width="2"/>
  <text x="930" y="430" text-anchor="middle" font-size="15" font-weight="bold" fill="#263238">End User</text>
  <text x="930" y="450" text-anchor="middle" font-size="12" fill="#37474f">browser</text>

  <rect x="830" y="540" width="200" height="70" rx="10" fill="#e0f2f1" stroke="#00897b" stroke-width="2"/>
  <text x="930" y="570" text-anchor="middle" font-size="15" font-weight="bold" fill="#00695c">New Relic Cloud</text>
  <text x="930" y="590" text-anchor="middle" font-size="12" fill="#37474f">dashboards + alerts</text>

  <!-- Arrows -->
  <!-- 1 Developer -> GitHub -->
  <line x1="160" y1="325" x2="198" y2="325" stroke="#37474f" stroke-width="2" marker-end="url(#arr)"/>
  <text x="180" y="315" text-anchor="middle" font-size="11" font-weight="bold" fill="#c62828">1</text>
  <text x="180" y="380" text-anchor="middle" font-size="11" fill="#37474f">git push</text>

  <!-- 2 GitHub -> Jenkins -->
  <line x1="350" y1="325" x2="418" y2="325" stroke="#37474f" stroke-width="2" marker-end="url(#arr)"/>
  <text x="365" y="315" font-size="11" font-weight="bold" fill="#c62828">2</text>
  <text x="275" y="380" text-anchor="middle" font-size="11" fill="#37474f">Jenkins clones code</text>

  <!-- 3 Jenkins <-> SonarQube -->
  <line x1="552" y1="283" x2="552" y2="222" stroke="#37474f" stroke-width="2" marker-start="url(#arr)" marker-end="url(#arr)"/>
  <text x="560" y="240" font-size="11" fill="#37474f"><tspan font-weight="bold" fill="#c62828">3</tspan> scan ⇄ gate</text>

  <!-- 4 Jenkins -> Nexus -->
  <line x1="700" y1="283" x2="700" y2="222" stroke="#37474f" stroke-width="2" marker-end="url(#arr)"/>
  <text x="708" y="240" font-size="11" fill="#37474f"><tspan font-weight="bold" fill="#c62828">4</tspan> upload WAR</text>

  <!-- 5 Jenkins -> Docker Compose -->
  <line x1="580" y1="430" x2="580" y2="468" stroke="#37474f" stroke-width="2" marker-end="url(#arr)"/>
  <text x="590" y="454" font-size="11" fill="#37474f"><tspan font-weight="bold" fill="#c62828">5</tspan> build images, Trivy scan, deploy</text>

  <!-- 6 Jenkins -> Email -->
  <line x1="740" y1="330" x2="828" y2="308" stroke="#37474f" stroke-width="2" marker-end="url(#arr)"/>
  <text x="800" y="300" text-anchor="middle" font-size="11" fill="#37474f"><tspan font-weight="bold" fill="#c62828">6</tspan> status</text>

  <!-- User -> App -->
  <line x1="828" y1="440" x2="742" y2="515" stroke="#37474f" stroke-width="2" marker-end="url(#arr)"/>
  <text x="800" y="495" font-size="11" fill="#37474f">access</text>

  <!-- Agent -> New Relic -->
  <line x1="725" y1="592" x2="828" y2="578" stroke="#00897b" stroke-width="2" stroke-dasharray="6 4" marker-end="url(#arr)"/>
  <text x="790" y="630" text-anchor="middle" font-size="11" fill="#00695c">metrics</text>
</svg>
---

## Pipeline Stages

| Stage | Tool | What it does |
|---|---|---|
| **CleanWs** | Jenkins | Cleans the workspace so every build starts fresh |
| **code** | Git | Clones the source code from GitHub (`master` branch) |
| **CQA** | Maven + SonarQube | Runs static code analysis for bugs, vulnerabilities, code smells and code coverage (JaCoCo) |
| **Quality Gates** | SonarQube webhook | Waits for SonarQube's quality gate result before continuing |
| **Artifact** | Nexus | Uploads the versioned `.war` file to the Nexus repository |
| **Build** | Maven | Packages the application and copies the build output into the Docker build context |
| **APP-Image** | Docker | Builds the application image (Tomcat) and the database image (MySQL) |
| **Image-Scan** | Trivy | Scans both images for OS and library vulnerabilities and saves the reports |
| **Deploy** | Docker Compose | Starts the application and database containers |
| **Post** | Email | Sends the build result (success/failure) by email after every run |

--- 

## Prerequisites

- Jenkins with plugins: Pipeline, Git, Maven Integration, SonarQube Scanner, Nexus Artifact Uploader, Workspace Cleanup, Email Extension
- SonarQube server with a webhook to Jenkins: `http://<jenkins-host>:8080/sonarqube-webhook/`
- Nexus Repository Manager 3 with a hosted Maven repository
- Docker, Docker Compose and Trivy installed on the Jenkins server
- Java 25 and Maven 3.9+

---
### Jenkins configuration

| Setting | Name used in Jenkinsfile |
|---|---|
| Maven installation (Manage Jenkins → Tools) | `maven` |
| SonarQube server (Manage Jenkins → System) | `mysonar` |
| SonarQube token credential | `sona-token` |
| Nexus credential | `nexus` |

---
## How to Run

1. Fork or clone this repository.
2. Configure the tools and credentials listed above in Jenkins.
3. Create a **Pipeline** job → *Pipeline script from SCM* → point it to this repo, branch `master`.
4. Click **Build Now**.
5. After a successful build, open the application at `http://<server-ip>:<app-port>`

---

## Monitoring

The EC2 host and the running Docker containers are monitored with the **New Relic Infrastructure agent**, which runs as a container. It tracks CPU, memory, disk, network and per-container metrics.

--- 

## JenkinsFile
    agent any
    tools{
        maven "maven"
    }
    stages {
        stage('CleanWs') {
            steps {
                cleanWs()
            }
        }
        stage('code'){
            steps{
                git branch: 'master', url: 'https://github.com/Firoj0077/dockerwebapp.git'
            }
        }
        stage('CQA'){
            steps{
                withSonarQubeEnv('mysonar') {
                    sh "mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=Dhoni666"
                }
            }
        }
        stage('Quality Gates'){
            steps{
                script{
                    waitForQualityGate abortPipeline: false, credentialsId: 'sona-token'
                }
            }
        }
        stage('Artifact'){
            steps{
                nexusArtifactUploader artifacts: [[artifactId: 'vprofile', classifier: '', file: 'target/vprofile-v2.war', type: 'war']], credentialsId: 'nexus', groupId: 'com.visualpathit', nexusUrl: '44.222.81.75:8081', nexusVersion: 'nexus3', protocol: 'http', repository: 'myrepo', version: 'v2'
            }
        }
        stage("Build"){
            steps{
                sh 'mvn clean package'
                sh ' cp -r target Docker-app'
            }
        }
        stage("APP-Image"){
            steps{
                sh'docker build -t appimage Docker-app'
                sh'docker build -t dbimage Docker-db'
            }
        }
        stage("Image-Scan"){
            steps{
                sh'trivy image appimage >> appimage-report.txt'
                sh'trivy image dbimage >> dbimage-report.txt'
            }
        }
        stage("Deploy"){
            steps{
                sh'docker-compose up -d'
            }
        }
    }
    
    post {
        always {
            mail(
                to: 'firojsk7781@gmail.com',
                subject: "Pipeline Status",
                body: "${currentBuild.currentResult}: Job ${env.JOB_NAME}\nBuild ${env.BUILD_NUMBER}\nMore info at: ${env.BUILD_URL}"
            )
        }
    }
}

## Results

**Jenkins Stage View**
<img width="959" height="485" alt="Screenshot 2026-11-28 211448" src="https://github.com/user-attachments/assets/fb119dc3-2351-49bf-aae1-414830de4fdf" />

**SonarQube**
<img width="950" height="467" alt="Screenshot 2026-11-28 173525" src="https://github.com/user-attachments/assets/a09a4014-f332-4c24-8d0a-af25738d0a9d" />

**WebApp**
<img width="955" height="535" alt="Screenshot 2026-11-28 203923" src="https://github.com/user-attachments/assets/7c680479-5a0b-4c1d-8001-e670726f2efd" />

<img width="959" height="495" alt="Screenshot 2026-11-28 202924" src="https://github.com/user-attachments/assets/e90568a0-443c-48af-a0b7-1d25a3b87b40" />

**Nexus**
<img width="956" height="505" alt="Screenshot 2026-11-28 204136" src="https://github.com/user-attachments/assets/1edeac0f-0c7f-4030-9412-e940a99d91e2" />

**NewRelic**
<img width="959" height="488" alt="Screenshot 2026-11-28 211329" src="https://github.com/user-attachments/assets/c2b7c08f-dfd9-46a4-a05c-58ba3a1dd83d" />



## Credits

The Java web application source is based on an existing open-source DevOps training project. The CI/CD pipeline, SonarQube/Nexus integration, Docker image scanning, deployment and monitoring setup in this repository were implemented by me.
## Author

**Firoj**: DevOps Engineer
GitHub: [Firoj0077](https://github.com/Firoj0077)


