This page contains some information on how to do Vis releases and is probably completely irrelevant for you.

VisUI:

1. Change pom.xml version: remove SNAPSHOT
2. Check `VisUI.version`
3. Do `mvn clean deploy -P release`
4. Go to Sonatype, do release
5. Update pom.xml with next version with SNAPSHOT
6. Update `VisUI.version`
7. Update CHANGES
8. Commit changes
9. Update Github Wiki Page
10. Create new release on GitHub
11. Do new snapshot deploy
12. Write blog post, update GitHub release
12. PR LibGDX

VisParent:

1. Remove snapshot from version
2. Do `mvn clean deploy -P release`
3. Set new version with snapshot
4. Commit changes

VisEditor:

1. Disable Jenkins projects: runtime, editor-edge
1. Update POMs and App.version
2. Do `mvn clean deploy -P release` on runtime
5. Commit changes, and build editor new stable and beta
6. Update POMs and App.version with new version
7. Re enable projects
8. Commit changes
