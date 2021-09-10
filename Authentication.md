Authenticating via API access token is the recommended approach, and is described in the readme. Below describes some other options

### Username & Password

You can also use basic authentication with your JIRA username & password. Set `auth_type` to "basic" and include your Jira username:

```yaml
app:
  name: jira-glue
  title: JIRA glue

jira_client:     
  base_url: https://your-company.atlassian.net
  auth_type: basic
  username: '...'_

fields:
  impact: false
```

The password is not supported within the config file, but can be provided in the following two ways:

* Environmental variable of `JIRA_PASSWORD`
* In the Mac OS X Keychain

 * *If you typically log in via Google or Okta to JIRA*, you should definitely consider using API access token or an Oauth provider, otherwise you will need to create a password for your username in JIRA (Go to Profile within JIRA and set / change your password). Setting a password may not be possible if your company syncs users via Okta or another identify service.


#### If using Keychain for password:

Create an entry in the **Keychain Access** app

 * Keychain Item Name: 'jira-glue' (must mach app[name] in config.yml)
 * Account Name: &lt;jira username&gt; (must match what is in config.yml)
 * Password: &lt;jira password&gt;

**Note:** On first run of the app, you will get a prompt that "security" is requesting access to the 'jira-glue' entry. Click "always allow" to not be prompted for this every time you use the app (especially useful if setup as a daemon process or triggered via hot key, etc).


### OAuth authentication via custom app

To authenticate to the JIRA API via Oauth, you will need to have an OAuth app configured on your JIRA instance (in the Application Links section), and you will then provide in the config.yml the consumer_key (App specific), access_token and access_key (user specific). This assumes you can already generate Oauth tokens on a user's behalf with that consumer_key as well.

1) Provide the required key/values in the `config.yml` under `jira_client`:

```yaml
app:
  name: jira-glue
  title: JIRA glue

jira_client:
  base_url: https://your-company.atlassian.net
  consumer_key: '...'
  access_token: '...'
  access_key: '...'

fields:
  impact: false
```

2) Save the private key that was used when setting up the app in JIRA's Application Link to `rsakey.pem` in the root folder
  * This is gitignored by default, do not check this into any public repos