<!-- Published from j33pguy/azure-migrate-workshop@f6a26e1bdb1a54f65116452283c6cbbb46153605; edit the versioned source. -->

# TD SYNNEX | Azure Migrate Hyper-V Workshop

**Cloud Enablement Services** · Partner hands-on training

Discover, assess, test and migrate four Hyper-V workloads to Azure, validate the applications and SQL data, and account for all resources at the end. This course uses Hyper-V throughout. The discovery appliance assesses the environment; the replication provider installed on the Hyper-V host moves the VM data.

**Delivery status:** the engineering refresh and rehearsal launcher are merged. Automated code checks pass, but a successful live Azure/Hyper-V rehearsal has not yet been recorded. Use the [instructor release checklist](https://github.com/j33pguy/azure-migrate-workshop/wiki/Instructor-Guide) before partner delivery and keep every participant on the same validated revision.

## Choose your starting point

| You want to… | Start here |
|---|---|
| Prepare to teach the course | [Instructor guide and rehearsal evidence](https://github.com/j33pguy/azure-migrate-workshop/wiki/Instructor-Guide) |
| Run the ordered rehearsal launcher | [Automated rehearsal](https://github.com/j33pguy/azure-migrate-workshop/wiki/Automated-Rehearsal) |
| Follow the lab manually | [Module 0: setup](https://github.com/j33pguy/azure-migrate-workshop/wiki/Module-0-Setup) |
| Understand the host, guests and networks | [Environment](https://github.com/j33pguy/azure-migrate-workshop/wiki/Architecture) |
| Diagnose a failed stage | [Troubleshooting](https://github.com/j33pguy/azure-migrate-workshop/wiki/Troubleshooting) |
| Remove the disposable lab resources | [Cleanup](https://github.com/j33pguy/azure-migrate-workshop/wiki/Cleanup) |

## Work through the course

| Step | Exercise | Evidence of completion |
|---|---|---|
| 0 | [Prepare and deploy](https://github.com/j33pguy/azure-migrate-workshop/wiki/Module-0-Setup) | Five nested VMs and four healthy workloads |
| 1 | [Discover and assess](https://github.com/j33pguy/azure-migrate-workshop/wiki/Module-1-Discovery) | Correct workload inventory and reviewed assessment |
| 2 | [Replicate and test migrate](https://github.com/j33pguy/azure-migrate-workshop/wiki/Module-2-HyperV-Migration) | Healthy replication, workload/network/SQL test results and service-managed test cleanup |
| 3 | [Cut over and accept](https://github.com/j33pguy/azure-migrate-workshop/wiki/Module-3-Stateful-Migration) | Source workloads off, final synchronization, independent SQL comparison and target acceptance |
| 4 | [Compare migration and disaster recovery](https://github.com/j33pguy/azure-migrate-workshop/wiki/Module-4-ASR-Comparison) | Explain the different goals and operating models |
| 5 | [Operate the migrated environment](https://github.com/j33pguy/azure-migrate-workshop/wiki/Module-5-Post-Migration) | Base acceptance/security/cost review; evidence for each included optional exercise |
| Finish | [Clean up](https://github.com/j33pguy/azure-migrate-workshop/wiki/Cleanup) | Deleted resources verified, or retained items assigned an owner and deletion date |

## One launcher, with explicit checkpoints

On a prepared Windows instructor workstation, use `Start-Rehearsal.cmd` from the complete repository checkout. It runs 15 scripted stages and guides you through 13 instructor checkpoints. It saves progress, stops at failures and creates an HTML report. Appliance sign-in, portal migration operations and instructor evidence remain interactive in this version; **Recorded** evidence is distinct from an automated **Passed** result. Read the [launcher walkthrough](https://github.com/j33pguy/azure-migrate-workshop/wiki/Automated-Rehearsal) before starting.

Deployment creates billable resources. Provision before class, measure actual discovery/replication timing in rehearsal, and set a cleanup deadline. VM deallocation alone does not stop every workshop cost.

## Keep the course consistent

These wiki pages are published from versioned repository sources. Their footers identify the source revision; local copies remain with the scripts so rehearsals and downloaded packages work without fetching mutable wiki content. Follow the [maintenance guide](https://github.com/j33pguy/azure-migrate-workshop/wiki/Repository-Maintenance) to update and republish them.

Cloud Enablement Services maintains this personal fork pending a future enterprise transfer. Official logo assets, the support contact and the original Microsoft source attribution still need confirmation. See [branding and ownership](https://github.com/j33pguy/azure-migrate-workshop/wiki/Branding-and-Forking) and [release validation](https://github.com/j33pguy/azure-migrate-workshop/wiki/Release-Validation).

---

[Workshop home](https://github.com/j33pguy/azure-migrate-workshop/wiki) · [Versioned source](https://github.com/j33pguy/azure-migrate-workshop/blob/f6a26e1bdb1a54f65116452283c6cbbb46153605/wiki/Home.md) · Source revision `f6a26e1`
