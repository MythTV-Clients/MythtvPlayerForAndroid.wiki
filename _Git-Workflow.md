### Project workflow using `git`

Branch basics:

Branch | Purpose | Updated By | Related Issue
---- | ---- | ---- | ----|----
master | Current Release | Pull Request | No
develop | Collected features/fixes | Pull Request | No
release/x | Collected features/fixes | Pull Request | Yes
feature/x | One specific feature | ``git push`` or ``merge`` | Yes
bugfix/x | One specific bug fix | ``git push`` or ``merge`` | Yes
quickfix/x | " | ``git push`` or ``merge`` | No

 - ``master`` is always/only updated from ``develop``
 - ``develop`` is always/only updated from ``feature``, ``bugfix`` or ``quickfix``

Release branches collect all work in ``develop`` for release. Pull Request issues 
the release back to ``develop`` and, subsequently, ``master`` for final release.

When commits are added to the above, it is done with a Pull Request
and in addition to updating the branch, external quality tools are
run and the PR will fail if the tools fail.

The ``x`` in the table above will normally reference an entry
on this projects Issues list. E.g. 123-add-new-some-feature-name.