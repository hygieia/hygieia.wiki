Below are the high level features that are part of Hygieia's Roadmap for the next 6 months.
# 2019 Roadmap  
<details>
<summary>
<b>1) Module Breakout</b>

As part of the 2019 roadmap we will be working to break out each layer of Hygieia into its own repo. This includes the UI, API and each of the collectors. This will help us to better delegate ownership of modules leading to reduced response time for issues and simplifying the ability to build and maintain each module. This also allows users the flexibility to include only needed collectors in their projects.
</summary>



- [ ] UI
- [x] API - [API](https://github.com/Hygieia/api)
- [ ] Audit API
- [x] Core - [hyigiea-core](https://github.com/Hygieia/hygieia-core)
#### Plugins:
- [x] Jenkins - [Jenkins Plugin](https://github.com/Hygieia/hygieia-publisher-jenkins-plugin)

#### Collectors:

* #### Build
    - [ ] Bamboo 
    - [ ] jenkins-codequality 
    - [ ] jenkins-cucumber 
    - [x] jenkins 
    - [x] sonar - [Sonar Collector](https://github.com/Hygieia/hygieia-codequality-sonar-collector)
* #### Artifact
    - [ ] Artifactory
* #### Audit
    - [ ] NFRR
* #### Cloud 
    - [ ] aws
    - [ ] cloudwatch
* #### Cmdb 
    - [ ] hpsm
* #### Deploy 
    - [ ] udeploy
    - [ ] xldeploy
* #### Feature 
    - [ ] gitlab
    - [ ] jira
    - [ ] rally
    - [ ] versionone
* #### Library-policy 
    - [ ] nexus-iq-collector
* #### Misc 
    - [ ] chat-ops
    - [ ] score
* #### Performance 
    - [ ] performance/appdynamics
* #### SCM 
    - [x] bitbucket - [Bitbucket Collector](https://github.com/Hygieia/hygieia-scm-bitbucket-collector)
    - [ ] github-graphql
    - [x] github - [Github Collector](https://github.com/Hygieia/hygieia-scm-github-collector)
    - [ ] gitlab
    - [x] subversion - [Subversion Collector](https://github.com/Hygieia/hygieia-scm-subversion-collector)
* #### Test-results
    - [ ] jira-xray
</details>  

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

