# Project principles
To maintain open communication as we gather additional user feedback, **18F** and the **Technology Transformation Service Team** that is working on the ePermit project would like to share the work we’ve done so far, both in narrative form and as a visual timeline. Our organization’s dedication to agile and user-centered design includes keeping our stakeholders up to date on our progress throughout each engagement; accordingly, we want every level of the Forest Service staff to be aware of what we’re working on and how that relates back to what we heard from you and the public. 

As a reminder, these are four principles that guide our work:

* **Human-centered design:** Our projects are by the people, for the people. We design everything with the end user in mind. We start with user needs and then address stakeholders’ and management’s. Read more in our design method cards.

* **Agile:** We’re iterative, experimental, and failure tolerant. We don't plan two years of development before we start. As we work, we pay careful attention to what succeeds — and what doesn't. We quantify our work with metrics and feedback, which, in turn, informs our thinking and our next round of building. Read more in our agile guide. 

* **Open:** Our projects are designed and built in the open. That means open source, open data, and open APIs. Working transparently helps us develop faster, make better decisions, gather meaningful feedback, provide code for many others to reuse, and keep costs low.

* **Modular contracting:** Modular contracting reduces vendor lock-in, the risk of failure, and the consequences of failure, while enabling continuous competition and allowing your end users to benefit from new software in weeks — not years. It does this by breaking up a massive software project into smaller pieces and issuing multiple smaller, faster, lower-risk solicitations.

We’ve divided our summary into three main sections — parallel permit efforts, special-use permits, and Christmas tree permits — to provide a clearer, high-level view of the work we completed for each thread.

We hope that you find these updates useful; our intent is to highlight how our processes prioritize our users’ needs. We welcome your feedback on how future communication can be [improved.](https://goo.gl/forms/UUNoefP71rJkh3Vr2)  

# Agile Practices

The team: 
- Uses sprint planning to commit to a set of stories achievable within a sprint
- Works to create and abide to a shared definition of done
- Maintains an open project board of in progress, completed and backlog user stories
- Works with the Product Owner to groom and break down user stories as the project permits
- Has an agenda for sprint ceremonies
- Regularly conducts sprint reviews to show working software and any other artifacts and get feedback on these from other team members as well as stakeholders or other interested parties
- Regularly participates in retrospectives

# Delivery process
We apply a subset of the Scaled Agile Framework (SAFe) to guide our program structure, as described in Essential SAFe. We set goals and prioritize work in three month periods called "program increments," or PIs, and practice a number of SAFe rituals around this quarterly cadence.

# WIP Limits
If you see a number after a column name, that's a work-in-progress (WIP) limit. That means we expect to see no more than that number of cards in the column at a time. If you want to move a card right into a column that's already at its WIP limit, first figure out how to help move one of the existing cards out to the right. If the next column is also at its WIP limit, that's your cue to keep working your way over to the right, asking "how can I help?" when you encounter something being worked on for which there's space to move.

In general we use WIP limits to limit how much time and effort we put into refine cards when we haven't got capacity to do them yet, and to limit how many things we're trying to do at once so that we focus on finishing existing work before starting new work. We don't want individuals to be responsible for more than one or two cards in progress at a time, and we like people to collaborate and pair up to get work done, so our WIP limit for cards actually getting development attention is set intentionally low to encourage this.

# Story lifecycle

Stories represent tactical increments of individually-valuable work deliverable by a squad within a single iteration, often an isolated change in functionality aimed at achieving a goal for a particular kind of stakeholder, whether customer, user, or operator/admin. 

Stories progress through these columns:

*Note that Triage and Icebox lists are typically not represented on our kanban boards. This is because those lists tend to get loooooong. By separating them from the board, it remains easy to scroll around a busy board full of stuff you're actually working on soon.* 
- Refining (when they're being refined for implementation)
- Ready (when they're in a shovel-worthy state, just waiting for team capacity to do the work)
- In progress (when someone is actively working on the issue)
- Blocked/waiting (when there's a dependency on someone responding or something happening outside the team)
- Awaiting acceptance (when work is considered complete and awaiting PO review)
- Done (when work warrants demonstration to stakeholders and is awaiting the next sprint review)

# Estimation and tracking

We do not currently estimate individual stories. Rather, we use an upper limit of three days per story – that is, we expect any story we take on to take three or fewer days for an individual team member to finish (so, we can normally finish any given story within a two-week sprint). 

Additionally, we use a "white noise" limit of two hours for various items that come up between issues. That is, if there's something a team member feels we would benefit from taking on, they can just do the work without going through our regular refinement process.

# Project Gitflow and Release Management

* The main repository will be the [18F/fs-open-forest-platform](https://github.com/18f/fs-open-forest-platform).

* The production deployment branch branch will be `18f/master`.

## When the team uses 18F developers:
* New pull requests will be created against the `18F/Dev` branch with the naming scheme `Issue-number-Subject`, unless it is a hot fix.
* A developer will review open PRs against `18F/dev` before merging
* The PO will review what’s on staging moves to “Ready for Master” column upon approval
* When “PO Viewable” column is empty, devs open PR to move to master with light release notes
* The PO will approve any PRS that are from the `18F/dev` to `18F/master` branch
* On PO approval, devs push to master
* Verify on production whenever possible/feasible


## When vendor teams are on board:

* Vendor's will each maintain their own fork of this repository.

* Any submitted code will be merged into `18F/dev`.

* Vendor code will not be considered accepted or **Done** unless:
    * upstream changes from `18f/master` are successfully merged into the the vendor fork,
    * all tests must pass on the [18F's Circle CI](https://circleci.com/gh/18F/fs-permit-platform),
    * merged into `18f/dev` successfully,
    * the Docker installation has been successfully updated,
    * and received acceptance from the Government team upon demo.


