**June 2019**
* Usability testing with special use applicants

**April-May 2019**
* Ongoing engagement with Login.gov and FS cybersecurity to get Login.gov approval

**January-March 2019**
* Pause on project work due to the federal government shutdown

**December 2018**
* Made the decision to delay the pilot launch planned for winter 2019 because we lost access to Login.gov

**November 2018**
* Conducted usability testing with special use administrators and non-commercial group applicants 
 
**August 2018**
* Integrated special uses permitting application with eAuth and Login.gov
* Completed special uses permitting application MVP

**June - August 2018**
* 18F engineering team members complete production-readiness sprints in preparation for beta with Mt. Baker-Snoqualmie Forest

**July 10-13 2018**
* Meetings in Salt Lake City for medium- and long-term planning. Discussed transitioning 18F team members off the project and identifying new resources from around NRM, as well as immediate next steps related to customer service, pilot program evaluation, and coordinating across forests

**May 2018**
* Marcus Sadak joins team as Product Owner for the Special Uses module

**December 2017**
* Updated the intake module with suggestions from 18F’s writing lab

**November 2017**
* Conducted “Wizard of Oz” end-to-end test and discussed findings
* Formally wrapped up intake module

**October 2017**
* Planned the “Wizard of Oz” end-to-end test 
* Based on user research, implemented the following:
  * Application revision history
  * Cancel option for applications
  * Assurance of file uploads before submittal
  * Finding more information on permits more easily
  * A clearer understanding of what advertising materials are necessary
  * Edit access to applications for the public when their application has been put on hold

**September 2017**
* Completed eAuth and Login.gov integration
* Worked on functionality for users to check back on their application after submission and to cancel their application

**August 2017**
* Continued work on Intake module including conducting user testing, and beginning to implement authentication via login.gov

**July 2017**
* Continued work on Intake module including connect the Intake module to the Logic layer API, adding success page to the temp/outfitter guide application, and conducting user testing

**June 2017**
  - Wrapped up work with NCI on the [logic layer API](https://github.com/USDAForestService/fs-open-forest-middlelayer-api) and implemented token-based authentication with NRM SUDS API
  - Recruited additional outfitters and guides for user research
  - Held discussions with NRM to integrate with Cloud.gov services
  - Flexion is still working on the [intake module](https://fs-intake-staging.app.cloud.gov/#/)
     - Their code can be found [here](https://github.com/18F/fs-permit-platform)
     - They’ve added the temporary outfitters and guide form
     - Updated the question wizard
     - Made design changes based on user research

**May 2017**
 - Steven Lammey led the team through a demo of modernized SUDS demo.
 - The team at Criterion 508 began auditing Flexion’s work.
 - We introduced Flexion to various participants including the MBS special use administrators.
 - Laura diligently reviewed the code from both vendor teams, NCI and Flexion. 
 - Laura documented how the NRM provided SUDs API works with the logic layer API that NCI built.
 - Laura tested the NCI logic API against the the NRM SUDs API. 
 - Laura prioritized the three main tasks for NCI to focus on in their final two weeks of work before the end of their period of performance.
 - Colin conducted a review of Flexion’s design deliverables. 
 - Colin provided Flexion with a list of questions to create a “wizard” for the beginning of the permitting experience.  

**April 2017**
 - We awarded the [intake module](https://github.com/USDAForestService/fs-permit-platform) task order in the first week of April.
On April 5th, we awarded the intake module to Flexion, and we held the task order kickoff on 4/17. Flexion has started delivering code on the [application intake module](https://github.com/flexion/fs-intake-module). 
 
 - Our user researcher introduced the Flexion team to the research participants we’d recruited, and shortly afterward the Flexion team started conducting [user research](https://github.com/flexion/fs-intake-module/wiki) on the beta.You can see the work that Flexion has done so far [here](https://fs-intake-staging.app.cloud.gov/#/) and the beta it’s staged on at cloud.gov.
 
 - For the [middle layer API](https://github.com/USDAForestService/fs-middlelayer-api), our developers ran a documentation test to see if folks outside the project could understand the necessary steps to run the API being built. The outcome of this test can be found [here](https://github.com/USDAForestService/fs-middlelayer-api/tree/master/docs). 
 
 - Our team began working with the FS comms team to make sure ePermit is visually consistent with the rest of FS website.
 
 - Finally, with Flexion, we began our user research and [design reviews] (https://github.com/flexion/fs-intake-module#boards?repos=88649019).
 
**March 2017**
 - At the beginning of March, we began evaluating written proposals from vendors and held oral interviews for the intake module. 

**February 2017**
 - We awarded the [middle layer API](https://github.com/USDAForestService/fs-middlelayer-api) task order in the first week of February and began work on the middle layer API to allow data submitted through the future intake to be submitted to SUDS. 
 - The [second module](https://github.com/USDAForestService/bpa-fs-epermit-intake) solicitation was posted publicly on February 15th.

**January 2017**
 - After the holidays, we evaluated the written proposals for the API middle layer and we began oral interviews. 
 - We also decided to stagger the posting of the second intake module as we wanted to give the API developers lead time to build out the foundation, which the intake module vendor will work off of. 
 - We coordinated with NRM developers to ensure that the API meets our needs and will be accessible to the open internet.

**December 2016**
 - The RFQ for the middle layer API to SUDS was posted on December 21st. 
 - Developers at FS NRM began working on an API web service to reduce the onboarding complexity of introducing our middle-layer API vendors to the NRM database configuration. 
 - We drafted the solicitation documents for second module (the public-facing intake module for special use applications) and sent it to our contracting officers. The intake module will allow both noncommercial and commercial special use applicants to submit their applications online.

**November 2016** 
 - Our 18F and TTS staff further polished the prototype after the initial rounds of feedback from users. 
 - In November, we finalized the documents for our middle layer API procurement to build a technical connection to SUDS and began working with our contracting officers in order to get our [Request for Quotation posted](https://github.com/USDAForestService/bpa-fs-epermit-api) publicly. 
 - We held additional outfitters and guide interviews to better understand the needs and expectations of the commercial permitting process (also using the prototype that we built). 

**October 2016**
 - 18F began working on an initial working prototype, hosted on cloud.gov, based on what we heard in our August workshops. Its purpose was to test our initial assumptions about the process. This prototype was quick to build and served as a great minimally viable product to conduct research. 
   - We conducted  interviews where we showed Forest Service staff and permitees  the prototype to gather their thoughts.  We verified an online application would be useful for permittees, but the greatest impact for the FS would be if the online application submissions connected directly to the Special Uses Data System (SUDS). 
 - Based on our user research with Forest Service staff and the public, we knew that connecting to SUDS would be useful, so we started the request for quotation for an API [(Application Program Interface)](https://18f.gsa.gov/2016/04/22/what-is-an-api/). Other members of the team began the acquisition planning process.

**September 2016**
 - After a busy August full of workshops with Forest Service staff, we consolidated the feedback we received to create shareable documents for project stakeholders. 
 - We laid additional groundwork, including allocating necessary staff, to begin work on a non-commercial group use prototype that Colin could use to perform user research with Special Use Administrators and members of the public —mostly outfitters, guides, and non-commercial use permitees. 

**August 2016**
We held a two-day workshop in Everett, WA with the Mt. Baker-Snoqualmie Forest and regional forest staff to get a better understanding of their process and current pain points. 
  - The [workshop readout](https://github.com/USDAForestService/fs-online-permitting/blob/master/docs/special-uses-read-out.pdf) details what we did, what we learned, and our next steps.
  - Here is the [journey map](https://github.com/USDAForestService/fs-online-permitting/blob/master/docs/outfitters-journey-map.png) that came out of the workshop.









 





