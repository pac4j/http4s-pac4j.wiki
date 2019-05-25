You need to define the authentication mechanisms (`Client`) and authorization checks (`Authorizer`) you want.

The configuration (`org.pac4j.core.config.Config`) contains all the clients and authorizers required by the application to handle security.

It can be built via a configuration factory (`org.pac4j.core.config.ConfigFactory`) for example:

```scala
class DemoConfigFactory extends ConfigFactory {
  override def build(parameters: AnyRef*): Config = {
    val clients = new Clients("http://localhost:8080/callback",
      oidcClient(),
      saml2Client(),
      formClient(),
      facebookClient())

    val config = new Config(clients)
    config.addAuthorizer("admin", new RequireAnyRoleAuthorizer[_ <: CommonProfile]("ROLE_ADMIN"))
    config.addAuthorizer("custom", new CustomAuthorizer)
    config.setHttpActionAdapter(DefaultHttpActionAdapter)
    config.setSessionStore(new Http4sCacheSessionStore())
    config
  }

  def oidcClient(): OidcClient[OidcProfile, OidcConfiguration] = {
    val oidcConfiguration = new OidcConfiguration()
    oidcConfiguration.setClientId("343992089165-sp0l1km383i8cbm2j5nn20kbk5dk8hor.apps.googleusercontent.com")
    oidcConfiguration.setSecret("uR3D8ej1kIRPbqAFaxIE3HWh")
    oidcConfiguration.setDiscoveryURI("https://accounts.google.com/.well-known/openid-configuration")
    oidcConfiguration.setUseNonce(true)
    oidcConfiguration.addCustomParam("prompt", "consent")
    val oidcClient = new OidcClient[OidcProfile, OidcConfiguration](oidcConfiguration)

    val authorizationGenerator = new AuthorizationGenerator[OidcProfile] {
      override def generate(context: WebContext, profile: OidcProfile): OidcProfile = {
        profile.addRole("ROLE_ADMIN")
        profile
      }
    }
    oidcClient.setAuthorizationGenerator(authorizationGenerator)

    oidcClient
  }

  def saml2Client() = {
    val cfg = new SAML2Configuration("file:saml-keystore.p12",
      "pac4j-demo-passwd",
      "pac4j-demo-passwd",
      "resource:metadata-okta.xml")
    cfg.setMaximumAuthenticationLifetime(3600)
    cfg.setServiceProviderEntityId("http://localhost:8080/callback?client_name=SAML2Client")
    cfg.setServiceProviderMetadataPath("saml-sp-metadata.xml")
    new SAML2Client(cfg)
  }

  def formClient() = {
    new FormClient("http://localhost:8080/loginForm", new SimpleTestUsernamePasswordAuthenticator())
  }

  def facebookClient() = {
    new FacebookClient("145278422258960", "be21409ba8f39b5dae2a7de525484da8")
  }
}
```

`http://localhost:8080/callback` is the url of the callback endpoint, which is only necessary for indirect clients.

Notice that you can define specific [matchers](http://www.pac4j.org/docs/matchers.html) via the `addMatcher(name, Matcher)` method.