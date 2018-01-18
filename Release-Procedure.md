Making a new release is easy. Assuming you want to release a version `1.2.3`:

0. **Make sure to test the build.**
   
   `make check` takes care of that, but you need to do it locally, not just in CI.  
   Differences between your machine and CircleCI can and have in the past crept into release builds, with disastrous results.

0. Update the `Version` constant in `cmd/root.go`.

   ```go
   const Version = "1.2.3"
   ```
0. Make and push and a commit and a tag.

   ```
   $ git commit -am "v1.2.3"
   $ git tag v1.2.3
   $ git push && git push --tags
   ```

0. Build release binaries. This will by default build a release for the last git tag.

   ```
   $ ./build-release.sh
   ```

   If, for whatever reason, you want to do this before tagging a release, you can pass an argument:

   ```
   $ ./build-release.sh v1.2.3
   ```

0. If all goes well, CI should take care of everything related to building and pushing docker images.  
   If, for whatever reason, that doesn't work, you can build and push them manually:

   ```
   $ docker build --rm -t loadimpact/k6 .
   $ docker tag loadimpact/k6 loadimpact/k6:1.2.3
   $ docker push loadimpact/k6
   $ docker push loadimpact/k6:1.2.3
   ```

0. We also distribute k6 through Homebrew for Mac users. We have a tap (third-party repo) hosted at https://github.com/loadimpact/homebrew-k6/. To make a new version of k6 available to Homebrew modify https://github.com/loadimpact/homebrew-k6/blob/master/k6.rb to point to the correct tag of the k6 repo.

   After updating `k6.rb`, test installation through Homebrew using:

   ```
   brew tap loadimpact/k6
   brew install k6
   ```

   For more information on how Homebrew taps work, see https://github.com/Homebrew/brew/blob/master/docs/Taps.md.