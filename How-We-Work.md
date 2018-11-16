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

- The team will use sprint planning to commit to a set of stories achievable within a sprint.
- The team will work to create and abide to a shared definition of done.
- The team will maintain an open project board of in progress, completed and backlog user stories.
- The team will work with the Product Owner to groom and break down user stories as the project permits.
- The vendor team will provide a scrum master for the agile ceremonies.
- The team will have an agenda for sprint ceremonies.
- The sprint review will show working software and discuss which planned stories were completed and not.
- The TTS team, FS product ownership and vendor will participate in retros together.
- The team will engage in story estimation to ensure that sprint commitments are in line with estimated team velocity which will be reported during sprint review.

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


