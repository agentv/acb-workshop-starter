# Anypoint Code Builder workspace starter

A place to build one API and its related Mule projects in a single Anypoint Code Builder (ACB) workspace.

This repo holds only this README, a license and a `.gitignore`. ACB creates the project files and the workspace file as you follow the steps below. When you finish, your folder will look something like this:

```text
american-flights/                      your copy of this repo
├── README.md
├── LICENSE
├── .gitignore
├── american-flights.code-workspace    created by ACB with the first project
├── american-flights-impl/             a Mule project
├── american-flights-notifications/    another Mule project
└── american-flights-api/              an API specification project (optional)
```

The names here are examples. The pattern is to name the folder and the workspace file after the API, then start each project name with the same word.

## Why it works this way

- **One workspace, several projects.** An API often needs more than one Mule project. A VS Code multi-root workspace opens them together, and ACB can run several of them on one local Mule runtime.
- **The workspace file sits beside the projects.** MuleSoft says not to save it inside a project folder. It is only a list of the project folders. ACB writes them as relative paths, so the list still works if you move the whole API folder.
- **No project files are included.** ACB generates them for the runtime you choose. Copies kept here would go out of date, and a ready-made workspace file could collide with the one ACB creates.

## Before you start

- **Visual Studio Code**, up to date. MuleSoft Vibes 2.0 needs version 1.101.0 or later.
- **Anypoint Extension Pack** (`salesforce.mule-dx-extension-pack`) from the VS Code Marketplace. Install the pack only. MuleSoft warns that installing its extensions separately causes errors.
- **An Anypoint Platform account** with the permissions your course needs. If it is not on the US cloud, change the `Mule: Control Plane` setting in VS Code before you sign in.
- **A capable machine.** MuleSoft's stated minimum is 8 cores, 32 GB of RAM and 50 GB free on an SSD.

MuleSoft's [setup page](https://docs.mulesoft.com/anypoint-code-builder/start-acb-desktop) has the full requirements.

## 1. Get your own copy

1. [Download the ZIP](https://github.com/agentv/acb-workshop-starter/archive/refs/heads/main.zip) and unpack it. The ZIP has no Git history and no link back to this repo.
2. Rename the unpacked folder from `acb-workshop-starter-main` to the name of your API, such as `american-flights`. The rest of this guide calls it your **API folder**.
3. Put it somewhere that is not inside another Mule project. On Windows, avoid network drives.

If you want version control, start a new repository in the API folder:

```bash
git init
```

The README is yours to replace once you know the steps.

## 2. Create the first project and the workspace

1. In VS Code, click the **Anypoint Code Builder** icon in the activity bar.
2. Under **Create**, click **Develop an Integration**.
3. Set **Project Name** to `american-flights-impl`. Check the spelling, because ACB repeats this name inside several files.
4. Set **Project Location** to your API folder.
5. Choose **Empty Project**, then the Mule runtime and Java version for your course.
6. Tick **Add to workspace** and choose **Create a workspace**.
7. Name the workspace `american-flights`, and set **Workspace Location** to your API folder, the same folder as in step 4.
8. Click **Create Project**.

**Check:** `american-flights-impl/` and `american-flights.code-workspace` sit side by side in your API folder.

## 3. Add another Mule project

1. Start a new **Develop an Integration** form.
2. Enter a new project name, such as `american-flights-notifications`, and the same **Project Location**.
3. Choose **Empty Project**, the Mule runtime and the Java version, as before.
4. Tick **Add to workspace** and choose **Select an existing workspace**.
5. Pick `american-flights.code-workspace` in your API folder.
6. Click **Create Project**.

**Check:** both projects appear in the VS Code Explorer. Repeat this section for each further project.

## 4. Add an API specification (optional)

_This section follows MuleSoft's documentation. We have not tested it with this layout yet._

1. In the ACB panel, under **Create**, click **Design an API**.
2. Name the project `american-flights-api` and set **Project Location** to your API folder.
3. Choose the API type and specification language, then click **Create Project**.
4. If the project is not in your workspace, open the workspace as shown in section 5, then use **File > Add Folder to Workspace...** and pick `american-flights-api`.

See MuleSoft's pages on [creating API specifications](https://docs.mulesoft.com/anypoint-code-builder/des-create-api-specs) and [implementing them](https://docs.mulesoft.com/anypoint-code-builder/imp-implement-local-apis).

## 5. Come back to your work

Use **File > Open Workspace from File...** and pick `american-flights.code-workspace`. The Explorer shows **(WORKSPACE)** after the name.

Do not use **Open Folder** on the API folder. MuleSoft documents a nested project error when you open a parent folder that contains projects.

## Troubleshooting

| What you see | What happened | What to do |
|---|---|---|
| "Project created successfully, but workspace creation failed: Workspace file already exists" | **Create a workspace** was used with the name of a workspace file that is already there. The project was made, but not added to the workspace. | Open the workspace, then use **File > Add Folder to Workspace...** and pick the new project. _(Fix not tested yet.)_ Next time, choose **Select an existing workspace**. |
| A nested project error | The API folder was opened instead of the workspace file. | Open the `.code-workspace` file, as in section 5. |
| A project name is misspelled | The name is in the folder, the flow file, `pom.xml`, `log4j2.xml` and the workspace file. | If the project is still empty, remove it from the workspace, delete its folder and create it again. That is easier than renaming it. |

## Tested with

Sections 2 and 3 were tested in December 2026 on macOS with Mule 4.13.2 and Java 17. ACB changes often, so labels may differ in your version. MuleSoft's [workspace page](https://docs.mulesoft.com/anypoint-code-builder/start-workspaces) is the reference.

## License

MIT. See [LICENSE](LICENSE).
