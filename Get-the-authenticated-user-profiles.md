### 1) Using the `ProfileManager` and the `Http4sWebContext`

You can get the profile of the authenticated user using `profileManager.get(true)` (`false` not to use the session, but only the current HTTP request).
You can test if the user is authenticated using `profileManager.isAuthenticated()`.
You can get all the profiles of the authenticated user (if ever multiple ones are kept) using `profileManager.getAll(true)`.

Example:

```scala
val context = new Http4sWebContext(request)
val manager = new ProfileManager(context)
val profile = manager.get(true)
```

The retrieved profile is at least a `CommonProfile`, from which you can retrieve the most common attributes that all profiles share. But you can also cast the user profile to the appropriate profile according to the provider used for authentication. For example, after a Facebook authentication:

```scala
val facebookProfile = commonProfile.asInstanceOf[FacebookProfile]
```