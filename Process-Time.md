_Process Time_ - the time from a line change in the code to the deployment of the artefact created by this change to the production environment.

_Artefact_ is a code or a compiled code or a file created from the software engineer's work.

_Production Environment_ is a cloud environment where software is deployed to provide business value to consumers. 

# Tools
https://github.com/data-driven-value-stream/process-time-azure-devops

# Scenarios

## Trunk-Based
Trunk-based development (TBD) is a branching model and methodology for software development where development teams merge every new feature, bug fix, or other code change to one central branch in the version control system. This one branch is called `trunk`, `mainline` or `main`.

### Azure DevOps Example
https://dev.azure.com/worldpwn/process-time/_build?definitionId=2

### Process Time Scenarios 

<img width="1115" alt="image" src="https://github.com/data-driven-value-stream/.github/assets/6351780/dbefef82-99ee-4089-b2a6-998dfec54f40">


## Git Flow
Essentially, Gitflow gives us a set of rules for how to work with individual Git branches by assigning specific roles and defining how they interact. Because it was developed with the project release in mind, it varies widely from project to project and should ideally mirror your own development needs.

Gitflow’s main distinguishing factor is that, instead of making use of a single master branch, it uses multiple branches running in parallel to record your project’s unique history.

### Azure DevOps Example
https://dev.azure.com/worldpwn/process-time/_build?definitionId=3&_a=summary
<img width="586" alt="image" src="https://github.com/data-driven-value-stream/.github/assets/6351780/46333a1d-6a68-45ba-a360-040f773876e2">


### Process Time (successful scenario)
<img width="1235" alt="image" src="https://github.com/data-driven-value-stream/.github/assets/6351780/5feb226e-c9a5-4842-b59f-e6094b48338d">

### Azure DevOps Examples
#### 1
<img width="1176" alt="image" src="https://github.com/data-driven-value-stream/.github/assets/6351780/6949a168-a2d2-4f3b-b015-5a60137bf6b5">
In this example, "run a" is the first run in the `development` environment before "run c", which was the last successful run to `production`.
So, process time will be from the first commit in PR to "run a" to "run b". Everything in between is inventory. 