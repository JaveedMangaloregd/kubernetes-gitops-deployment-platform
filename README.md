# GitOps Deployment Platform with Argo CD, Helm & Kubernetes

A hands-on GitOps project that deploys and manages a containerized Flask
application on a local Kubernetes cluster using **Argo CD**, **Helm**,
and **Minikube**.

The project demonstrates how Git can act as the source of truth for
Kubernetes deployments, how Argo CD reconciles the live cluster with the
desired configuration, and how common deployment problems can be
investigated and recovered.

> **Environment:** Windows + Ubuntu WSL2, Docker Desktop, Minikube,
> Kubernetes, Helm, Argo CD and GitHub.\
> **Cost:** Designed to run locally; no paid cloud infrastructure is
> required.

------------------------------------------------------------------------

## Table of Contents

-   [Project Overview](#project-overview)
-   [Architecture](#architecture)
-   [Technology Stack](#technology-stack)
-   [Repository Structure](#repository-structure)
-   [GitOps Workflow](#gitops-workflow)
-   [Prerequisites](#prerequisites)
-   [Environment Setup](#environment-setup)
-   [Building and Deploying the
    Application](#building-and-deploying-the-application)
-   [Helm Chart Explained](#helm-chart-explained)
-   [Argo CD Configuration](#argo-cd-configuration)
-   [Verification and Access](#verification-and-access)
-   [GitOps Capabilities](#gitops-capabilities)
-   [Troubleshooting Guide](#troubleshooting-guide)
-   [Useful Commands](#useful-commands)
-   [Security and Cost Notes](#security-and-cost-notes)
-   [Learning Outcomes](#learning-outcomes)

------------------------------------------------------------------------

## Project Overview

In a traditional deployment workflow, engineers may manually apply
Kubernetes manifests whenever an application changes. This project uses
a GitOps workflow instead.

GitHub stores the desired deployment configuration. Argo CD monitors the
configured repository, compares the desired configuration with the live
Kubernetes cluster, and synchronizes changes according to the
application's sync policy.

A sample Flask application is packaged as a Docker image and deployed to
Kubernetes using a Helm chart.

### Objectives

-   Containerize a Flask application with Docker.
-   Deploy the application to Kubernetes using Helm.
-   Connect Argo CD to a GitHub repository.
-   Configure automated synchronization.
-   Understand desired state versus live state.
-   Demonstrate self-healing and pruning.
-   Troubleshoot common Kubernetes and GitOps failures.
-   Keep deployment configuration version-controlled and reproducible.

------------------------------------------------------------------------

## Architecture

``` text
                  Developer
                      |
                      | Update code / Helm configuration
                      v
               GitHub Repository
                (Source of Truth)
                      |
                      | Argo CD monitors Git
                      v
                   Argo CD
              (GitOps Controller)
                      |
                      | Reads Helm chart and values
                      v
                    Helm
             (Renders Kubernetes YAML)
                      |
                      | Desired resources
                      v
              Kubernetes Cluster
                  (Minikube)
                      |
               +------+------+
               |             |
               v             v
           Deployment      Service
               |             |
               v             |
          Flask Pods <-------+
               |
               v
         Flask Application
```

### Component responsibilities

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  Developer                           Updates application code or
                                      deployment configuration.

  GitHub                              Stores the version-controlled
                                      desired configuration.

  Argo CD                             Monitors Git and reconciles
                                      Kubernetes with the desired state.

  Helm                                Packages application configuration
                                      and renders Kubernetes manifests.

  Minikube                            Provides the local Kubernetes
                                      cluster.

  Kubernetes Deployment               Maintains the requested number of
                                      application replicas.

  Kubernetes Service                  Provides network access to
                                      application Pods.

  Flask                               Runs the sample web application.
  -----------------------------------------------------------------------

### CI versus CD

Argo CD handles continuous delivery to Kubernetes. **Argo CD does not
build Docker images.**

Image building is a separate CI responsibility, usually handled by
Jenkins, GitHub Actions, or another build system. In this local learning
project, the image is built separately and loaded into the Minikube
profile.

------------------------------------------------------------------------

## Technology Stack

  Technology       Purpose
  ---------------- -------------------------------------------------
  Ubuntu on WSL2   Linux development environment
  Docker           Containerization
  Minikube         Local Kubernetes cluster
  Kubernetes       Container orchestration
  kubectl          Kubernetes administration
  Helm             Kubernetes application packaging and templating
  Argo CD          GitOps continuous delivery
  Git              Version control
  GitHub           Remote repository and source of truth
  Python / Flask   Sample application

------------------------------------------------------------------------

## Repository Structure

The repository separates application code, Helm configuration, Argo CD
configuration and documentation.

``` text
project-7-gitops/
│
├── application/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
│
├── helm/
│   └── flask-app/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│           ├── _helpers.tpl
│           ├── deployment.yaml
│           └── service.yaml
│
├── argocd/
│   └── application.yaml
│
├── docs/
│   ├── architecture.md
│   └── troubleshooting.md
│
├── screenshots/
├── .gitignore
└── README.md
```

> Keep this structure synchronized with the actual files in the
> repository. Optional documentation or screenshot files may be added as
> the project evolves.

### Directory explanation

-   `application/` -- Flask source code, Python dependencies and
    Dockerfile.
-   `helm/flask-app/` -- Helm chart used to render Kubernetes resources.
-   `helm/flask-app/values.yaml` -- Configurable values such as image,
    replica count and service settings.
-   `helm/flask-app/templates/` -- Kubernetes resource templates.
-   `argocd/application.yaml` -- Argo CD Application definition:
    repository, branch, chart path, destination and sync policy.
-   `docs/` -- Additional architecture and troubleshooting
    documentation.
-   `screenshots/` -- Optional screenshots of the Argo CD dashboard and
    Kubernetes resources.

------------------------------------------------------------------------

## GitOps Workflow

The Git repository represents the desired state of the application.

A typical change follows this process:

1.  Update the application code or Helm configuration.
2.  Validate the Helm chart locally.
3.  Commit and push the change to GitHub.
4.  Argo CD detects the new repository revision.
5.  Argo CD renders the Helm chart.
6.  Argo CD compares the rendered resources with the live cluster.
7.  Argo CD synchronizes the resources according to the configured
    policy.
8.  Kubernetes reconciles the resources and maintains the requested
    state.

### Desired state versus live state

-   **Desired state:** What the Git repository declares.
-   **Live state:** What is currently running in Kubernetes.

Argo CD compares these states. If they differ, the Application may
become `OutOfSync` until the difference is synchronized or otherwise
reconciled.

### Example: changing replica count

If `values.yaml` contains:

``` yaml
replicaCount: 4
```

Changing it to `2` and pushing the commit updates the desired state.
Argo CD detects the change and updates the Kubernetes Deployment.
Kubernetes then adjusts the number of Pods.

------------------------------------------------------------------------

## Prerequisites

Install or configure:

-   Windows with WSL2.
-   Ubuntu distribution in WSL2.
-   Docker Desktop with WSL integration enabled.
-   Minikube.
-   kubectl.
-   Helm.
-   Git and a GitHub account.

Verify the tools:

``` bash
docker --version
docker compose version
kubectl version --client
minikube version
helm version
git --version
```

This project uses a dedicated Minikube profile:

``` text
gitops-cluster
```

Keeping a separate profile helps isolate this project from other
Kubernetes exercises.

------------------------------------------------------------------------

## Environment Setup

### 1. Start the Project 7 cluster

``` bash
minikube start -p gitops-cluster
```

Verify:

``` bash
minikube status -p gitops-cluster
kubectl get nodes
```

If kubectl is using another context:

``` bash
kubectl config use-context gitops-cluster
kubectl config current-context
```

### 2. Check the application namespace

The application namespace is:

``` text
project7
```

Check whether it exists:

``` bash
kubectl get namespace project7
```

The Argo CD Application can create the destination namespace when
configured with the `CreateNamespace=true` sync option.

### 3. Check Argo CD

Argo CD is installed in the `argocd` namespace.

``` bash
kubectl get namespace argocd
kubectl get pods -n argocd
```

Wait for the required Argo CD components to become ready before
connecting the repository.

### 4. Access the Argo CD dashboard

Run:

``` bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open this address in a browser:

``` text
https://localhost:8080
```

Keep the port-forward command running while using the dashboard. Accept
the local certificate warning if prompted.

If port 8080 is already occupied, use another local port:

``` bash
kubectl port-forward svc/argocd-server -n argocd 8081:443
```

Then open `https://localhost:8081`.

------------------------------------------------------------------------

## Building and Deploying the Application

### 1. Build the Docker image

From the project root:

``` bash
docker build -t project7-flask:v2 ./application
```

Verify the image:

``` bash
docker images
```

### 2. Load the image into Minikube

``` bash
minikube image load project7-flask:v2 -p gitops-cluster
```

Verify:

``` bash
minikube image ls -p gitops-cluster
```

The Helm values should reference the same image repository and tag:

``` yaml
image:
  repository: project7-flask
  tag: v2
  pullPolicy: IfNotPresent
```

`IfNotPresent` allows Kubernetes to use an image already available
locally rather than always attempting to pull it from a remote registry.

### 3. Validate the Helm chart

Run:

``` bash
helm lint helm/flask-app
helm template project7-flask helm/flask-app
```

`helm lint` checks the chart for common problems. `helm template`
renders the templates into Kubernetes YAML so the output can be
inspected before deployment.

### 4. Configure the Argo CD Application

The Application manifest is stored at:

``` text
argocd/application.yaml
```

It identifies:

-   The GitHub repository URL.
-   The branch to monitor.
-   The Helm chart path.
-   The destination Kubernetes cluster.
-   The destination namespace.
-   The synchronization policy.

The source and destination configuration follows this pattern:

``` yaml
spec:
  source:
    repoURL: https://github.com/<GITHUB_USER>/<REPOSITORY>.git
    targetRevision: main
    path: helm/flask-app
  destination:
    server: https://kubernetes.default.svc
    namespace: project7
```

The actual `argocd/application.yaml` in this repository is
authoritative. Retain its configured repository URL and other settings.

### 5. Automated synchronization policy

The project uses an automated sync policy similar to:

``` yaml
syncPolicy:
  automated:
    prune: true
    selfHeal: true
  syncOptions:
    - CreateNamespace=true
```

  -----------------------------------------------------------------------
  Setting                             Meaning
  ----------------------------------- -----------------------------------
  Automated sync                      Applies detected Git changes
                                      automatically.

  Prune                               Deletes managed resources removed
                                      from the desired configuration.

  Self-heal                           Corrects live changes that drift
                                      from the desired state.

  CreateNamespace                     Creates the destination namespace
                                      if it does not exist.
  -----------------------------------------------------------------------

Apply the Application manifest:

``` bash
kubectl apply -f argocd/application.yaml
```

**Why apply it directly?** The configured Argo CD source path monitors
`helm/flask-app`, not the `argocd/` directory. Changes to
`argocd/application.yaml` therefore need to be applied to Kubernetes
directly unless management of that manifest is configured separately.

### 6. Check synchronization

``` bash
kubectl get applications -n argocd
kubectl describe application project7-flask -n argocd
```

The target state is:

-   Sync status: `Synced`
-   Health status: `Healthy`

------------------------------------------------------------------------

## Helm Chart Explained

Helm packages Kubernetes resources into a reusable chart.

### `Chart.yaml`

Contains chart metadata, such as the chart name, version and
description.

### `values.yaml`

Contains configurable values used by templates. For example:

``` yaml
replicaCount: 4

image:
  repository: project7-flask
  tag: v2
  pullPolicy: IfNotPresent
```

Templates reference these values so configuration can be changed without
duplicating complete Kubernetes manifests.

### `templates/deployment.yaml`

Defines the Kubernetes Deployment, including:

-   Number of replicas.
-   Container image.
-   Container port.
-   Health probes.
-   Pod configuration.

### `templates/service.yaml`

Defines how the application is exposed inside the cluster and, depending
on the configured Service type, how it can be accessed externally.

### Useful Helm commands

``` bash
helm lint helm/flask-app
helm template project7-flask helm/flask-app
helm show values helm/flask-app
```

This project focuses on practical Helm chart usage and basic templating
rather than advanced Helm development.

------------------------------------------------------------------------

## Argo CD Configuration

The Argo CD Application is named:

``` text
project7-flask
```

It monitors the GitHub repository and the chart path:

``` text
helm/flask-app
```

It deploys into:

``` text
Namespace: project7
```

Useful commands:

``` bash
kubectl get applications -n argocd
kubectl describe application project7-flask -n argocd
kubectl get pods -n argocd
```

To request a hard refresh of the Application's repository state:

``` bash
kubectl annotate application project7-flask \
  -n argocd argocd.argoproj.io/refresh=hard --overwrite
```

A hard refresh requests a fresh comparison against the repository. It
does not fix an invalid configuration; the underlying problem still
needs to be corrected.

------------------------------------------------------------------------

## Verification and Access

### Check Kubernetes resources

``` bash
kubectl get all -n project7
kubectl get deployments -n project7
kubectl get pods -n project7
kubectl get services -n project7
```

### Inspect a Pod

``` bash
kubectl describe pod <POD_NAME> -n project7
```

### Read application logs

``` bash
kubectl logs <POD_NAME> -n project7
```

For a container that has restarted:

``` bash
kubectl logs <POD_NAME> -n project7 --previous
```

### Access the Flask application

First find the Service port:

``` bash
kubectl get svc -n project7
```

Forward a local port to the Service's actual port:

``` bash
kubectl port-forward svc/project7-flask -n project7 8081:<SERVICE_PORT>
```

Replace `<SERVICE_PORT>` with the port shown by `kubectl get svc`.

In another terminal, test:

``` bash
curl http://localhost:8081/
curl http://localhost:8081/health
```

------------------------------------------------------------------------

## GitOps Capabilities

The project demonstrates or provides practical exercises for these
workflows:

  -----------------------------------------------------------------------
  Capability                          What it demonstrates
  ----------------------------------- -----------------------------------
  Automated synchronization           Git changes can be deployed
                                      automatically.

  Replica scaling                     Changing `replicaCount` in Helm
                                      values changes the Deployment.

  Self-healing                        Manual changes to managed resources
                                      can be corrected by Argo CD.

  Pruning                             Removing a managed resource from
                                      Git can remove it from Kubernetes.

  Image failure recovery              An invalid image reference can
                                      cause `ImagePullBackOff`;
                                      correcting the Git configuration
                                      restores the desired image.

  Container failure diagnosis         A process that repeatedly exits can
                                      result in `CrashLoopBackOff`.

  Readiness probe diagnosis           A failing health endpoint can leave
                                      a running container unready.

  Manual synchronization              Automated sync can be disabled
                                      temporarily and changes
                                      synchronized manually.

  Git rollback                        A Git revert creates a new commit
                                      that restores an earlier
                                      configuration.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## Troubleshooting Guide

Use the commands below to investigate common failures. Always inspect
Pod events and logs instead of assuming the cause from the status alone.

### 1. ImagePullBackOff / ErrImagePull

**Meaning:** Kubernetes cannot obtain the specified container image.

**Common causes:**

-   Incorrect image repository or tag.
-   Image does not exist in the registry.
-   Registry authentication problem.
-   Network or proxy issue.
-   Local image was not loaded into the correct Minikube profile.

**Diagnosis:**

``` bash
kubectl get pods -n project7
kubectl describe pod <POD_NAME> -n project7
kubectl describe deployment project7-flask -n project7
```

Look in the Pod Events section for `ErrImagePull` or `ImagePullBackOff`.

**Resolution:**

1.  Check the image repository and tag in `helm/flask-app/values.yaml`.
2.  Confirm that the image exists in the registry or local Minikube
    image store.
3.  If using a local image, load it into the correct Minikube profile.
4.  Commit and push the corrected configuration.
5.  Allow Argo CD to synchronize the corrected state.

For a local image:

``` bash
minikube image load project7-flask:v2 -p gitops-cluster
```

### 2. CrashLoopBackOff

**Meaning:** The container starts but repeatedly exits. Kubernetes
restarts it, and repeated failures lead to `CrashLoopBackOff`.

**Common causes:**

-   Application startup error.
-   Incorrect container command or entrypoint.
-   Missing configuration.
-   Missing dependency.
-   Application process exits with a non-zero status.

**Diagnosis:**

``` bash
kubectl get pods -n project7
kubectl describe pod <POD_NAME> -n project7
kubectl logs <POD_NAME> -n project7
kubectl logs <POD_NAME> -n project7 --previous
```

Check the container state, last termination reason, exit code, restart
count, logs and Pod events.

**Resolution:** Correct the application or container configuration in
the source repository, validate the Helm chart, and push the fix. Let
Argo CD synchronize the corrected configuration.

### 3. Readiness Probe Failure

**Meaning:** The container may be running, but Kubernetes does not
consider the Pod ready to receive traffic.

**Common causes:**

-   Incorrect health-check path.
-   Incorrect port.
-   Application has not finished starting.
-   Application is not responding successfully.

**Diagnosis:**

``` bash
kubectl get pods -n project7
kubectl describe pod <POD_NAME> -n project7
```

Look for `Readiness probe failed` in the Events section.

**Resolution:** Check that the readiness probe uses the correct
application endpoint and port. The configured Flask health endpoint for
this project is:

``` text
/health
```

Correct the Helm template, commit and push the change.

### 4. Helm Template or Chart Validation Failure

**Meaning:** The chart may contain invalid template syntax, malformed
YAML or configuration problems.

**Diagnosis:**

``` bash
helm lint helm/flask-app
helm template project7-flask helm/flask-app
```

**Resolution:**

-   Check YAML indentation and structure.
-   Check Helm template expressions.
-   Verify that values referenced by templates exist.
-   Run both validation commands again before pushing.

### 5. Application OutOfSync

**Meaning:** The desired state in Git and the live Kubernetes state
differ.

**Diagnosis:**

``` bash
kubectl get applications -n argocd
kubectl describe application project7-flask -n argocd
```

**Resolution:**

-   Check the latest Git commit.
-   Verify the monitored branch and chart path.
-   Inspect the differences in the Argo CD dashboard.
-   Synchronize the application if appropriate.

If automated sync is enabled, Argo CD should normally synchronize
detected changes automatically.

### 6. Application Degraded

**Meaning:** One or more managed resources are not healthy.

**Diagnosis:**

``` bash
kubectl get all -n project7
kubectl get pods -n project7
kubectl get events -n project7 --sort-by=.metadata.creationTimestamp
```

Inspect failing resources with `kubectl describe` and `kubectl logs`.

**Resolution:** Identify and correct the underlying Kubernetes or
application problem. Verify that the Application returns to `Healthy`
after recovery.

### 7. Argo CD Dashboard Not Accessible

**Diagnosis:**

``` bash
kubectl get pods -n argocd
kubectl get svc -n argocd
```

Check that the Argo CD server Pod and Service exist.

**Resolution:** Restart the local port-forward:

``` bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open `https://localhost:8080`. If the local port is occupied, use
another port such as `8081:443`.

### 8. Minikube Cluster Not Running

**Diagnosis:**

``` bash
minikube status -p gitops-cluster
kubectl get nodes
```

**Resolution:**

``` bash
minikube start -p gitops-cluster
kubectl config use-context gitops-cluster
```

### 9. Service Not Accessible

**Diagnosis:**

``` bash
kubectl get pods -n project7
kubectl get svc -n project7
kubectl describe svc project7-flask -n project7
```

Check that Pods are ready and the Service selector matches the Pod
labels.

**Resolution:** Verify the Service port, target port, Pod labels and
application listening port. Use port-forwarding to test local access.

### 10. Git Revert / Rollback

**Meaning:** A faulty configuration change can be reversed by creating a
new Git commit that reverts the original commit.

**Commands:**

``` bash
git log --oneline -10
git revert <COMMIT_HASH>
git push origin main
```

Argo CD can detect the new commit and synchronize the reverted desired
state.

------------------------------------------------------------------------

## Useful Commands

### Minikube

``` bash
minikube status -p gitops-cluster
minikube start -p gitops-cluster
minikube stop -p gitops-cluster
minikube image ls -p gitops-cluster
```

### Kubernetes

``` bash
kubectl get nodes
kubectl get all -n project7
kubectl get pods -n project7 -o wide
kubectl get deployments -n project7
kubectl get services -n project7
kubectl get events -n project7 --sort-by=.metadata.creationTimestamp
kubectl describe pod <POD_NAME> -n project7
kubectl logs <POD_NAME> -n project7
kubectl logs <POD_NAME> -n project7 --previous
```

### Helm

``` bash
helm lint helm/flask-app
helm template project7-flask helm/flask-app
helm show values helm/flask-app
```

### Argo CD

``` bash
kubectl get applications -n argocd
kubectl describe application project7-flask -n argocd
kubectl get pods -n argocd
kubectl get svc -n argocd
```

### Git

``` bash
git status
git diff
git log --oneline -10
git add .
git commit -m "Describe the change"
git push origin main
git revert <COMMIT_HASH>
```

------------------------------------------------------------------------

## Security and Cost Notes

-   This project is intended for local learning with Minikube and Docker
    Desktop.
-   No paid cloud infrastructure is required for the described setup.
-   Do not commit passwords, access tokens, private keys, kubeconfig
    files or other credentials.
-   Do not commit a real `.env` file containing secrets.
-   Use `.gitignore` to exclude local and sensitive files.
-   The local image and Minikube profile must be available when starting
    the application.
-   Stop the cluster when it is not in use:

``` bash
minikube stop -p gitops-cluster
```

Stopping the cluster preserves its resources for a later session. It is
different from deleting the cluster.

------------------------------------------------------------------------

## Learning Outcomes

Through this project, I practiced:

-   Building and managing a containerized application.
-   Deploying workloads to a local Kubernetes cluster.
-   Creating and validating Helm charts.
-   Connecting Argo CD to a GitHub repository.
-   Implementing a GitOps deployment workflow.
-   Understanding desired state and live state.
-   Configuring automated synchronization, self-healing and pruning.
-   Troubleshooting image-pull failures, container restarts and
    readiness checks.
-   Investigating Pods through descriptions, events and logs.
-   Recovering deployments through version-controlled Git changes.

------------------------------------------------------------------------

## Repository

**GitHub:**
[project-7-gitops-platform](https://github.com/JaveedMangaloregd/project-7-gitops-platform)

------------------------------------------------------------------------

## Final Note

This repository demonstrates a local GitOps deployment workflow and the
interaction between Git, Helm, Argo CD and Kubernetes. It is designed as
a practical learning and portfolio project.
