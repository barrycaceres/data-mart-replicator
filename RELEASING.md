# Releasing

Releases are cut by hand. The GPG signing key and the Sonatype credentials
live on the maintainer's machine, not in CI, so the deploy runs locally and
the tag and GitHub release follow it.

## Sequence

Run these from a clean checkout of `main` at the commit you intend to ship.

1. **Confirm the version and changelog.** `pom.xml` carries the release
   version (no `-SNAPSHOT`), and `CHANGELOG.md` has a dated section for it.

2. **Warm the GPG agent.** If the agent holds no cached passphrase and the
   build is not attached to a GUI session, signing fails and the build
   stops at the `maven-gpg-plugin` step, reporting that GPG could not
   start its passphrase prompt helper.

   That helper needs a GUI session to launch, so a build detached from the
   terminal -- run in the background, or from a non-interactive
   shell -- cannot
   start one. This is not a misconfiguration, and nothing uploads: the
   build dies at signing, before the publish step.

   Sign something small in the foreground first, which caches the
   passphrase for the agent's cache lifetime (600 seconds by default). The
   deploy reaches signing about half a minute in, so there is ample
   margin:

   ```console
   gpg --batch --yes --local-user A3AE1BD9BAAB4DDE \
       --detach-sign --armor -o /tmp/warm.asc /tmp/warm.txt
   ```

3. **Deploy to Maven Central.** Do this **before** tagging, so a failed
   deploy does not leave a tag pointing at an unpublished version.

   ```console
   mvn clean deploy -P release
   ```

   Wait for `BUILD SUCCESS` and the `Deployment ... was successfully
published` line.

4. **Tag and push.** Use a signed, annotated tag.

   ```console
   git tag -s -m "Release X.Y.Z" X.Y.Z
   git push origin X.Y.Z
   ```

5. **Create the GitHub release.** The body is one line pointing at the
   changelog; the detail belongs in `CHANGELOG.md`, not here. The anchor
   derives from the changelog heading, so `## [2.2.0] - 2026-12-18` becomes
   `#220---2026-12-18`.

   ```console
   gh release create X.Y.Z --title X.Y.Z \
     --notes "See [CHANGELOG.md](https://github.com/barrycaceres/data-mart-replicator/blob/main/CHANGELOG.md#ANCHOR)"
   ```

6. **Attach the server jar.** Step 3 already built it into `target/`.

   ```console
   gh release upload X.Y.Z target/data-mart-replicator-server.jar
   ```

   This jar is deliberately **not** published to Maven Central. It bundles
   its dependencies, so as a Maven dependency it would drop a second copy of
   every bundled library onto a consumer's classpath. The GitHub release is
   the right place for it: people run it, they do not depend on it.

   If this step is skipped, the `attach-server-jar` workflow notices a
   published release with no `*-server.jar` asset and builds and uploads one.
   That backstop is there for the case where a release is cut from the web
   UI or the upload fails; it is not the intended path, because it rebuilds
   the jar rather than shipping the one that was just tested and deployed.

## Maven Central publishing limits

Sonatype enforces monthly per-organization limits on release count, total
release size and file count. Check
<https://central.sonatype.com/publishing/usage?org=senzing> before a release
if several have gone out that month. The limits reset monthly; exceeding
them blocks publishing until the next month.
