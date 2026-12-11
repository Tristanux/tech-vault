---
tags: [charsheets, spec]
---

# CharSheets — Functional Specification (v2)

> Updated 2026-06-22 after domain modeling session. See [CONTEXT.md](https://github.com/charles-Chrismania/CharSheets/blob/main/CONTEXT.md) for the canonical glossary and `docs/adr/` for architecture decisions.

## 1. Initial need

I play TTRPGs with my friends, sometimes online, sometimes IRL, and I need a way for everyone to simply and quickly access their character sheet.
The existing products are not enough for the following reasons:
- Baked into full virtual tabletop software (Roll20, Foundry, Alchemy)
- Expensive subscriptions with lots of unrelated features
- Locked into a single game system
- D&D Beyond: heavy and requires buying books online, even if I already have them physically
- Too much complexity and validation rules, I want the freedom of a paper sheet

So I'll make my own.

## 2. Core Vision

A web-based, highly flexible application for managing RPG character sheets. A digital, customizable replacement for physical character sheets, prioritizing user data control and portability. The application never constrains what a player writes in their sheet, content is freeform, just like paper.

## 3. Key Concepts

| Term | Definition |
|------|-----------|
| **Sheet Template (Template)** | The HTML/CSS structure defining the layout of a character sheet — boxes, fields, labels, and their positioning. System-specific (e.g., D&D5) and reusable across many characters. |
| **Character Sheet (Sheet)** | A filled-in instance of a Template, representing one specific player character with their values, stats, and notes. Always created from a Template. |
| **User** | An account-holder who signs into the application. Users create Sheets, share them with other Users, and manage their own data. |
| **Player** | A label stored in a Sheet's metadata indicating who plays that character in-game. Not tied to a User account. |
| **Creator** | The User who created a Sheet. Retains full control: edit, delete, share, revoke access, see Private Notes. |
| **Inherent Properties** | Immutable: Creator (User), Template, creation date. Set at creation and never changed. |
| **Metadata** | Optional editable labels: Player, Campaign, GM, Setting, Status (alive/dead), Description, System. |
| **System** | The game system a Sheet belongs to (e.g., "D&D5"). Used to categorize Templates and filter Sheets. Editable by the Creator. |
| **Private Notes** | Free-text notes visible only to the Creator. Never exposed via sharing, export, or clone. |
| **Template Version** | A version identifier on each published Template. Used during import/export to detect layout compatibility. |

## 4. Sheet Templates

A Template is a self-contained HTML file with CSS. It defines the visual layout of a character sheet using standard web technologies — containers, input fields, labels, tables, all styled and positioned on a page. The first shipped Template will be D&D5's classical sheet.

**Design decision:** Templates are HTML/CSS, not a custom DSL. Only the app maintainers create Templates initially. If user-contributed Templates are added later, this decision will be revisited for security. (See ADR-0002.)

**Template Library** — the collection of available Templates. System-provided only for now. Users browse the library when creating a new Sheet.

## 5. Data Management & Persistence

All Templates and Sheets are stored server-side, ensuring availability and cross-device synchronization.

**Autosave:**
- Immediate save when creating a new Sheet.
- Periodic autosave while editing (no manual save button).
- A status indicator shows "last saved X minutes ago."
- Closing the tab prompts a confirmation if there are unsaved changes.

**Conflict resolution:** Last-write-wins at the whole-Sheet level. When a Sheet is shared with read/write access, a **Write Access Warning** is shown to all editors.

**Export:**
- **PNG / JPG** — visual render of the Sheet as displayed. Format choice: JPG for smaller files, PNG for lossless.
- **XML** — machine-readable data export. Contains all template field values, metadata, and the Template reference (with Template Version). Creator exports include Private Notes; shared-User exports exclude them.
- **Future: PDF** — visual render paginated for printing.

**Import:**
- Creates a new Sheet from an XML export file.
- Inherent Properties reset to the importing User and current date.
- The system validates Template Version compatibility — import may be rejected or require manual mapping if the Template has changed.

## 6. Sharing

Sharing works via a unique, shareable URL (similar to Google Docs). No need for users to be direct contacts within the application.

**Permission levels:**
- **Read-only** — view the Sheet, export (excluding Private Notes), clone.
- **Read/write** — all of the above, plus edit template field values.

**Boundaries:**
- Shared Users never see Private Notes, regardless of permission level.
- Shared Users cannot delete the Sheet or re-share it.
- Only the Creator can manage sharing (grant, change permissions, revoke).
- The Creator can revoke access at any time.
- A **Write Access Warning** is displayed on the Sheet page when read/write sharing is active.

## 7. User Experience

### 7.1 Account Management

- Sign up with email, password, and display name.
- Email verification is required before the account is active.
- Sign in with email + password.
- Password reset flow included.
- **Future: User Page** — change display name, delete account.
- **Future: OAuth** — sign-in with third-party providers (Google, Meta, Amazon).

### 7.2 Dashboard

The landing page after sign-in. Displays all non-archived Sheets in a grid of cards, sorted by most recently modified. Each card shows:
- A thumbnail preview of the Sheet
- Key metadata (Player, Campaign, System, Status)

Actions available from the Dashboard:
- Select a Sheet to open it (new tab)
- Create a new Sheet
- Share, modify metadata, delete, archive, or export a Sheet

### 7.3 Sheet Page

Renders the Sheet as a styled, paper-like document. Editing is click-to-edit — click or double-click any field to edit it; click away or press Enter to save and return to styled display. Checkboxes and other interactive elements work directly.

- All value fields are freely editable. No validation rules — you can type "candy" into your Strength score. The system never rejects or corrects input. (See ADR-0001.)
- **Future:** Template macros for automated calculations (e.g., "AC = 10 + DEX mod"). If a field value is not a valid type for the calculation, the result displays "?" or an error — the field value itself is never altered.
- Private Notes section, independent of the Template, visible only to the Creator.
- Autosave status indicator: "last saved X minutes ago."
- Write Access Warning if the Sheet is shared with read/write access.
- Actions: share, modify metadata, delete, archive, export.

### 7.4 Create a New Sheet

Three creation paths:
1. **From a Template** — select a Template from the library, get a blank sheet with all fields empty.
2. **Clone an existing Sheet** — copies all template field values, but resets Metadata to blank, strips Private Notes, and assigns the current User as Creator. The clone is fully independent (no sharing links carry over). Intended for: starting from a pre-filled sheet, or testing changes without affecting the original.
3. **Import a local XML file** — creates a new Sheet from an exported XML file. Inherent Properties reset.

### 7.5 Lifecycle

| State | Description |
|-------|-------------|
| Active | Visible on the Dashboard, editable, shareable. |
| Archived | Soft-deleted. Hidden from Dashboard and shared Users' views. Data preserved. Creator can restore at any time. |
| Deleted | Permanent removal of all data. Irreversible. Only the Creator can delete. |

## 8. Design Decisions (ADRs)

- **ADR-0001:** Sheets have no content validation. Users can input anything. This is deliberate and non-negotiable — the app is paper, not a rules engine.
- **ADR-0002:** Templates are HTML/CSS, not a custom DSL. Pragmatic for maintainer-only Templates. Revisit if user-contributed Templates are added.

## 9. Future Improvements

- **OAuth** — sign-in with third-party providers (Google, Meta, Amazon)
- **Template Builder** — drag-and-drop visual editor for creating and modifying Templates. Modular Components: arrange blocks, sub-blocks, and fields. Dynamic elements: extendable lists, resizable containers.
- **PDF Export** — render Sheets as paginated PDF for printing
- **User Page** — allow Users to change their Display Name and delete their account
- **Themes** — light and dark mode
- **Save Button** — a "fake save" button with Ctrl+S hotkey that feels responsive but batches operations in the background
