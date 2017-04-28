This roadmap is a 6 month forward-looking expectation of what we plan to include in Codenvy. For each roadmap item we indicate whether it is targeted at:
* Users (developers)
* Admins
* White Label Organizations - using Codenvy as the basis for their own products
* Internal - improvements necessary for running our hosted cloud at codenvy.io

Releases occur every two weeks. While working on a current release, we plan the following release. We break the major functionality into epics that have sub-issues that can span many sprints, and sometimes across many releases. We do our best to incorporate all of feature into a single release, but it often requires that we break functionality across multiple release milestones.

The epics and features that roll into a milestone are determined by pull request readiness of the feature at the time a milestone begins. In other words, we only place into a milestone features that are code complete and waiting for master-integration and testing.

# April 2017 Update (Covering April - October)

## Organizations
We will take the team capabilities in Che and expand them to handle the greater demands and nuances of teams and organizations within an enterprise. This involves an increase in the flexibility of the organizational concept as well as set of management features for admins.
- [ ] Teams for onprem [#1900](https://github.com/codenvy/codenvy/issues/1900) and [#1847](https://github.com/codenvy/codenvy/issues/1847)
- [ ] Resources administration for Codenvy's admin [#1902](https://github.com/codenvy/codenvy/issues/1902)
- [ ] Add additional resource controls for organizations [#938](https://github.com/codenvy/codenvy/issues/938)
- [ ] When admin deleted user , user does not receive email [#2080](https://github.com/codenvy/codenvy/issues/2080)
- [ ] Add "resend invitation" option for team member invites [#2010](https://github.com/codenvy/codenvy/issues/2010)
- [ ] Add user details page (for system admin only) [#2005](https://github.com/codenvy/codenvy/issues/2005)
- [ ] Add ability to invite members to organization and suborganization [#1922](https://github.com/codenvy/codenvy/issues/1922)
- [ ] Add ability to create suborganizations for system admin [#1912](https://github.com/codenvy/codenvy/issues/1912)
- [ ] Set workspace RAM limit on workspace creation/details based on team's CAP [#1640](https://github.com/codenvy/codenvy/issues/1640)
- [ ] Allow git preferences to be set locally or for a team [#1509](https://github.com/codenvy/codenvy/issues/1509)


## Codenvy on OpenShift
Porting the Che on OpenShift work to allow multi-tenant and scalable Codenvy to be installed on OpenShift.
- [ ] TBD based on Che implementation

## Housekeeping
A number of items we want to improve with the underlying system.
- [ ] Restore ws-master state after inappropriate shutdown [#1761](https://github.com/codenvy/codenvy/issues/1761)
- [ ] Housekeeping around system license checking modules (Performance impact) [#1738](https://github.com/codenvy/codenvy/issues/1738)
- [ ] Container that hosts agents should mount all the agents from host in dev mode [#1942](https://github.com/codenvy/codenvy/issues/1942)
- [ ] Investigate how to secure swarm to docker nodes communication with certificates [#1797](https://github.com/codenvy/codenvy/issues/1797)
- [ ] Investigate possibility to use zookeper container for Swarm nodes discovery [#1782](https://github.com/codenvy/codenvy/issues/1782)
- [ ] Improve Codenvy Scaling Logic [#1386](https://github.com/codenvy/codenvy/issues/1386)



