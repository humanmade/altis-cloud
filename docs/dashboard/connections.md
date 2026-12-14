# Connections

Connections link your Altis Instance to outside services. Today, you can use a connection to link your GitHub organization, so
Altis can build and deploy from your repositories.

GitHub connections use the Altis Cloud GitHub app. The app replaces the older setup, where you had to add the
[@humanmade-cloud](https://github.com/humanmade-cloud) user to your repository and install the AWS Connector for GitHub app.

With the Altis Cloud app:

- You choose which repositories Altis can access, and you can change this at any time.
- Each Instance can only access repositories in the GitHub organization it is connected to.
- You can change the repository and branch for an environment yourself, from the Altis Dashboard.
- Pushes to your deploy branch start a new build automatically, the same as before.

## Before you start

You will need:

- **Admin** access to the Instance in the Altis Dashboard. See [Team Management](docs://cloud/dashboard/teams/).
- Permission to install GitHub apps on your GitHub organization. This is usually an organization owner. If you are not an owner,
  GitHub will send your request to an owner to approve.

## Connect your GitHub organization

1. Log in to the Altis Dashboard and select your Instance.
2. Open the Instance **Settings**, then select **Connections**.

   ![Connections page with no connections](../assets/connections-empty.png)

3. Select **Connect new service**, then select **GitHub**.

   ![Create a connection window with the GitHub option](../assets/connections-create.png)

4. GitHub will ask you to install the Altis Cloud app. Choose the organization that owns your repository.

   ![GitHub asking where to install Altis Cloud](../assets/connections-github-install.png)

5. Choose which repositories the app can access:
   - **All repositories** gives Altis access to every repository in the organization, including ones you add later.
   - **Only select repositories** gives Altis access to the repositories you pick. Include your project repository and any
     private repositories your build needs (see [Private dependencies](#private-dependencies)).
6. Select **Install** (or **Save**, if the app is already installed on the organization).

GitHub will send you back to the Connections page, where your organization now appears in the list.

![Connections page listing the connected GitHub organization](../assets/connections-list.png)

If your organization already has the Altis Cloud app installed (for example, for another Altis Instance), you will be asked to
confirm the existing installation. Check that the repositories you need are selected, then save.

## Choose the repository and branch for an environment

Once your organization is connected, set the repository for each environment:

1. In the Altis Dashboard, select the environment.
2. Open the environment **Settings**, then select **Deployment**.
3. Under **Connected Repository**, choose your repository from the list.

   ![Repository list showing the repositories the app can access](../assets/connections-repository-select.png)

4. Select **Update** to save the repository. You must save a repository change before you can choose a branch.

   ![Unsaved repository change, with the branch list disabled](../assets/connections-repository-unsaved.png)

5. Under **Deployment Branch**, choose the branch this environment should deploy from. After a repository change, the previous
   branch is cleared, so you need to choose it again.

   ![Branch list cleared after a repository change](../assets/connections-branch-select.png)

6. Select **Update** to save the branch.

   ![Unsaved branch change, ready to update](../assets/connections-branch-unsaved.png)

Once both are saved, the environment's **Deploys** page shows the connected repository and branch.

![Connected Repository card showing the repository and branch](../assets/connections-repository-card.png)

Every commit pushed to the chosen branch creates a new build.

If the environment deployed through the `@humanmade-cloud` user before, saving the branch also switches it to the Altis Cloud
app. See [Switching from the humanmade-cloud user](#switching-from-the-humanmade-cloud-user).

Changing the repository or the branch clears the environment's build cache, so the next build may take longer than usual.

Only repositories the Altis Cloud app can access appear in the list. If a repository is missing, see
[Manage repository access](#manage-repository-access).

## Manage repository access

To add or remove repositories, or to review the app's permissions:

1. Go to **Settings** > **Connections** for your Instance.
2. Select **Manage** next to your GitHub connection. This opens the app's settings on GitHub.
3. Under **Repository access**, update the repository list, then select **Save**.

   ![Altis Cloud app settings on GitHub, with two repositories selected](../assets/connections-github-manage.png)

4. Return to the Connections page and select **Refresh**.

You need to be an owner of the GitHub organization to change these settings. If GitHub shows a 404 error when you select
**Manage**, you don't have permission to manage apps on that organization. Ask an organization owner to make the change.

If you remove access to a repository that an environment deploys from, builds for that environment will fail until you restore
access or choose another repository.

## Private dependencies

During a build, Altis can access any repository the Altis Cloud app can access in your connected organization. This includes
private Composer packages, npm packages, and Git submodules hosted on GitHub.

To use a private dependency:

- Make sure the repository is in the same GitHub organization as your connection.
- Make sure the repository is included in the app's repository access (see [Manage repository access](#manage-repository-access)).

You can reference the repository with an HTTPS URL, such as `https://github.com/example-org/example-package.git`, or an SSH URL,
such as `git@github.com:example-org/example-package.git`. The build fetches SSH URLs for GitHub over HTTPS, using the Altis Cloud
app's access.

A build can access every repository the Altis Cloud app can access in the organization your environment deploys from, and any
public repository. It can't use the app's access to private repositories in other organizations, even if those organizations also
have the app installed or are connected to your instance. For those, use a build secret with an access token, or your own SSH key.
See [Private dependencies](docs://cloud/build-scripts/private-dependencies/).

## Disconnect GitHub

To remove a connection, go to **Settings** > **Connections** and select **Disconnect** next to it.

What happens next depends on whether the environment has switched to the Altis Cloud app (see
[Switching from the humanmade-cloud user](#switching-from-the-humanmade-cloud-user)):

- **Switched environments** stop building until you connect again and choose a repository and branch. Altis does not switch
  them back to the `@humanmade-cloud` user. To move one back, [contact Altis support](support://new).
- **Environments not yet switched** go back to the repository and branch they used before you connected. They keep building
  through the `@humanmade-cloud` user, as long as it still has access to that repository.

Disconnecting in the Altis Dashboard does not uninstall the app from GitHub. To remove it completely, uninstall the Altis Cloud
app from your organization's settings on GitHub.

## Switching from the humanmade-cloud user

If your environments currently deploy using the `@humanmade-cloud` user, they will keep working as they are. You can switch an
environment to the Altis Cloud app at any time.

To switch:

1. [Connect your GitHub organization](#connect-your-github-organization).
2. [Choose the repository and branch](#choose-the-repository-and-branch-for-an-environment) for the environment. When you
   save the branch, Altis starts switching the environment to the Altis Cloud app. This takes a few minutes. Until it
   finishes, pushes still build through the `@humanmade-cloud` user.
3. Push a commit to the environment's branch and check the build starts and succeeds.

After the switch, the environment only builds through the Altis Cloud app. Once all the environments that use a repository have
switched, you can remove the `@humanmade-cloud` user from it.

To move an environment back to the `@humanmade-cloud` user, [contact Altis support](support://new).

**Note:** The Altis Cloud app does not support [Node.js](docs://cloud/nodejs/) environments yet. They still deploy through
the `@humanmade-cloud` user, so keep the user on any repository that a Node.js environment deploys from.
