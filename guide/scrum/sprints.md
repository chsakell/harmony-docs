# 🎯 Sprints

Sprints are the core components of a scrum project's board. The board of a scrum project displays items that has been added to sprints which are in **Active** status.

{% hint style="info" %}
You can have more than one sprint in **Active** status. The board opens on the Active sprint that starts first; sprints without a start date come last, and sprints that start on the same day are ordered by name. The sprint selector lists the Active sprints in the same order.
{% endhint %}

A sprint is **Idle** until it starts, **Active** while it runs and **Completed** at the end. Each status allows different actions:

| Status | Start | Complete | Edit | Delete |
| --- | --- | --- | --- | --- |
| Idle | yes, when it has a start and an end date | no | name, goal and dates | yes |
| Active | no | yes | name, goal and end date; the start date stays once set | no |
| Completed | no | no | name and goal; the dates stay | no |

If someone else changed the sprint after you opened the page, Harmony refuses the action, shows the reason and reloads the page.

<figure><img src="../../.gitbook/assets/sprint-table.png" alt=""><figcaption><p>Sprints</p></figcaption></figure>

### Create a sprint

In the Sprints view of a scrum project, click the CREATE SPRINT button. Give a meaningful name for your sprint, an optional goal and a start/end date range. Click the **Create** button to add the sprint to your project.

<figure><img src="../../.gitbook/assets/create-new-sprint.png" alt=""><figcaption><p>Create new sprint</p></figcaption></figure>

### Start a sprint

In the **Sprints** view, open the menu of an Idle sprint and click **START**. A sprint needs both a start and an end date before it can start: edit it first if a date is missing.

### Delete a sprint

Only an Idle sprint can be deleted. Open its menu in the **Sprints** view, or on the sprint's own page, and click **DELETE**. The confirmation says how many issues will move to the backlog; nothing changes until you confirm. Its issues go to the end of the backlog. Archived issues stay archived, and a retrospective created for the sprint is kept.

### Move issues to backlog

If for some reason you want to move some issues from a sprint to the backlog, you can do this by selecting the issues from the sprint, and click the **Move to backlog** from the **ACTIONS** menu.

<figure><img src="../../.gitbook/assets/move-to-backlog.png" alt=""><figcaption><p>Move to backlog</p></figcaption></figure>

{% hint style="warning" %}
If the sprint that you moved the items from was Active, then the items will also not be visible anymore in the project's board
{% endhint %}

### Sprint Reports - Burndown chart

At any time during the sprint, click the **REPORTS** button to view the burndown chart. You can see the total story points committed to the sprint and the story points remained as well.&#x20;

{% hint style="info" %}
A **burndown chart** shows the amount of work that has been completed in an epic or sprint, and the total work remaining.
{% endhint %}

<figure><img src="../../.gitbook/assets/burndown-report-dark.png" alt=""><figcaption><p>Burndown chart</p></figcaption></figure>

{% hint style="warning" %}
* If you notice that the team consistently finishes work early _(**pink** line will be under the <mark style="color:blue;">blue</mark> one)_, this might be a sign that they aren't committing to enough work during sprint planning.&#x20;
* If they consistently miss their forecast _(**pink** line above the <mark style="color:blue;">blue</mark> one and remaining story points > 0)_, this might be a sign that they've committed to too much work.
{% endhint %}

An overview of the sprint issue types worked on the sprint is also available by clicking the **ISSUES OVERVIEW** tab.

<figure><img src="../../.gitbook/assets/issues-overview-light.png" alt=""><figcaption></figcaption></figure>

### Complete a sprint

When it's time to complete a sprint, open the **Sprints** view, find the Active sprint and click the **COMPLETE** button. If the sprint still has unfinished issues, choose one place for them; **Complete** stays disabled until you do:

1. Move them to an **existing sprint**. The dropdown lists the board's other Idle and Active sprints. The issues go to the end of the board's first TODO or IN PROGRESS list.
2. Move them to the **backlog**. They go to the end of the backlog.
3. Move them to a **new sprint**. Enter its start and end dates; they are pre-filled with today and the length of the sprint you are completing (14 days if that sprint has no dates). Harmony creates the sprint and moves the issues into it.

If every issue is finished, click **Complete** without choosing a destination. Harmony records when the sprint was completed.

<figure><img src="../../.gitbook/assets/complete-sprint.gif" alt=""><figcaption><p>Complete a sprint</p></figcaption></figure>

{% hint style="info" %}
* Unfinished issues are the ones that are not archived and not in a **Done** list. Archived issues and issues in a **Done** list stay in the completed sprint.
* A completed sprint keeps its dates; you can still edit its name and goal.
* While a sprint runs, its start date stays as it is; you can still change its end date.
{% endhint %}

