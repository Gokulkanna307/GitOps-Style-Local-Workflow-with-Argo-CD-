GitOps-Style Local Workflow with Argo CD
Objective

This project demonstrates GitOps in a local Kubernetes environment. You manage deployments using Git and Argo CD, allowing automatic updates when changes are pushed.

Overview

Argo CD monitors a Git repository containing Kubernetes manifests.

Any changes pushed to Git are automatically applied to the cluster.

This workflow helps practice real-world GitOps processes in a safe, local environment.

Steps

Set Up Local Kubernetes – Use Minikube or kind.

Install Argo CD – Deploy Argo CD in your local cluster.

Push Manifests to Git – Store Kubernetes manifests (deployments, services, etc.) in a Git repository.

Connect Argo CD to Git – Argo CD watches the repository and applies changes automatically.

Make Changes – For example, update an image version in your manifest.

Push to Git – Argo CD detects the change and deploys it automatically.

Learning Outcome

Understand GitOps principles and workflows.

Learn how Argo CD integrates with Git to manage Kubernetes deployments.

Practice making and deploying updates automatically.
