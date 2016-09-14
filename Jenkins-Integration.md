### Demo
http://www.screencast.com/users/codenvy-brad/folders/Default/media/0ef9a76c-0469-4c3f-9b66-a609ef6e6768

###Configuration Information
[Full doc](https://docs.google.com/a/codenvy.com/document/d/1UrD6ocPKJ81ZEuONRHm7ED7yYFnkuI7JhfnYxmQdm74/edit?usp=sharing)

###Source Code
The code for the Jenkins integration is here: https://github.com/codenvy/codenvy/blob/master/plugins/plugin-webhooks/codenvy-plugin-webhooks-base/src/main/java/com/codenvy/plugin/webhooks/connectors/JenkinsConnector.java

This is packaged with the VCS plugin by default.
To configuration line for Jenkins: https://github.com/codenvy/codenvy/blob/master/plugins/plugin-webhooks/codenvy-plugin-webhooks-base/src/test/resources/connectors.properties#L19

- Create the XML that describes the Jenkins job (example here: https://gist.githubusercontent.com/stour/bb9d5d79e7a1d3146627/raw/d188862bd6c3e08b53d43665abaaf725c9dcb8ca/ud-master-job.xml). This XML contains a part that configures the email template that will be sent in case of build failure. 
- Put the email template named html-factory.jelly (used in previous example, content is here: https://gist.github.com/stour/219f30ae3c6aa260ffd5) on the Jenkins server in /var/lib/jenkins/email-templates