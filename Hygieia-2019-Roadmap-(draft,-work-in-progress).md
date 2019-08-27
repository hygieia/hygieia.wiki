Below are the high level features that are part of Hygieia's Roadmap for the next 6 months.
# 2019 Roadmap  
<details>
<summary>
<b>1) Module Breakout (Target September 2019)</b>

As part of the 2019 roadmap we will be working to break out each layer of Hygieia into its own repo. This includes the UI, API and each of the collectors. This will help us to better delegate ownership of modules leading to reduced response time for issues and simplifying the ability to build and maintain each module. This also allows users the flexibility to include only needed collectors in their projects.
</summary>



- [ ] UI
- [x] API - [api](https://github.com/Hygieia/api)
- [ ] Audit API
- [x] Core - [hygieia-core](https://github.com/Hygieia/hygieia-core)
#### Plugins:
- [x] Jenkins - [hygieia-publisher-jenkins-plugin](https://github.com/Hygieia/hygieia-publisher-jenkins-plugin)

#### Collectors:

* #### Build
    - [x] Bamboo - [hygieia-build-bamboo-collector](https://github.com/Hygieia/hygieia-build-bamboo-collector)
    - [x] jenkins-codequality - [hygieia-codequality-jenkins-collector](https://github.com/Hygieia/hygieia-codequality-jenkins-collector)
    - [x] jenkins-cucumber - [hygieia-jenkins-cucumber-collector](https://github.com/Hygieia/hygieia-jenkins-cucumber-collector)
    - [x] jenkins - [hygieia-build-jenkins-collector](https://github.com/Hygieia/hygieia-build-jenkins-collector)
    - [x] sonar - [hygieia-codequality-sonar-collector](https://github.com/Hygieia/hygieia-codequality-sonar-collector)
* #### Artifact
    - [x] Artifactory - [hygieia-artifact-artifactory-collector](https://github.com/Hygieia/hygieia-artifact-artifactory-collector)
* #### Audit
    - [x] NFRR - [hygieia-audit-nfrr-collector](https://github.com/Hygieia/hygieia-audit-nfrr-collector)
* #### Cloud 
    - [x] aws - [hygieia-cloud-aws-collector](https://github.com/Hygieia/hygieia-cloud-aws-collector)
    - [x] cloudwatch - [hygieia-cloud-cloudwatch-collector](https://github.com/Hygieia/hygieia-cloud-cloudwatch-collector)
* #### Cmdb 
    - [x] hpsm - [hygieia-cmdb-hpsm-collector](https://github.com/Hygieia/hygieia-cmdb-hpsm-collector)
* #### Deploy 
    - [x] udeploy - [hygieia-deploy-udeploy-collector](https://github.com/Hygieia/hygieia-deploy-udeploy-collector)
    - [x] xldeploy - [hygieia-deploy-xldeploy-collector](https://github.com/Hygieia/hygieia-deploy-xldeploy-collector)
* #### Feature 
    - [x] gitlab - [hygieia-feature-gitlab-collector](https://github.com/Hygieia/hygieia-feature-gitlab-collector)
    - [x] jira - [hygieia-feature-jira-collector](https://github.com/Hygieia/hygieia-feature-jira-collector)
    - [x] rally - [hygieia-feature-rally-collector](https://github.com/Hygieia/hygieia-feature-rally-collector)
    - [x] versionone - [hygieia-feature-versionone-collector](https://github.com/Hygieia/hygieia-feature-versionone-collector)
* #### Library-policy 
    - [x] nexus-iq-collector - [hygieia-oss-nexusiq-collector](https://github.com/Hygieia/hygieia-oss-nexusiq-collector)
* #### Misc 
    - [x] chat-ops - [hygieia-misc-chatops-collector](https://github.com/Hygieia/hygieia-misc-chatops-collector)
    - [x] score - [hygieia-misc-score-collector](https://github.com/Hygieia/hygieia-misc-score-collector)
* #### Performance 
    - [x] performance/appdynamics - [hygieia-perf-appdynamics-collector](https://github.com/Hygieia/hygieia-perf-appdynamics-collector)
* #### SCM 
    - [x] bitbucket - [hygieia-scm-bitbucket-collector](https://github.com/Hygieia/hygieia-scm-bitbucket-collector)
    - [x] github-graphql - [hygieia-scm-github-graphql-collector](https://github.com/Hygieia/hygieia-scm-github-graphql-collector)
    - [x] github - [hygieia-scm-github-collector](https://github.com/Hygieia/hygieia-scm-github-collector)
    - [x] gitlab - [hygieia-scm-gitlab-collector](https://github.com/Hygieia/hygieia-scm-gitlab-collector)
    - [x] subversion - [hygieia-scm-subversion-collector](https://github.com/Hygieia/hygieia-scm-subversion-collector)
* #### Test-results
    - [x] jira-xray - [hygieia-testresults-jiraxray-collector](https://github.com/Hygieia/hygieia-testresults-jiraxray-collector)
</details>  

<br>

<summary>
<b>2) Containerization (Target October 2019)</b>
<details> Docker images build and publish for Hygieia components. </details>
</summary>
<br>

<summary>
<b>3) Spring 5 Upgrade (Target November 2019)</b>
<details> Hygieia platform to be upgraded to use Spring 5 and SpringBoot 2.1 </details>
</summary>
<br>

<summary>
<b>4) Support for other No-SQL DBs (Target December 2019)</b>
<details> Hygieia support for nosql DBs other than Mongo. </details>
</summary>
<br>

***
### Archived Roadmap
<details><summary><b>Archived Roadmap</b></summary>

### 1. Cloud Widget (for AWS for now)
**Configuration**: User will enter Access Key and Secret Key to configure the widget
**View:** 
The widget will display the following:
* Total Number of EC2 instances
* Total Number of EC2 instances that are stopped
* Graph of CPU usage
* Graph of instance ages
* Estimated cost

Detailed view (upon clicking a chart/graph):
* List all EC2 instances along with some details: instance id, image info, age, cpu usage, network i/o, disk i/o etc. Allow the list to be sorted.
* Identify the instances that are stopped and that can be terminated (based on some set rule)
* Identify instances if the root volumes are not encrypted and tagged matching some regular expressions.

### 2. Product Level view
Currently Hygieia displays dashboard for a single "component" (one team, one source repo, one build job etc.). We have received a lot of demand to create a higher level view (call it "Product Level" view) that will display some aggregated data across the "components" that are configured to be a part of a "product". We are still in the design and test mode with this but will publish the first update early 2016.
</details>

