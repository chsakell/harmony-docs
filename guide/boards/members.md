# 👥 Members

Inside a board's view click the **SHARE BOARD** button on right side of the the top bar. The modal will display the current board's members and you will be able to search for users to add more.



<figure><img src="../../.gitbook/assets/board-share.png" alt=""><figcaption><p>Share board</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/board-members.gif" alt=""><figcaption><p>Board members</p></figcaption></figure>

### Roles

Every board member has one of three roles:

| Role | What they can do |
| --- | --- |
| **Admin** | Everything a Member can do, and manage the board's members: add people, change their roles and remove them. |
| **Member** | Read the board and change it: create and move cards, comment, start and complete sprints, and so on. |
| **Observer** | Read the board only. Any change they try is refused. |

The person who creates a board is its first Admin.

{% hint style="info" %}
* Only a board **Admin** can add, remove or change the role of members.
* You can only add people who are already members of the board's workspace. To bring someone new in, ask the workspace creator to add them to the workspace first.
* A board always keeps at least one Admin: the last Admin can be neither removed nor made a Member or Observer. Make someone else Admin first.
{% endhint %}

### Board visibility

A board's visibility decides who else can open it:

| Visibility | Who can open it |
| --- | --- |
| **Private** | Only its members. |
| **Workspace** | Its members, and every member of the workspace, who can change it as Members do. |
| **Public** | Its members; every member of the workspace, as Members; and any other logged-in user, read only. |

A board role always comes first: a workspace member who is an Observer on a Workspace board can only read it. Someone who cannot open a board sees a locked page instead of the board.

Only the people who can open a board find its cards in search.

#### Read next - Cards

{% content-ref url="cards/" %}
[cards](cards/)
{% endcontent-ref %}
