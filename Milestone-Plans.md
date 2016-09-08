As part of our 6-9 month roadmap, we are restructuring the underlying workspace model to support workspaces with multiple machines, dynamically deployed agents to make base images lighter, virtual file system so editors and IDEs can be notified of changes made by other clients, a new Chefile capability which provides a Vagrant-style workflow for Eclipse Che workspaces (which are 100% compatible with Codenvy), and consolidated support for an underlying database model.

As part of this exercise, we will provide these capabilities into a single 5.0 release targeted for later 2016. We have now started on the milestone train for 5.0 and will continue with various ship-quality milestones until we are satisfied with the usability and can provide migration paths for 4.x workspaces.

##5.0.0-M2
_Milestone Details:_ TBD

_Note:_ This is a pre-GA milestone in the new 5.0 stream. There are model changes in Che 5 that make the milestone builds incompatible with the workspaces of 4.x - see the Milestone Details for more information.

_Primary Goals_
> * New file system watcher / VFS
> * Eclipse Orion 12 editor upgrade


##5.0.0-M1
_Milestone Details:_ TBD

_Note:_ This is a pre-GA milestone in the new 5.0 stream. There are model changes in Che 5 that make the milestone builds incompatible with the workspaces of 4.x - see the Milestone Details for more information.

_Primary Goals_
> * Multi-machine workspaces with YAML syntax
> * Workspace agents to allow any Docker image to work in Che without additional syntax
> * Gitlab integration
> * Che launcher profiles to simplify managing multiple Che configurations on the same machine

##4.7.1
_Milestone Details:_ [https://github.com/codenvy/codenvy/issues/692](https://github.com/codenvy/codenvy/issues/692)

_Primary Goals_
> * Add Bitnami Express 4.13.4 stack and blank project for use with express-generator #2301
> * Bug fixes

##4.7.0
_Milestone Details:_ [https://github.com/codenvy/codenvy/issues/525](https://github.com/codenvy/codenvy/issues/525)

_Primary Goals_
> * Configuration for using Docker and Docker Compose inside Che workspaces
> * Che CLI with profiles to quickly run multiple Che configurations
> * New command macros 

##4.6.0
_Milestone Details:_ TBD

_Primary Goals_
> * New docker image launcher for Che
> * New lighter image for Che based upon alpine