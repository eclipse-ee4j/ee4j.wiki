This is a HOWTO guide for releasing the first Eclipse version of projects after transfering them from Java EE. 

## General Workflow

1. Release all projects to OSSRH staging repository. Instructions are below.

2. Apply for release reviews. Instructions are below.

3. When all components are deployed, simultaneous release review will happen.

4. After passing all CTS/TCK tests, all components will be released to Maven Central.

## Releasing a Maven Artifact

1. Create CI/CD release pipeline. Releasing Maven artifacts from EE4J projects must be done using CI/CD pipelines (Maven Nexus plugin). Each EE4J project has OSSRH account associated with it. Maven Nexus plugin must be configured to use the project's OSSRH account. [This article](https://github.com/eclipse-ee4j/jsonp/wiki/JSONP-release-job) described a release job used in JSONP project. Use it as reference or create your version of the release job.

2. Make sure that Eclipse project account has write access on OSSRH to Maven groups it's releasing to. In case of the first release it doesn't. Create a bug in BugZilla listing artifacts you want to deploy and let Eclipse webmaster handle it. See [this bug](https://bugs.eclipse.org/bugs/show_bug.cgi?id=530304) for reference.

3. If components depend on other EE4J components, make sure that the latest deployed to OSSRH staging repository versions are used.

4. Release all components to OSSRH staging repository. We are using EE4J_8 branch for the first Jakarta EE release. The released version should be the project's next version after the Java EE release. For example, it should be version 1.0.1 if the last version released by Oracle is 1.0.

## Release Review

1. Release must be done from EE4J_8 branch. The version in EE4J_8 branch should be the project's next version after the Java EE release. For example, it should be version 1.0.1 if the last version released by Oracle is 1.0.

2. Release must not introduce any API changes.

3. Make sure that all dependencies to other EE4J projects in EE4J_8 branch updated to the latest versions and these dependencies have passed release reviews and released.

4. Make sure project contains NOTICE, LICENSE and CONTRIBUTING files in the repository root. Use Legal Documentation Generator to generate these files if needed.

5. Send an email to project’s mailing list to inform committers about this release and make sure that there are no objections. This email should contain general information about the release and a version number.

6. Create a release record for the project using Create New Release command on specific project page (see https://www.eclipse.org/projects/handbook/#releases-plan for details, https://projects.eclipse.org/projects/ee4j.jsonp/releases/1.1.3 for an example). Make sure that you logged to Eclipse, otherwise you won't see these options.

7. Schedule a review for the release by clicking Schedule a Review for this release link that appears at the top of the release record page.

8. Send notification to emo@eclipse.org by clicking The Eclipse Management Organization link that appears at the top of the release record page after scheduling a review.

9. Submit the IP Log for review by the IP Team using Generate IP Log tool on a specific project page (see https://www.eclipse.org/projects/handbook/#ip-iplog-generator for details). Make sure that you logged to Eclipse, otherwise you won't see these options.

10. Obtain PMC approval by sending request to ee4j-pmc@eclipse.org, feel free to use following template:

```
Dear PMC,
 
I'd like to get approval for the <PROJECT_NAME> <VERSION> release.
The release review docs are available at https://projects.eclipse.org/projects/ee4j.<project_id>/releases/<version>/review

Thanks,
<signature>
```

11. At some point during the process the tracking bug will be created by the Eclipse Foundation. Use to track release review status and provide all information requested by the Eclipse.