# Webservice plugin to render moodle courses & SCORM packages from edu-sharing

This local plugin provides a REST interface to 
- restore Moodle courses from an edu-sharing repository
- add single activity course and add SCORM package
- create and enrol edu-sharing users to a course
- login edu-sharing users to view a course

HINT: Disable "Include enrolled users" in Moodle backup dialog. It can cause problems while restoring and it brings no advantage in our context.

## Setup

### Manual setup

#### Legacy Rendering Service

1. This plugin requires the edu-sharing plugin (https://moodle.org/plugins/mod_edusharing). It must be connected to the repository.
2. Install this plugin to moodle/local (rename folder to edusharing_webservice)
3. Setup the edu-sharing-webservice in moodle
    - Webservices and REST-protocol are automatically enabled during installation
    - Create a webservice user and assign them to the role 'Webservice user'
    - Generate user webservice token:
        - Access Administration > Site administration > Server > Web services > Manage tokens
        - Select User: the created webservice-user
        - Select Service: edusharing-webservice
        - Save Changes
4. Setup config.php in the rendering service moodle-module. Use the generated token.
5. You might want to increase Moodle DB 'max_allowed_packet' to restore big courses (MYSQL and MariaDB).

#### Rendering Service 2

1. Follow steps 1. and 2. of the above section
2. Create a webservice user and assign them to the role webservice user. Make sure they have the permission to create web service tokens.
3. Set up Rendering Service 2 (or have your admin do it for you)

```
app.repository.registration.id.local.optional-modules=....,MOODLE,SCORM

app.repository.registration.id.local.module.MOODLE.credentials.baseurl=www.my-moodle-instance.de
app.repository.registration.id.local.module.MOODLE.credentials.user=my-webservice-user
app.repository.registration.id.local.module.MOODLE.credentials.password=my-webservice-user-password
app.repository.registration.id.local.module.MOODLE.credentials.timeout=90
app.repository.registration.id.local.module.MOODLE.credentials.categoryid=1

app.repository.registration.id.local.module.SCORM.credentials.baseurl=www.my-moodle-instance.de
app.repository.registration.id.local.module.SCORM.credentials.user=my-webservice-user
app.repository.registration.id.local.module.SCORM.credentials.password=my-webservice-user-password
app.repository.registration.id.local.module.SCORM.credentials.timeout=90
app.repository.registration.id.local.module.SCORM.credentials.categoryid=1
```

### Docker

> Docker deployment only works with Rendering Service 2

If you wish to setup a complete Moodle instance for rendering purposes, you can use our Docker image:

``` dockerio.mirror.docker.edu-sharing.com/bitnami/moodle:4.5.1 ```

It is based upon a [bitnami image](https://hub.docker.com/r/bitnami/moodle/). Please refer to the linked bitnami documentation for usage details.

When using the image, no manual configuration steps in the Moodle GUI are necessary. For this to work, the following environment variables must be set:

| Name                           |                           Description                           | Example value |
|:-------------------------------|:---------------------------------------------------------------:|--------------:|
| EDUSHARING_WEBSERVICE_USER     |            The username used to call the webservice             |     rendering |
| EDUSHARING_WEBSERVICE_PASSWORD |    The webservice user's password. Must match moodle policy.    |   Rendering#1 |
| EDUSHARING_REPOSITORY_PROT     |         Scheme used by the ES repository to connect to          |         https |
| EDUSHARING_REPOSITORY_PORT     |   Port used by the ES repository to connect to (**OPTIONAL**)   |          1234 |
| EDUSHARING_REPOSITORY_HOST     |             Host of the ES repository to connect to             |     myrepo.de |
| EDUSHARING_REPOSITORY_USERNAME |                 Admin user of the ES repository                 |         admin |
| EDUSHARING_REPOSITORY_PASSWORD |                       Admin user password                       |      password |
| EDUSHARING_MOODLE_HOST         |                    The Render Moodle's host                     |     localhost |
| EDUSHARING_MOODLE_HOST_ALIASES |         The Render Moodle's host aliases (**OPTIONAL**)         |             * |
| EDUSHARING_COURSE_MAX_SIZE     | Max size of uploaded course files (**OPTIONAL**, default: 512M) |         1024M |

For a complete example please refer to the [compose file](docker-compose.yml).

Don't forget to set up the credentials (webservice username and password) in your rendering service.

## Usage-free objects

Objects of a restored course (edu-sharing activities and objects embedded in texts, for course backups and
single-activity backups alike) get **no usage** in the repository. They look and render like any other object, but
Moodle renders them with the ticket of the current user, so the repository checks that user's own permissions on the
node instead of a usage. This needs mod_edusharing 2026120900 or later, which marks such objects (`edusharing.nousage`),
and an API client with `getNodeRenderingByTicket` and `getPreviewByTicket`. No new repository endpoint is needed:
the ticket comes from the existing `appauth` endpoint. Restoring a backup in any other way (e.g. through the Moodle
UI) creates usages as before. The marker is not part of a backup, so a usage-free course that is backed up and
restored normally gets its usages back.

Known repository-side behaviour (no code change needed, but good to know):

- **Configuration:** the ticket is requested for the user's auth key. In the Render Moodle `EDU_AUTH_KEY` must be
  `username` with no `auth_suffix`, so that it maps to the repository user. `appauth` requires the app to have
  `trustedclient=true`, and the Moodle host to be among the app's trusted hosts.
- **Admin accounts:** admins are mapped to `<user>@<appId>`.
- **Read vs. ReadAll:** Rendering Service 1 shows the full content only with `ReadAll`. With a usage this was always
  granted; now users with only `Read` get the preview or the metadata view.
- **LTI tool nodes** will most likely not launch: the launch JWT is only added for single-use (usage) nodes.
- **Tracking** is attributed to the real user instead of the proxy user.

## Course versioning

Since release 11.0.9, Rendering Service 2 sends the content hash of the node version along with the node id
(`local_edusharing_restore_course`, `local_edusharing_scorm_course`). Each version gets its own course, stored
with the idnumber `<nodeId>_<hash>`, so a new version of a node is imported again instead of showing the old course.

- **No mass re-import:** a course restored before versioning (idnumber = bare node id) is adopted on the first
  render with a hash: its idnumber gets the hash. That course may stem from an older version of the node.
- **Upgrade order does not matter.** A rendering service without versioning sends no hash: the course is looked
  up by the bare node id as before, and courses already adopted are found too. A versioning rendering service talking
  to an older plugin retries without the hash.
- Downgrading the plugin after courses were adopted imports each of them once more (the old lookup no longer
  finds them).
- Courses of older versions stay in Moodle; nothing removes them.

## Test
If you used the manual installation you should already know your token. When using the Docker image you can obtain your token by using the login endpoint:

``` http://YOUR_MOODLE_HOST/login/token.php?username=YOUR_WEBSERVICE_USER&password=YOUR_PASSWORD&service=es-webservice```

In order to test that the plugin can be reached, use the ping endpoint:

```http://YOUR_MOODLE_HOST/webservice/rest/server.php?wsfunction=local_edusharing_ping&moodlewsrestformat=json&wstoken=YOUR_TOKEN&repoId=YOUR_REPO_ID```

The endpoint tests the validity of your token, the right to access web services and if the correct repo has been registered with moodle. It returns an integer:

- 1: Success
- 2: No connected repo detected
- 3: Connected repo does not match repo provided in query param
- 4: Internal Moodle exception. Please Consult Moodle logs.

## ToDo
* List capabilities in services.php according to functions applied
* Configurable options in rendering service
    * Moodle user that restores courses
