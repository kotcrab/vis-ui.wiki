This page contains some information on how to do Vis releases and is probably completely irrelevant for you.

VisUI:

1. Change `ui/build.gradle` version: remove SNAPSHOT
2. Check VisUI.version
3. Do gradlew :ui:uploadArchives
4. Do gradlew :ui:closeAndPromoteRepository
5. Update `ui/build.gradle` with next version with SNAPSHOT
6. Update `VisUI.version`
7. Update CHANGES
8. Commit changes
9. Update USL, release to central
9. Update Github Wiki Page
10. Create new release on GitHub
11. Write blog post, update GitHub release
12. PR LibGDX, update IRC topic

VisParent:

1. Remove snapshot from version
2. Do `mvn clean deploy -P release`
3. Set new version with snapshot
4. Commit changes

VisEditor:

1. Update POMs and App.version
2. Disable Jenkins projects: runtime, runtime-gwt, editor-edge
3. Release runtime, runtime-gwt `mvn clean deploy -P release`
4. Commit changes, and build editor new stable and beta
5. Create release on github
5. Update POMs and App.version with new version, update CHANGES, project converters
6. Re enable projects
7. Commit changes
8. Update website, twitter, irc, etc.
