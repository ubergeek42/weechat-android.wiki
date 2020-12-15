It's easy to start working on Weechat-Android.  Please check with us on IRC before starting a substantial rewrite, though!

### Writing code
First, fork this repo and install [Android Studio](https://developer.android.com/studio). Once Android Studio is installed, open it and choose “Check out project from Version Control”, and paste the url of your fork there (something like `https://github.com/<you>/weechat-android.git`). Once gradle sync will be complete, you should be able to run the application on your device. You might also have to enable USB debugging on it.

Once you have a running build, you can start changing the code. It's useful to make a new git branch for your changes, like “feature-make-cookies”. Once you have your commits on your branch, you can send a pull request. We don't have any particular requirements for the code, just make sure it's more or less in line with the other code.

#### Cats
There's a dubious module `cats` that does the logging. In dev/release builds, it's mostly stripped away by ProGuard. You can use it like this:

* Annotate a method with `@Cat` or `@CatD` to log it
* Use `@Cat(exit=true)` to also log the execution time and the return value on the same line
* Use `@Cat(linger=true)` to delay logging until the next log call, and print it on the same line. Use `kitty.tracel()` to append, and `kitty.trace()` to append and print.
* Use `kitty.trace("foo=%s", foo)` to log `foo`. Exception information will be printed, if any.
* Make `kitty` using `final private @Root Kitty kitty = Kitty.make()`. A `@Root` kitty will be used by `@Cat`, otherwise it will be made automatically. Use `Kitty.make("Foo")` to make a kitty with a different name, by default the class name is used. Kitties can be static. Do `kitty.kid("Bar")` to have a kitty with the tag `Foo/Bar`. Do `kitty.prefix("prefix")` to set a prefix that is printed on every line from that kitty.
* Use `res/raw/cats.txt` to disable tags.

#### Making dev/release builds
Dev and release builds are necessary to see if the will work in a non-debug environment. In this builds, some code doesn't run, and some of it is stripped away by ProGuard. You will need to sign the app to make dev/release builds. Please see the instructions on how to do it in `gradle.properties` in the root folder.

#### Releasing new versions
To make a new release, including [on F-Droid](https://gitlab.com/fdroid/fdroiddata/-/blob/master/metadata/com.ubergeek42.WeechatAndroid.yml) that requires a new version code and a tag:

* Update version code and name in `build.gradle.kts`:
  ```kt
  versionCode = 1_04_00
  versionName = "1.4"
  ```
* Add changes to a file named after version code at `metadata/en-US/changelogs/10400.txt`
* Add the same changes to the `Readme.md`
* If changing screenshots, optimize them first (win):
  ```bat
  for %i in (*.png) do pngout "%i" /k0 /force
  ```
* Make a release
  ```bash
  git tag -a v1.4 -m "v1.4"
  git push --follow-tags
  ```

### Translating
Please see us on the IRC channel regarding translations.

### Any problems?
Our IRC channel is small but not dead. You are welcome on #weechat-android on freenode.