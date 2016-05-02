### Project workflow using `git`

Branch basics:

Branch | Purpose | Updated By | Related Issue
---- | ---- | ---- | ----|----
master | Current Release | Pull Request | No
develop | Collected features/fixes | Pull Request | No
release/x | Collected features/fixes | Pull Request | Yes
feature/x | One specific feature | ``git push`` or ``merge`` | Yes
bugfix/x | One specific bug fix | ``git push`` or ``merge`` | Yes
hotfix/x | " | ``git push`` or ``merge`` | No

 - ``master`` is always/only updated from ``release/TAG`` tags
 - ``develop`` is always/only updated from ``feature``, ``bugfix``, ``release/TAG`` or ``hotfix``

Release branches collect all work in ``develop`` for release. Pull Request issues 
the release back to ``develop`` and, subsequently, ``master`` for final release.

When commits are added to the above, it is done with a Pull Request
and in addition to updating the branch, external quality tools are
run and the PR will fail if the tools fail.

The ``x`` in the table above will normally reference an entry
on this projects Issues list. E.g. 123-add-new-some-feature-name.

## Develop a New Feature
This is the typical steps a developer would take in order to develop a new feature using this workflow.

1. Create a new feature branch from the develop branch

  ``git checkout -b feature/issue_xyz_some_description``

2. Code new feature
  Commit changes to feature branch

  ``git commit -m "fixes #xyz"``

3. Frequently pull in changes from develop branch.

  ``git pull origin develop``

4. Push feature branch to GitHub

  ``git push -u origin feature/issue_xyz_some_description``

5. When work is complete, create a pull request within GitHub to push this to develop branch
6. Code review is performed on the pull request, this might result in comments and additional changes, if so iterate steps 2-4 as needed which will update pull request
7. Automated tests on [travis-ci.org](https://travis-ci.org/MythTV-Clients/MythtvPlayerForAndroid) and coverage reports on [coveralls.io](https://coveralls.io/github/MythTV-Clients/MythtvPlayerForAndroid) must complete successfully
8. Approve pull request as merge to develop branch and deleting the feature branch

## Create a Manual Release
This is the typical steps a developer would take in order to perform a release using this workflow.

1. Create a new release branch from the develop branch

  ``git checkout -b release/issue_xyz_some_description``

2. Perform the release (via gradle) on the release branch
3. Merge the released tag to master branch

  ``git checkout master``

  ``git merge --no-ff <RELEASE TAG NAME>``

4. Merge the released tag to the develop branch - this ensures any last minute release fixes don't get missed in the future releases.

  ``git checkout develop``

  ``git merge --no-ff release/<RELEASE VERSION>``

5. Delete the release branch

  ``git branch -D release/<RELEASE VERSION>``

6. Push all branches and tags to GitHub

  ``git push --all && git push --tags``

## Patch a Production Issue
This is the typical steps a developer would take in order to develop a hotfix for a production issue using this workflow.

1. Create hotfix branch from production tag on master branch from the release tag which the issue affects
2. Code hotfix
3. Commit changes to hotfix branch
4. Push hotfix branch to GitHub
5. Code review is performed on the hotfix branch, this might result in comments and additional changes, if so iterate steps 2-4 as needed which will update pull request
6. Release from hotfix branch merging into master branch
7. Merge hotfix branch to develop branch