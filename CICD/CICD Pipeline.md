## I. Overview
- [[CICD Pipeline]] is an automated workflow used for deploying code from development to production in a fast and reliable way.
	- It is one of the most important platform in [[DevOps]] and in modern software engineering.
- [[CICD Pipeline]] stands for
	- `CI`: **Continuous Integration**
	- `CD`: **Continuous Delivery** or **Continuous Deployment**

| **Definition**             | **Meaning**                                                                            | **Automation level**     | **Usage**                        |
| -------------------------- | -------------------------------------------------------------------------------------- | ------------------------ | -------------------------------- |
| **Continuous Integration** | Automatically build and test when there is new code merged or pushed                   | Automatic build and test | All modern software              |
| **Continuous Delivery**    | Code is always in the *ready to be deployed* state                                     | Deploy preparation phase | Control the release time         |
| **Continuous Deployment**  | All changes must pass all the test cases and then automatically deploy onto production | Complete automation      | Used when we need regular update |
## II. Process
- The main steps in an [[CICD Pipeline]]
	1. Code commit/Pull request
		- Developer push code into [[Git]] ([[GitHub]], [[GitLab]], Bitbucket, ...)
	2. Trigger [[CICD Pipeline]]
	3. Build stage
		- Compiler will build executables (`npm` build, `mvn` package, [[Docker]] build, ...)
	4. Test stages
		- Unit tests
		- Integration tests
		- End-to-end/UI test
		- Security scan (SAST, dependency check)
		- Code quality verification
	5. Artifact creation
		- Create [[Docker]] image, JAR/WAR file, `npm` package and save into registry ([[Docker]] Hub, [[ECR]], Artifact, ...)
	6. Deploy stages
		- Deploy to staging area ([[QA]] environment)
		- Manual approval (if we use **Continuous Delivery**)
		- Automatically deploy to production (**Continuous Deployment**)
	7. Monitoring & Feedback
		- Monitor bugs, metric after deploy (roll back if required)
	```
	Developer → git push / merge → GitHub / GitLab
          ↓ (trigger)
    Lint → Build → Unit Test → Integration Test → E2E Test → Security Scan
          ↓
    Build Docker image → Push to registry
          ↓
    Deploy to Kubernetes / ECS / Vercel / Railway / Render...
          ↓ (auto or manual approval)
    Production
	```
## III. Tools
- The most important tools to create [[CICD Pipeline]], nowadays
	- [[GitHub]] Actions (popular + free)
	- [[GitLab]] CI/CD (strong in available integration)
	- [[Jenkins]] (classic but extremely flexible)
	- CircleCI, [[Azure]] [[DevOps]], BitBucket Pipelines
	- ArgoCD, Flux (GitOps for [[Kubernets]])
	- Vercel, Netlify, Render (used for web/app with very simple frontend)
## IV. Benefits
- The advantages of using [[CICD Pipeline]] in modern software engineering is trivial
	- Early bug detection (right after our commit, not a few weeks later)
	- Reduce time from code finish -> production (a few days -> a few hours)
	- Reduce deploy risk (multi-layer test)
	- Developer is more confident to merge code
	- Can deploy many time a day.