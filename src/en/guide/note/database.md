# Database

::: info `v0.8.0+`
Upgrade PileaX to v0.8.0 to use database.
:::

<VpvImage
:imageConfig="{
image: '/images/en/note/database.gif',
image_dark: '/images/en/note/database-dark.gif',
}"
enableZoom
/>

## 1. What Is a Database

In PileaX, a database is a **collection of pages**, which can be understood as a multi-dimensional table. Each entry is an independent page, not a static row of data in an ordinary spreadsheet. You can open an entry and work with it just like any regular note: write body text, insert images, embed AI-generated content blocks, and use properties to give it structured labels and metadata.

What makes the PileaX database unique is the unification across three levels:

- **Each entry is its own page**: Entry body text is written using PileaX's Notion-style block-based editor, which supports 15+ custom extensions and 50+ built-in components. Markdown is stored natively and can be imported and exported at any time.
- **Properties make entries organizable**: Through properties such as text, number, single-select, multi-select, date, and checkbox, you can add context, labels, and links to entries, turning a group of pages from "scattered notes" into a "queryable collection."
- **Views present the same set of data in different ways**: Data is stored only once; views answer the question "How do I want to look at it right now?" Table views are suitable for data entry and verification, while list or gallery views are suitable for browsing and focusing.

A database is not a "table tool" detached from the note system; it is a structured extension of note-taking capabilities. Every piece of body text you write in a database entry is still a note in the knowledge base; every property you set for an entry is an anchor for that note in the larger knowledge network.

## 2. Core Concepts

### 2.1 Entries Are Pages

This is the most fundamental difference between the PileaX database and an ordinary spreadsheet. In a spreadsheet, a row of data is the endpoint; in a PileaX database, a row of data is only the entry point.

Click the title of any entry to open its standalone page. On this page, you can:

- Write detailed explanations with the block-based editor, using 50+ built-in components such as columns, tables, code blocks, and quotes;
- Invoke the AI menu directly in the body text to polish, expand, or summarize, or generate content inline through an AI Block;
- Embed or link to other notes and book excerpts in the knowledge base, making the entry a node in the knowledge network;
- View and edit all property values of the entry.

### 2.2 Properties

Properties are the "columns" of a database and determine what structured information each entry carries. The property system can cover a wide range of needs, from basic metadata to rich-content references.

**Basic property types** (subject to the actual version):

| Property Type | Description | Typical Use |
|---------------|---|---|
| Text          | Single-line or multi-line text | Title, description, notes |
| Number        | Numeric field | Priority, rating, progress |
| Single select | Predefined options, one value | Status, category |
| Multi-select  | Predefined options, multiple values | Tags, topics |
| Date          | Date and time | Due date, reading date, publication date |
| Checkbox      | Boolean value | Completed, archived |
| URL           | Text | Links |
| Phone         | Text | Contact information |
| Email         | Text | Contact information |
| **Secret**    | Encrypted text | Passwords, private content |

When filtering or sorting in a view, properties are the basis for these operations; in relation scenarios, properties are the bridge between entries.

### 2.3 Views

A view is a way to look at a database. The same database can have multiple views, and each view stores its own layout, filter conditions, sorting rules, and property show/hide configuration.

Common uses of views include:

- **Table view**: A compact grid layout, suitable for quick entry, batch modification, and verification. The default view is usually this type.
- **List / Gallery view**: Presents entries in a more focused way, suitable for browsing summaries, covers, or key fields, reducing the visual noise of tables.

## 3. Creating and Setting Up a Database

### 3.1 Creating

In PileaX, the entry point for creating a database is the same as for creating a regular note: create a new page and select the database type (usually starting with a table), or use the slash command `/database`. When creating one, you can start from blank or create variant views based on existing data sources in the workspace.

### 3.2 Adding Entries

After a database is created, the first thing to do is add entries. Each entry is a page, and its title is its first property.

The body space of an entry is open. You do not need to choose between "filling in properties" and "writing content"—both are done on the same page.

### 3.3 Defining Properties

Add properties according to the needs of what you are managing. It is recommended to start with core fields and avoid defining too many properties at once, which can create data-entry burden. Properties can be added, modified, or reordered at any time; existing entry data will not be lost due to property changes.

The "options" configuration in property definitions (such as selectable values for single-select/multi-select) is also part of the database structure. In team collaboration scenarios, note that changes to property options affect all views and all members using the database.

### 3.4 Configuring Views

Creating separate views for different viewing intentions is a key step in making a database go from "usable" to "pleasant to use." A practical starting point is:

- **Entry view**: Table layout, showing all properties, sorted by creation time in descending order, for daily adding and modification.
- **Focus view**: Table or list layout, with filter conditions applied (e.g., "due this week", "status is not completed"), showing only entries that currently need attention.

Each view's name, layout, visible properties, and filter/sort conditions can be edited independently. Views share data but do not share configuration.

## 4. Filtering and Sorting

Together, these operations constitute the database's "queryability"; they act at the **view level** and do not change the underlying data.

**Filtering** narrows the range of visible entries. You can filter by one or more property conditions.

**Sorting** arranges entries by one or more properties. Sorting can be performed by text, number, date, and other properties, and supports ascending and descending order. In a table view, the sorting result is directly reflected in the order of rows; in a Kanban view, sorting affects the arrangement of cards within columns.

## 5. Relations and the Knowledge Network

**Relations** can be established between database entries. Relations are bidirectional: if a record in the "Projects" database is related to several entries in the "Tasks" database, then those tasks can be seen in the project entry, and the associated project can also be traced back from the task entry.

The significance of this mechanism goes beyond the notion of a "foreign key." PileaX's knowledge-base philosophy is based on interlinked notes, and database relations extend this linking capability to structured data. A database entry is no longer an isolated row but a node in the knowledge network; the relationship between it and another entry is itself queryable and displayable information.

## 6. Integration with Notes, AI, and Collaboration

### 6.1 Note-taking Capabilities

The body of a database entry uses exactly the same editor as regular notes—the Yiitap editor. This means database entries naturally enjoy all the capabilities of the note system: block-level drag-and-drop and sorting, Markdown copy/paste and import/export, global search, version history, custom styles, and more.

An entry can be favorited, searched, and linked from other notes just like any other note. A database does not "downgrade" the note identity of an entry; instead, it adds a structured organizational dimension to notes.

### 6.2 AI Capabilities

AI integration runs throughout the writing process of database entries:

- **AI menu**: Polish, expand, summarize, emoji-enhance, and perform other operations on selected text;
- **AI Block**: Generate AI content inline in the entry body using custom prompts;
- **AI Chat**: Maintain a persistent AI chat panel while editing entries, treating AI as a collaborator in the writing process rather than a post-hoc tool.

The structured properties of a database also provide queryable context for AI. When you ask database-related questions in AI Chat, entries and their property values can serve as the basis for retrieval and reasoning.

### 6.3 Collaboration

As pages, database entries also run on this collaboration foundation. Team members can edit the body of the same entry simultaneously, and changes to property values are synchronized in real time.