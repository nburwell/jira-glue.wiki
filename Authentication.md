Authenticating via OAuth is the recommended approach, and is described in the readme. Below describes some other options if OAuth is 

### Alternate Authentication

You can also use basic authentication with your JIRA username & password. The password is not supported within the config file, but can be provided in the following two ways:

* Environmental variable of `JIRA_PASSWORD`
* In the Mac OS X Keychain

 * *If you typically log in via Google to JIRA*, you should definitely consider using Oauth, otherwise you will need to create a password for your username in JIRA (Go to Profile within JIRA and set / change your password)


**If using Keychain for password:**

Create an entry in the **Keychain Access** app

 * Keychain Item Name: 'jira-glue' (must mach app[name] in config.yml)
 * Account Name: &lt;jira username&gt; (must match what is in config.yml)
 * Password: &lt;jira password&gt;

**Note:** On first run of the app, you will get a prompt that "security" is requesting access to the 'jira-glue' entry. Click "always allow" to not be prompted for this every time you use the app (especially useful if setup as a daemon process or triggered via hot key, etc).

In either case, the `config.yml` should look similar to below, with your JIRA username filled in:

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


### OAuth Example with environmental variable substitutions:

```yaml
app:
  name: jira-glue
  title: JIRA glue

jira_client:     
  base_url: https://your-company.atlassian.net
  consumer_key: <%= JIRA_GLUE_CONSUMER_KEY %>
  access_token: <%= JIRA_GLUE_ACCESS_TOKEN %>
  access_key: <%= JIRA_GLUE_ACCESS_KEY %>

fields:
  impact: false
```