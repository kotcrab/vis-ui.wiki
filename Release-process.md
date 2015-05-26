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
12. Write blog post, update GitHub release and wiki
12. PR LibGDX