# ONLYOFFICE Trello Power-Up

Bring full document editing into your Trello boards — powered by [ONLYOFFICE Docs](https://www.onlyoffice.com/docs).

Collaborate on text documents, spreadsheets, and presentations right where you manage your tasks. No switching between apps, no downloads — just open, edit, and save.

## ✨ Key highlights
- **Edit documents directly in Trello.** Open DOCX, XLSX, and PPTX files from any card, right in your browser.
- **Collaborate in real time.** Co-edit documents with teammates using Fast or Strict mode, plus Track Changes, Comments, and built-in Chat.
- **Keep files secure.** Enable JWT protection for secure token-based file access.
- **Stay organized.** After each editing session, the updated file is saved to the same Trello card as a new attachment with the same name.

## Running ONLYOFFICE Docs

To start editing documents in Trello, you need an instance of [ONLYOFFICE Docs](https://www.onlyoffice.com/docs). You have two ways of doing this.

### ☁️ Option 1: ONLYOFFICE Docs Connect
No installation needed — Docs Connect is hosted in the ONLYOFFICE cloud.

1. [Create an ONLYOFFICE cloud account](https://www.onlyoffice.com/signup) or sign in to your existing one.
2. Go to **Developer Tools -> Docs Connect** and start the free 30-day trial.
3. Copy the **Address**, **JWT header**, and **Secret key** of your instance from the **Statistics** tab. You will need them to configure the Power-Up.

### 🏠 Option 2: Self-hosted ONLYOFFICE Docs
Install ONLYOFFICE Docs on your own infrastructure for full control.
You have two main choices for the ONLYOFFICE Document Server:

* **Community Edition (Free)**: Ideal for small teams and personal use.
  * The **recommended** installation method is [Docker](https://github.com/onlyoffice/Docker-DocumentServer).
  * To install it on Debian, Ubuntu, or other derivatives, click [here](https://helpcenter.onlyoffice.com/docs/installation/community/linux/installing/install-ubuntu).
* **Enterprise Edition**: Provides scalability for larger organizations. To install, click [here](https://helpcenter.onlyoffice.com/docs/installation/enterprise).

Community Edition vs Enterprise Edition comparison can be found [here](#onlyoffice-docs-editions).

## Connecting the Power-Up

Let's hook up your ONLYOFFICE Power-Up for Trello so you can begin editing files inside Trello. Here's how to do it, step by step.

1. **Install it on your board**

    - Open your Trello board and click **Show menu** (right side).
    - Go to **Power-Ups** → search for **ONLYOFFICE** → click **Add**.
    - Confirm the addition. The Power-Up will then be enabled for your board.

    <p align="center">
      <a href="https://www.onlyoffice.com/office-for-trello">
        <img width="600" src="https://static-blog.onlyoffice.com/wp-content/uploads/2024/11/12120443/1.-Power-Up.png" alt="ONLYOFFICE Trello Power-Up">
      </a>
    </p>

2. **Enter configuration details in Trello**

    - Open the board menu and go to **Power-Ups -> ONLYOFFICE -> Settings -> Edit Power-Up settings**.
    - Enter the following details (all fields are required):
        - **Document Server Address**: The URL of your Docs instance (Docs Connect or self-hosted).
        - **JWT Secret** (required): Enables secure token-based access to documents. [Learn more](https://api.onlyoffice.com/docs/docs-api/additional-api/signature/)
        - **JWT Header** (required): `AuthorizationJWT` for Docs Connect, `Authorization` for self-hosted ONLYOFFICE Docs by default. If you changed the header name in your Docs setup, enter your own value.

    <p align="center">
      <a href="https://www.onlyoffice.com/office-for-trello">
        <img width="600" src="https://static-blog.onlyoffice.com/wp-content/uploads/2024/11/12120556/3.-Settings.png" alt="ONLYOFFICE Trello Power-Up">
      </a>
    </p>

    Click **Save** to apply your settings.

## 📁 Working with your files in Trello

Once connected, you can start editing right away — no extra logins needed.

1. Open a Trello card that contains a document (DOCX, XLSX, or PPTX).
2. Click the **ONLYOFFICE** button on the right Power-Ups panel. The list of files attached to the card opens.
3. Select the file you need. The document opens in an embedded editor powered by ONLYOFFICE Docs.

You can:
- View or edit depending on your access level.
- Collaborate with other Trello users in real time.
- Use comments, chat, and change tracking.

After each editing session, the updated document appears on the same card as a **new attachment with the same name** — preserving the original.
<p align="center">
  <a href="https://www.onlyoffice.com/office-for-trello">
    <img width="600" src="https://static-blog.onlyoffice.com/wp-content/uploads/2024/11/12120520/2.-powerupOpen.png" alt="ONLYOFFICE Trello Power-Up">
  </a>
</p>

## 👥 Access rights in Trello

| Trello role | Document access |
|--------------|----------------|
| **Admin / Normal member** | Can open and edit DOCX, XLSX, and PPTX files. |
| **Observer** | Can view supported file types but cannot edit. |
| **Guests** | View-only access (if file is publicly shared). |

Other file types (PDF, TXT, etc.) can be viewed but not edited.

## ONLYOFFICE Docs editions

Self-hosted ONLYOFFICE Docs offers different versions of its online document editors that can be deployed on your own servers.

**ONLYOFFICE Docs** packaged as Document Server:

* Community Edition 🆓 (`onlyoffice-documentserver` package)
* Enterprise Edition 🏢 (`onlyoffice-documentserver-ee` package)

The table below will help you to make the right choice.

| Pricing and licensing | Community Edition | Enterprise Edition |
| ------------- | ------------- | ------------- |
| | [Get it now](https://www.onlyoffice.com/download-community?utm_source=github&utm_medium=cpc&utm_campaign=GitHubTrello#docs-community)  | [Start Free Trial](https://www.onlyoffice.com/download?utm_source=github&utm_medium=cpc&utm_campaign=GitHubTrello#docs-enterprise)  |
| Cost  | FREE  | [Go to the pricing page](https://www.onlyoffice.com/pricing?utm_source=github&utm_medium=cpc&utm_campaign=GitHubTrello)  |
| Number of users | up to 20 recommended | As in chosen pricing plan |
| License | GNU AGPL v.3 | Proprietary |
| **Support** | **Community Edition** | **Enterprise Edition** |
| Documentation | [Help Center](https://helpcenter.onlyoffice.com/docs/installation/community) | [Help Center](https://helpcenter.onlyoffice.com/docs/installation/enterprise) |
| Standard support | [GitHub](https://github.com/ONLYOFFICE/DocumentServer/issues) or [Community](https://community.onlyoffice.com/) | 1 or 3 years support included |
| Premium support | [Contact us](mailto:sales@onlyoffice.com) | [Contact us](mailto:sales@onlyoffice.com) |
| **Services** | **Community Edition** | **Enterprise Edition** |
| Conversion Service                | + | + |
| Live Viewer                       | + | + |
| Document Builder Service          | - | - |
| Automation API                    | - | - |
| **Interface** | **Community Edition** | **Enterprise Edition** |
| Tabbed interface                  | + | + |
| Dark theme                        | + | + |
| 125%, 150%, 175%, 200% scaling    | + | + |
| White Label                       | - | - |
| Integrated test example (node.js) | + | + |
| Admin Panel                       | - | + |
| Mobile web editors                | - | +* |
| **Plugins & Macros** | **Community Edition** | **Enterprise Edition** |
| Plugins                           | + | + |
| Macros                            | + | + |
| **Collaborative capabilities** | **Community Edition** | **Enterprise Edition** |
| Two co-editing modes              | + | + |
| Comments                          | + | + |
| Built-in chat                     | + | + |
| Review and tracking changes       | + | + |
| Display modes of tracking changes | + | + |
| Version history                   | + | + |
| **Document Editor features** | **Community Edition** | **Enterprise Edition** |
| Font and paragraph formatting   | + | + |
| Object insertion                | + | + |
| Adding Content control          | + | + |
| Editing Content control         | + | + |
| Layout tools                    | + | + |
| Table of contents               | + | + |
| Navigation panel                | + | + |
| Mail Merge                      | + | + |
| Comparing documents             | + | + |
| Multipage View                  | + | + |
| **Spreadsheet Editor features** | **Community Edition** | **Enterprise Edition** |
| Font and paragraph formatting   | + | + |
| Object insertion                | + | + |
| Functions, formulas, equations  | + | + |
| Table templates                 | + | + |
| Pivot tables                    | + | + |
| Data validation                 | + | + |
| Conditional formatting          | + | + |
| Sparklines                      | + | + |
| Sheet Views                     | + | + |
| Solver                          | + | + |
| **Presentation Editor features** | **Community Edition** | **Enterprise Edition** |
| Font and paragraph formatting   | + | + |
| Object insertion                | + | + |
| Transitions                     | + | + |
| Animations                      | + | + |
| Presenter mode                  | + | + |
| Notes                           | + | + |
| Slide Master                    | + | + |
| **Form creator features** | **Community Edition** | **Enterprise Edition** |
| Adding form fields              | + | + |
| Form preview                    | + | + |
| Saving as PDF                   | + | + |
| Role-matching colors for fields | + | + |
| **PDF Editor features**      | **Community Edition** | **Enterprise Edition** |
| Text editing and co-editing                                | + | + |
| Work with pages (adding, deleting, rotating)               | + | + |
| Inserting objects (shapes, images, hyperlinks, etc.)       | + | + |
| Text annotations (highlight, underline, cross out, stamps) | + | + |
| Redact                          | + | + |
| Comments                        | + | + |
| Freehand drawings               | + | + |
| Form filling                    | + | + |
| | [Get it now](https://www.onlyoffice.com/download-community?utm_source=github&utm_medium=cpc&utm_campaign=GitHubTrello#docs-community)  | [Start Free Trial](https://www.onlyoffice.com/download?utm_source=github&utm_medium=cpc&utm_campaign=GitHubTrello#docs-enterprise)  |

\* If supported by DMS.

## Need help? User Feedback and Support 💡

* **🐞 Found a bug?** Please report it by creating an [issue](https://github.com/ONLYOFFICE/onlyoffice-trello/issues).
* **❓ Have a question?** Ask our community and developers on the [ONLYOFFICE Forum](https://community.onlyoffice.com).
* **👨‍💻 Need help for developers?** Check our [API documentation](https://api.onlyoffice.com).