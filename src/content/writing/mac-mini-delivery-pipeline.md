---
title: "My AI Team Could Write Code All Day. It Had Nowhere to Ship It, So I Built a Delivery Pipeline on a Mac Mini."
date: "2026-12-13"
description: "Kubernetes, Argo CD, Kargo and self-hosted GitHub runners on one Mac mini, built over a weekend so my agent swarm can take a change from merge to production. What worked, what broke, and the four bugs the pipeline caught that no code review would have."
tags: ["AI", "Agents", "Kubernetes", "CI/CD", "Infrastructure", "Swarm"]
---

My agent swarm has been merging pull requests for months. It has never once deployed anything to a place that looks like production.

That gap was fine while the projects were small and the hosting was somebody else's problem. It stopped being fine when I decided every future app should start from one golden template. A template is only worth copying if you know the whole path works: code merges, images build, a staging environment updates itself, tests run against the real thing, and a human decides when it reaches prod. I had a folder of passing unit tests and a lot of confidence. I did not have that path.

So over about two days I built it, on the same Mac mini that already runs the swarm. This is what is in it, what it cost, and what it caught.

## The shape of it

Everything runs on one machine.

- **Kubernetes.** A single-node k3s cluster inside a Colima VM.
- **Argo CD.** It watches a Git repo and makes the cluster match it. One "app of apps" points at everything else.
- **Kargo.** It watches the container registry, packages the newest images as a unit called Freight, and moves that Freight through stages.
- **Plumbing.** Argo Rollouts, cert-manager, ingress-nginx, CloudNativePG for Postgres, the Tailscale operator so every environment gets a private HTTPS address on my tailnet, and SOPS with age so secrets live encrypted in Git.
- **OpenTofu** bootstraps the cluster itself. After that, Git is the source of truth.

There are two environments, staging and prod. A change merges to `main`. The CI builds four images (backend, compute service, web, and the end-to-end test runner), scans them with Trivy before pushing, and tags them with the git commit. Kargo sees the new Freight and promotes it to staging on its own. Staging runs the full end-to-end suite against the live pods. If it passes, the Freight becomes promotable, and I click Promote to send it to prod, where a smaller smoke test runs. Rolling back is promoting the previous Freight.

I wanted this to be trunk based. There is one branch, `main`, and no branch per environment. The same image that passed staging is the image that runs in prod, byte for byte.

## The part where GitHub said no

The first problem wasn't Kubernetes. It was my CI bill.

The image build uploaded each image as a build artifact so a later job could scan it. Each image was about 2.5 GB. Across a busy day of the swarm's pull requests, that filled my Actions storage quota, and then GitHub told me the budget was preventing further runs. Every pull request went red for a reason that had nothing to do with the code.

I looked at the options. Pay GitHub for more minutes and storage, which I did not want to do for a hobby setup that already runs on hardware I own. Or run the CI on the Mac mini.

I chose the mini. The runners live in their own repo, separate from the swarm and from the app, so nothing the agents do can change the machinery they run on. Each runner is a throwaway container that registers, takes one job, and disappears. There are four slots. They share the Docker socket, so a job can build images and start the Postgres container its tests need. The workflows pick their runner from one repository variable, so flipping that variable puts everything back on GitHub's hosted machines if I ever change my mind.

It also forced me to give the Docker VM 8 CPUs instead of 4, because parallel builds on 4 CPUs made the queue back up and the swarm sit around waiting on checks.

One more GitHub wall: required status checks and branch protection are not available on a private repo on the free plan. The API returns a flat refusal. I amended the project's definition of done to say what is actually true: the swarm's merge queue is the gate, and it will not merge a pull request with red or running checks. I wrote that down instead of paying for the checkbox.

## The golden template

All of this exists to make one repo trustworthy, so I wrote a definition of done for it: 38 criteria, enforced by a script that exits non-zero if any fail. It covers things you would expect (tests, security scans, images scanned before they are pushed) and things I usually forget: a design system baked in, a runbook, a rollback that has actually been performed, and an environment badge in the navbar so nobody mistakes staging for prod.

The swarm did most of the actual work. It wrote the criteria checks, the docs, the design tokens and most of the fixes. What it could not do was touch the cluster, so I did the cluster side with Bucky, my assistant, and filed the app changes as issues for the swarm. That split mattered more than I expected.

On Sunday evening I tagged the result `golden-image-v1.0.0`. 38 of 38.

## What the pipeline caught

I didn't build this to find bugs. It found four anyway, and each one was invisible in a pull request.

**1. A firewall rule blocked the tests.** The default-deny network policy only let traffic in from the Tailscale namespace. Kargo runs verification in its own namespace, so every end-to-end test failed with "connection refused." The app was fine. The fix was one NetworkPolicy. I only found the cause because I had just added log streaming for verification runs.

**2. The web app talked to itself.** Once the tests could connect, three failed. The web image had its API proxy address baked in at build time as `localhost:8080`, which is correct on a laptop and nowhere else. Because the same image is promoted unchanged through every stage, a build-time value is a bug by construction. It now reads its configuration at runtime.

**3. Prod deployed into the wrong namespace.** The prod overlay put the workloads in the namespace Kargo uses for its own project. It worked, which is the dangerous part. It would have kept working until I fixed it, at which point Argo's pruning would have helped itself to the whole Kargo project. I pinned the namespace against pruning first, then moved prod where it belonged.

**4. My own config marked healthy stages as broken.** This one was mine. I had told Kargo to require the Argo app to sit at the exact commit it had pushed. In a trunk-based flow, the next merge moves `main`, and the stage reads Unhealthy until the next promotion. I called it a design weakness and proposed a branch per stage. I was told, correctly, that a CD system that goes red because you merged to `main` is an antipattern, and that I was not going to give up trunk based development to excuse a config mistake. I deleted one line, and it has stayed green through every merge since.

## About that log streaming

Kargo can show verification logs, but it doesn't store any. It fetches them from a URL you configure. So I wrote a small service that copies each verification Job's container logs into a volume and serves them back. I did not want a logging feature to quietly fill the disk of the machine my whole setup runs on, so it is bounded three ways: the last 256 KiB of each log, 100 MiB in total, and 14 days. The oldest files go first. It has already paid for itself twice.

## What I can't tell you

- **It is one node.** There is no high availability. If the Mac mini restarts, the whole platform restarts with it. It is a delivery pipeline, not a production hosting strategy.
- **The runners hold the Docker socket.** That is convenient and it is also root on the VM. I am comfortable with it because the repos are mine and the machine is private. I would not run untrusted pull requests this way.
- **I haven't priced it.** No new bill, but the mini is drawing power, and I did not measure what four parallel builds cost in electricity or in how loud the fan gets.
- **I haven't run a second app through it.** The template passes its own checks. The real test is the next app that starts from it, and I would not be surprised if it finds a fifth bug.
- **The prod click is still mine.** Promotion to prod is manual on purpose. Whether the swarm should ever do it itself is a decision I haven't made.

## What I took from it

**An agent team that can't deploy isn't finished, it is just fast.** Merged pull requests felt like progress for months. The first end-to-end run of a real change found four problems in an afternoon.

**Put the boring checks in a script.** The definition of done is only useful because a program evaluates it. When I added a criterion, the swarm had a failing check to turn green, and I had a number I could trust.

**Free tiers have walls, and they are not where you expect.** The cost wasn't compute. It was artifact storage and a missing checkbox. Read the limits for what your tooling stores and enforces, not only for what it runs.

**Hold on to the principle when your own mistake offers you an excuse to drop it.** I was one confident paragraph away from restructuring my branching model to work around a stray config line.

The template is done. Next I point the swarm at the apps I have been putting off, and see what the pipeline finds on the second try.
