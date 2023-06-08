## Overview
<p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" id="docs-internal-guid-51bb4e24-7fff-fd81-9b9e-5c88764be22e"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Given that main is v3, beta is v2, and release stable is v1…</span></p><div dir="ltr" style="margin-left:-8.25pt;" align="left">

What? | Product Manager will | Dev will | Relman will
-- | -- | -- | --
Need to merge a feature/fix to v3 | X | Merge PR to main | X
Need to merge a feature/fix to v2 | X | Merge PR to main, create backport and merge PR to v2 | Ensure PR was merged to main & v2
Need to merge a feature/fix to v1 (pre-release or dot release) | Tag with ‘weekly release’ in jira, notify the developer to create the backports | Merge PR to main, create backport PR to v2 & v1 (you can use mergify with a single command) | Ensure both backports are created & merge them, add  <release tag> to the jira ticket
Something is already tagged “Weekly release” (this is always for a v1 release) | X | Merge PR to main, create backport PR to v2 & v1 | Notify developers to create the backports, ensure both backports are created, & merge them at the appropriate time for the dot release (Decide which dot release .1, .2, etc.)

</div>


## FAQ: 
**What if I forget to backport to one of the branches?**<br>
`Relman will monitor anything going to the release branches (v1 & v2) and ensure the backport is created. They will either create it or ping you on GitHub to create it.`

**What if I forget to backport a release feature?**<br>
`If the PR is tagged by the Product Manager/Dev, Relman will monitor their corresponding release and ping about any tagged PRs with no backport. They will either create it, ping you to create it, or remove the tag.`

**What branch are weekly releases for?**<br>
`Weekly releases are always for the stable release. (In this case v1)`

**How do I backport ?**<br>
`You can backport to one or more branches by using the mergify command.`
> @Mergifyio backport <branch name> <branch name 2>

**Do I need to set someone from relman as a reviewer on my backport for a weekly release (v1)?**<br>
`No.  Relman already looks at the PRs that are targeting the release branch. The PR is most likely expected since it is targeting a weekly release and there is a corresponding Jira ticket. If the PR is not expected, Relman will reach out to ask about it.`


**I created a backport to a release branch for a weekly release (v1), why is my backport PR still open?**<br>
`Relman generally merge PRs closer to the build and release date for a weekly dot release. In the event of an urgent unscheduled release to fix a severe issue, it is preferable to have no other changes already in the release branch that would risk getting a release out.`
	

