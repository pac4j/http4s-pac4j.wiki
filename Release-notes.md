See the [pac4j release notes](http://www.pac4j.org/docs/release-notes.html) as well.

**Version 5.0.0**:
- Update to pac4j v6

**Version 4.4.0**:
- Create `GenericSessionStore` and `SessionRepository` for user defined Session storage

**Version 4.3.0**:
- Enable unit testing for scala 3
- Add support for SameSite Cookie Attribute
- Create Session only if necessary in `Http4sCacheSessionStore`
- allow to configure `SecurityLogic` for `SecurityFilterMiddleware`
- fix deprecations for `getSessionStore`

**Version 4.2.0**:
- support post form requests in `Http4sWebContext`
- Replace `Pac4jUserProfiles` case class with type alias to fix cast exception
- Update dependeny libaries scala versions and sbt

**Version 4.1.0**:
- Pass AES keys as `List` of `Byte` (instead of `String`)

**Version 4.0.0:**
- Update to http4s v0.23
- Use `Dispatcher` instead of `Blocker`

**Version 3.0.0:**
- Update to pac4j v5.1.5
- Update to http4s v0.22

**Version 2.0.1:**
- Fix http4s version to 0.21.6

**Version 2.0.0:**
- Update to pac4j v3.9.0
- Wrapped *pac4j* logic calls in `blocker.delay`
- Use `AuthedRoutes` instead of `HttpRoutes`

**Version 1.0.1:**
- More cookies options configuration

**Version 1.0.0:**
- Initial release based on Http4s 0.21.6 and Pac4j 3.8.3
