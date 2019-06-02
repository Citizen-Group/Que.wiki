To keep things standardized, issues follow a templated format. All rows are optional to the issue writer but, any sections that have data should be filled in. Each section gives us an opportunity to capture valuable data, prioritize work and to establish a focus and mindset surrounding the issue. As such, issues should be filled out as best one can. 

_At the bottom of the page is a explanation in detail of what each field should support._

# The Template
Not all fields are mandatory

`**Requested by:**`

`**Part of:**`

`**Prio**`

`**Requires**`

Body Text

`**Implementation:**`

`**Expected results:**`

`**References:**`

***

# Issues Priority
* Low -  1
* Medium low - 2
* Medium - 3
* Medium High - 4
* High - 5
* Critical - 6
* Blocking - 7
* Safety - 8

## Requested by
`**Requested by:**`

Who is the driving force behind the creation of this issue? 
* The choice can be general or specific. 
* Should be directly requested or derived based on other first hand information. 

The objective is to give context and weight to the issue, allowing us to prioritize our work and ensure the work is kept within the scope, context and mindset for that external client.

**Style rules:**
* The field is omitted if the requester is the Citizen Group.
* When there is many requesters, list them in a comma separated list on a single line.

**Common choices:**
- The City of Ottawa
- City Stakeholders
- Community associations 

## Part of
`**Part of:**`

To what general grouping does this issue belong to?

This section is used to give context and weight to the issue. It allows us to show connections and grouping between other issues. Which in turn allows us to prioritize our work and ensure the work is kept within the scope, context and mindset of that project. 

The content should be a rough approximation to an internal grouping or a external grouping of project issues/tasks. Generally, when filling this out just attempt to describe the grouping you think this belongs too. The only rule for this section is to make a firm attempt to reuse existing wording, if there is other members of the issue group.

**Style rules:**
* The field is only omitted if the issue is extremely trivial
* When there is many part of's, list them in a comma separated list on a single line
* Reuse existing wording when possible.

**Common choices:**
- Maint
- Service to the client
- Business and marketing

## Priority
`**Prio:**`

At this moment of time, how much importance is there to get this done right now? 

Priority should be set based on how much urgency we feel, if we had to tackle this issue right now. Priority should be a compound value built with a heavy weighting to what the client thinks, and in the end, it should reflect closely to the clients demands but factor in our road map, current environment and short term development goals. 

This section is used to mostly to prioritize and describe weight. Priority starts at medium and should be lean towards being set lower rather then higher on issues on the fence. A explanation of choices can be found [[here|Issues-Infomation-Center#issues-priority]]

Anything that is being marked Critical or Safety, must be notified to @SirPolaris immediately as it requires an immediate response. Ignoring it can have corporate, financial or life threating consequences.

**Style rules:**
* The field is never omitted unless the issue is extremely trivial
* A issue can only have one priority
* The priority must be from the described list
* If Critical or Safety, an immediate notification must sent to @SirPolaris
* If Blocking inform the team lead in the next meeting.

**Choices:**
* Low
* Medium low
* Medium
* Medium High
* High
* Critical
* Blocking
* Safety

## Requires
`**Requires:**`

Using a `#` tag to a GitHub Issue number, or a phrase. List/Describe the general requirement/issue(s) that need to be completed before this issue can be started.

Use this field to link this issue to blocking issues that this issue depends on for content. A requires informs developers that this issue is part of a grouping and to not approach this subject, in whole, before other the linked aspects are put into place.

**Style rules:**
* The field is omitted when there is no direct prerequisites
* Indirect, loose prerequisites or associated issues are placed in the body comments
* Use text or # tags, separated by commas for lists.

## Body Content
`Clearly-state-what-is-this, why-do-we-need-this-and-what-will-it-fix`

`Additional-background-information`

Use these two lines to describe first in short:
1. What is the problem?
1. Why do we need this feature or to tackle this problem?
1. What is fix, or end objective. What would make this considered done?

Then second to expand on this information as detailed as possible to give readers a strong understanding of what is at hand. Even if this issue is written for yourself, you should write in a tone that gives enough information for anyone to pick up this issue months down the line and address it with the best knowledge we have. Issues give long term context to the work we have done, and at any time can be reprioritized and reassigned. 

Images are excellent tools and can be dragged into the write up.

**Style rules:**
* These fields are erased and have no headers
* The first paragraph/block should be the summary and cover the points mentioned
* The second block and onwards is the additional information.

## Implementation 
`**Implementation:**`

Is a bullet point list of suggestions/directions to the future developer of what you think, is the way/things that are needed to approach this issue.

Use this field to add scope to your issue. The list neatly defines what your thinking and what you think needs to be done. It helps form context and provides a quick overview of all the topics and places this issue seeks to develop with. 

This provides developers a excellent place to determine conflicts and ascertain if a issue has become outdated. It also allows for the review and grouping of overlapping work. It also provides a great refreshing point when a stale issue is revisited months later.

In the event a issue has no implementation, is trivial, is undecided/under discussion or it is unknown as to how the issue could be implemented. This field may be omitted.

**Style rules:**
* This field should only be omitted if the implementation is:
   * Covered by the free text and is one or two steps.
   * The issue is trivial
   * It is unknown to the issue writer how to approach this issue
* Represents the best guessed "How"
* Must be a bullet point list
* Attempts not overlap with expected results


## Expected Results
`**Expected results:** `
Is a defined checkmark list of what all the features/requirements, that required to be delivered to make this issue considered closed.

This list works with implementation, which represents the "how", by providing a clear list of the "what", that is expected/needed/required to make this issue complete. It is written from the perspective of the end result, and doesn't need to focus on the code or the how, we get there - unless that's the purpose of the issue.

This section allow the issue writer to ensure that key features and requirements are not overlooked and are made mandatory to the completion of the issue. This allows the Citizen Group to assure internally and to our stakeholders that key features will not be misinterpreted or lost.

When writing this section with external stake holder requirements try to break up their intent into easy to complete sections, without losing the original intent. The issue itself should be already break down a larger request into a small task. You are now just describing the flavour, and details that must be met to ensure success/compliance to the original idea.

Expected results must be met for an issue to be complete. If a road block arises, a team lead can look reorganizing or removing some expected results to complete the issue. This must be done insuring original intent of the issue writer.

**Style rules:**
* This field can not be omitted, unless:
   * Implementation generally covers what is expected
   * The issue is trivial
* Represents the requirements for closing the issue
* Must be a checkmark list
* Should not overlap with Implementation 

## References
`**References:**`

This field is placed at the bottom of issue to capture any associations any or links to reference data. Mainly used for "see also" or "additional information" data, but can include closely related content to this issue.

The associations should take the form of shortened links or # tags to issues. If the associations are linked in the body text of the issue, it isn't required that they are relinked here. In large issues or for best behavior, linking all mentioned associations here, will aid in lookup and cross referencing. It also allows for a quick single area to check all the issues that might interfere or overlap with this issue. Attempt to use it when possible.  

**Style rules:**
* This field mostly omitted
* Should not contain requires
* Should be shortened links or # tags

