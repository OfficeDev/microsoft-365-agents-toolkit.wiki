## Share declarative agents to your team with ATK

For developers building declarative agents for Copilot, a common requirement is the ability to share these agents with team members or specific audiences within their organization. Starting with version 6.2.0 of the Microsoft 365 Agents Toolkit (ATK), this process has become significantly more streamlined and user-friendly.

### 🚀 What’s New in ATK v6.4.0 - Developers can now:

- Specify access permissions for their agents — either to selected individuals or group of users.
- Share agents across the entire tenant with just a few clicks.
- Generate a shareable link that recipients can use to instantly accept and access the shared agent.

This functionality is available in both ATK for VS Code and ATK CLI.

### Prerequisites
- The M365 account you used for deploying declarative agent must have [M365 Copilot license](https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/prerequisites#organizations-with-microsoft-365-copilot-licenses).

<img width="285" height="167" alt="image" src="https://github.com/user-attachments/assets/ad533d7e-21af-4e66-8f0e-57b97139456b" />

- M365agents.yml schema version v1.10 or above. See [the section of instructions](#About-YAML-schema).
- ATK VS Code v6.4.0 or above.
- ATK CLI v1.14 or above.

### Known Limitations

- Deploy an **advanced declarative agents** that have actions or api plugins are not supported by the Copilot platform yet. For advanced declarative agents, the `scope` parameter of `teamsApp/extendToM365` action in m365agents.yml must be set to "personal" to avoid provision failure.

### How to share - walkthrough

#### In ATK VS Code

1. Open your declarative agent project in VS Code and open the ATK panel.

2. Navigate to the lifecycle control in ATK panel and click `Share`.

> ⚠️ **Important!** — Run the `Provision` lifecycle before sharing. Provision ensures your agent is deployed to Copilot with the correct shareable scope.

<img width="972" height="626" alt="image" src="https://github.com/user-attachments/assets/46f21997-f0d9-4111-b36c-f608ef75919a" />

3. Choose the audience: Select "Share access with selected users" and then enter individual emails, or group email address.
<img width="599" height="114" alt="image" src="https://github.com/user-attachments/assets/ac8d9a75-452f-4fb7-82ce-f73a4f788ba7" />

Or select “Share with all tenant users.”

<img width="596" height="110" alt="image" src="https://github.com/user-attachments/assets/b8eb15e2-656c-4839-a527-3056999ca20b" />

4. Get a shareable link - on successful sharing you will see a notification appear in right bottom corner:
<img width="455" height="111" alt="image" src="https://github.com/user-attachments/assets/fcb0ecda-4069-465e-8b4d-01cb33f8681d" />

Now you can navigate to env.dev file to get the shareable link: 
<img width="1072" height="319" alt="image" src="https://github.com/user-attachments/assets/d787a336-987a-4937-8675-bc0b72d5c3c8" />

5. Copy the link and send to your colleagues. Recipients click Accept to gain access.

#### In ATK CLI

1. From your agent project folder, run the ATK CLI command `atk share`:

example below - replace placeholders with your values: 
```
# Share to all tenant users
$ atk share --scope tenant -i false

# Share to selected users
$ atk share --scope users --email 'xxx@sampleorganization.com' -i false
```
2. Copy the share link from env.dev file and send to your colleagues. Recipients click Accept to gain access. 

> **Notes:** Pre-steps should have been done are create agents and provision the agents. Example as below:
> ```
> # Create declarative agents
> $ atk new -n da -c declarative-agent -with-plugin no -i false
> 
> # provision declarative agents
> $ atk provision
> ```

### About YAML schema: 

The Share feature in ATK, or the `atk share` command in the ATK CLI, requires your project to use m365agents.yml schema version **v1.10** or above. Please verify that your project is using a supported schema version. If your project is still on any unsupported schema, you can upgrade the Agent Toolkit/the ATK CLI and regenerate the project to obtain the correct yml version which supports the Share feature.

If you want to share an existing agent instead of generating a new one, manually update the version field in the m365agents.yml file to a supported schema (v1.10 or later) and add the `scope` parameter.

<img width="674" height="156" alt="image" src="https://github.com/user-attachments/assets/877d6c7b-733d-4506-b254-27c32e3c07de" /></br>

Add the `scope` parameter, set the value to "shared"

<img width="611" height="433" alt="image" src="https://github.com/user-attachments/assets/1197b284-97fa-482b-96bf-ef688314448d" /></br>
<img width="776" height="319" alt="image" src="https://github.com/user-attachments/assets/8690e263-507a-4608-9069-d942177fe0ed" />

- Note that for advanced declarative agents, the scope must be set to **"personal"** to avoid provision error.

