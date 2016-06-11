This page contains some information on how to do Vis releases and is probably completely irrelevant for you.

VisUI:

1. Change `ui/build.gradle` version: remove SNAPSHOT
2. Check VisUI.version
3. Do `gradlew :ui:uploadArchives`
4. Do `gradlew closeAndPromoteRepository`
5. Update `ui/build.gradle` with next version with SNAPSHOT
6. Update `VisUI.version`
7. Update CHANGES
9. Update USL
8. Commit changes
9. Update Github Wiki Page
10. Create new release on GitHub
11. Write blog post, update GitHub release
12. PR LibGDX, update IRC topic
13. Update contrib


VisEditor:

1. Update `build.gradle`, `App.version`
2. Disable Jenkins projects: `runtime`, `runtime-gwt`, `editor-edge`
3. Do `gradlew :runtime:uploadArchives :runtime-gwt:uploadArchives`
4. Do `gradlew closeAndPromoteRepository`
4. Commit changes and build editor stable via Jenkins
5. Create release on Github
5. Update `build.gradle`, `App.version` with new version, `VersionCodes`, update CHANGES, project converters
6. Re enable Jenkins projects
7. Commit changes
8. Update website, twitter, IRC, etc.
