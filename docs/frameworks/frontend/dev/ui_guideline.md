# UI Guidelines

These guidelines serve as a reference for developers building Digital Blueprint (DBP) applications. They define how components and layouts must be implemented to ensure a consistent, accessible, and reproducible user experience across all apps. Topics are organized according to the table of contents.

## App Shell

The App Shell is the outermost structural frame of any DBP application. It loads before any activity content and provides the consistent layout within which all activities are rendered.

The App Shell consists of three main structural components:

1. Header `<header>` - Contains the main navigation elements [[Fig. 1]](#fig1)
2. Side Menu `<nav>` - Contains the activity navigation links [[Fig. 3]](#fig3)
3. Main Content Area `<main>` - Renders the current activity content [[Fig.4]](#fig4)

### App Shell Behavior

#### Loading State

The App Shell renders first, providing immediate visual feedback while activity content loads asynchronously.

#### Responsive Behavior

- Default layout uses the full App Shell with a maximum content width of 1400 px.
- At viewport widths of 870 px and below, the application automatically switches to the wide layout.

#### Theme Support

The App Shell supports theming via CSS custom properties (CSS variables). All App Shell components use the same variables as the rest of the application to ensure visual consistency.

- A mode toggle ![Main navigation](../../frontend/assets/ui_images/contrast.svg){ style="width:20px;" } in the main navigation is provided for theming
- Custom themes are implemented by overriding the CSS variables. See the [theming documentation](../user/styling.md#color-system) for a full list of available variables.

## Navigation

### Top Navigation

<figure id="fig1" style="margin:0;" markdown>

![Top navigation bar](../../frontend/assets/ui_images/top-nav-bar.svg){ style="width:100%; border: 1px solid black;" }

<figcaption><b>Fig. 1: Top navigation bar</b></figcaption>
</figure>

The top navigation [[Fig. 1]](#fig1) is placed in the slot "header" `<header>`. It is centered horizontally and contains the following elements:

- Menu toggle: opens the `<nav>` side menu and switches between standard layout and wide layout
- Dark/Light mode switch
- Language switch (EN / DE)
- Login / Logged-in user indicator
- Application logo

### Side Menu

<figure id="fig2" style="margin:0;" markdown>

![Listed activities in sidemenu](../../frontend/assets/ui_images/aside-menu.svg){ style="width:50%; border: 1px solid black; margin:0;" }

<figcaption><b>Fig. 2: Listed activities in sidemenu</b></figcaption>
</figure>

The side menu `<nav>` lists the available activities of the application [[Fig. 2]](#fig2).

- The active activity is displayed in bold and highlighted with a red vertical line on the left edge.
- Inactive activities are displayed in regular weight without a marker.

### Responsive behavior of the top navigation:

The following breakpoints govern responsive navigation behavior:

- At 1100 px and below, the `<nav>` side menu collapses into a dropdown that slides in from the top of the screen [Fig. 3](#fig3).
- At 490 px and below, the contrast switcher and language switcher move inside the dropdown to free space for the login name in the center [Fig. 3](#fig3).

<figure id="fig3" style="margin:0;" markdown>

![Top navigation on mobile](../../frontend/assets/ui_images/top-navigation-mobile.png){ style="width:50%; border: 1px solid black; margin:0;" }

<figcaption><b>Fig. 3: Responsive navigation: side menu as top dropdown with contrast and language controls moved inside</b></figcaption>
</figure>

## Activities

### Structure of an activity

Every activity [[Fig. 4]](#fig4)[[Fig. 5]](#fig5) must follow this fixed structure:<br>

1. The slot "headline" always contains:<br>
   a. `<p>` the app shell title (app name) rendered via the appshell title slot name="title"<br>
   b. `<h1>` the activity title. Activities must be named with a verb, as this communicates that it is an action the user can perform.
2. `<h2>` optional heading for introduction or section separation
3. Optional introductory text providing an overview of the activity
4. Activity content

<figure id="fig4" markdown>

![Standard activity layout (desktop)](../../frontend/assets/ui_images/dbp-app-structure_desktop.svg){ style="width:100%; border: 1px solid black;" }

<figcaption style="text-align: center;"><b>Fig. 4: Standard activity layout (desktop)</b></figcaption>
</figure>

<figure id="fig5" style="margin:0; text-align:left;" markdown>

![Standard activity layout (mobile)](../../frontend/assets/ui_images/dbp-app-structure_mobile.svg){ style="width:55%; border: 1px solid black; margin: 0;" }

<figcaption style="text-align: left;"><b>Fig. 5: Standard activity layout (mobile)</b></figcaption>
</figure>

## UI Flow

All UI flows follow one of two patterns. The appropriate pattern must be chosen based on the nature of the activity.

### Informational views

In information views, all UI elements are of equal weight. The user decides independently what to do next.
All buttons are equivalent (Secondary Button) [Fig. 11](#fig11). The user is not guided through a defined sequence.
Example: [ Clipboard Management activity](https://dbp-demo.tugraz.at/apps/activity-showcase/de/clipboard){:target="\_blank"}.

### Click-through flow

In a click-through flow, the developer defines the steps required to proceed.
A primary "call-to-action" button [[Primary-Button]](#primary-button) [[Fig. 12]](#fig12) always marks the next step.
See the [Buttons](#buttons) section for placement rules.

## Layout and Grid System

The DBP app supports two layout types, Standard Layout and Wide Layout, that the user can switch between by opening or closing the side menu. If the user closes the side menu, or if the viewport width drops below 1100 px, the application automatically switches to the wide layout across all activities. The selected preference is stored in local storage and persists across browser sessions.

### Layout Types

The DBP app supports two different layout types (Standard layout/ wide layout) that users can switch between opening the menu
![Menu button for opening the menu and switching layouts](../../frontend/assets/ui_images/menu-toggle.svg){ style="width:6%; border: 1px solid black; margin: 0;" }
in the main navigation. The menu is opened per default. If the user closes it, or if the viewport width drops below 1100px, the layout automatically switches to the wide layout across all apps.

The app shell stores the selected preference in local storage, ensuring it remains consistent when the browser is reopened.

#### Standard Layout

- Default layout for all apps in desktop view down to a viewport width of 1100 px [[Fig.6]](#fig6).
- The side menu `<nav>` is positioned on the left side of the screen.
- The main content area `<main>` occupies the remaining space and contains the active activity.
- Optimized for navigation-heavy workflows where frequent access to the side menu is required.

<figure id="fig6" style="width:100%;" markdown>

![Standard layout desktop visualization](../../frontend/assets/ui_images/template_desktop_standard.svg){ style="width:100%; border: 1px solid black; margin: auto;" }

<figcaption><b>Fig. 6: Standard layout desktop visualization.</b></figcaption>
</figure>

#### Wide Layout

At viewport widths of 1100px or less, the wide layout is the default [[Fig.7]](#fig7).
<figure id="fig7" style="width:100%;" markdown>

![Wide layout desktop visualization](../../frontend/assets/ui_images/template_desktop_wide.svg){ style="width:100%; border: 1px solid black; margin: auto;" }

<figcaption><b>Fig. 7: Wide layout visualization from viewport 1100px and below</b></figcaption>
</figure>

Above 1100px, users can switch to the wide layout by collapsing the side menu, allowing the main content area to expand to a maximum width of 1400px.
The side menu `<nav>` collapses into a dropdown positioned at the top of the screen. An icon + label in the top-left corner of the header opens this menu.
The main content area `<main>` spans the full width [[Fig.8]](#fig8).
Optimized for content-heavy workflows requiring maximum screen space, such as the Cabinet filter view, or for use on small laptop screens.

<figure id="fig8" style="width:100%;" markdown>

![Wide layout desktop visualization](../../frontend/assets/ui_images/template_desktop_wide1400.svg){ style="width:100%; border: 1px solid black; margin: auto;" }

<figcaption><b>Fig. 8: Wide layout visualization after collapsing the side menu</b></figcaption>
</figure>

### Maximum Content Width

The maximum content width is 1400 px. This limit applies regardless of whether the standard or wide layout is active. It prevents text lines from becoming too long to read and stops elements within <main> from being stretched excessively on large screens.

### Mobile XS (320px smallest viewport)

As one implement responsive design in apps, one has to check some elements for this breakpoint as the h2 tends to be too large for this view, regarding long words.

DBP currently tries to target "iPhone SE 1st gen" as the lowest supported (CSS) resolution: 320 x 568

See https://www.ios-resolution.com, https://www.mydevice.io/#compare-devices and https://en.wikipedia.org/wiki/IPhone_SE_(1st_generation) for more information.

## UI Elements

### Icon Library

DBP uses the icon set from https://lineicons.com/, which is license-free.

### Icons

Icons in the DBP app are classified into three categories based on function and interaction type:

- Decorative icons: visual aids only, no interaction required
- Interactive icons: standalone clickable elements used only when there is insufficient space for an icon + text button (e.g., in data tables [[Fig.14]](#fig14) or mobile views)
- Buttons with icon + text: the default and preferred form for all interactive actions

### Color of Icons

Icons have to be set in the `var(--dbp-on-secondary-surface)` color. Only the closing icon in modals is set with the color: `var(--dbp-accent)`.

### Decorative Icons

Decorative icons are not interactive and are therefore optional. If used, they must appear before a heading. Their size is determined by the font size of the associated heading. There are no restrictions on icon complexity for decorative use.

### Icon Selection for Buttons

The correct icon for a button is determined by the verb in the button label. For example, a button labeled "Edit mode" uses a pencil icon because the verb is "edit." Once an icon has been assigned to a verb, that icon must be used consistently for the same verb across all apps.

![Button for edit mode](../../frontend/assets/ui_images/dbp_ui_edit-mode.svg)

<figcaption style="text-align: left; margin:0;"><b>Correct: pencil icon assigned to the verb "edit."</b></figcaption>

If two buttons with the same icon would appear near each other, a new, distinct icon must be selected for one of them to avoid ambiguity.

![Button for edit permission](../../frontend/assets/ui_images/dbp_ui_edit-permission.svg)

<figcaption style="text-align: left; margin:0;"><b>Example: "Edit permission" uses a modified pencil icon to distinguish it from the standard "Edit" action.</b></figcaption>

### Buttons with Icon + Text

All interactive buttons must consist of an icon and a label text. The icon size inside a button is 22 x 22 px.
The label text describes the action using a verb, optionally followed by a noun for specificity. Buttons without icons are not permitted. Button labels always start with a capital letter.
When implementing icons, always include appropriate alt text or aria-attributes such as `aria-hidden="true"` to ensure accessibility. Icon sizing and styling must remain consistent throughout the application.

### Interactive Icons

Interactive icons are used only when there is not enough space for a full icon + text button. Typical contexts are data tables and mobile views. See also: Buttons with Icon + Text.

### Icon Size

<div id="icon-size"></div>
Inside buttons, icons are 22 x 22 px. When icons appear without a surrounding button (standalone interactive icons), the following sizing rules apply:

- The touch target must be at least 40 x 40 px.
- The icon itself must be between 22 x 22 px and 24 x 24 px, depending on the legibility of the symbol.

<figure id="fig9" style="margin:0; text-align:left;" markdown>

![Touch target size: 40 x 40 px container with icon inside](../../frontend/assets/ui_images/icon40x40.png){ style="width:55%; border: 1px solid black; margin: 0;" }

<figcaption style="text-align: left;"><b>Fig. 9: Touch target size: 40 x 40 px container with icon inside</b></figcaption>
</figure>

<figure id="fig10" style="margin:0; text-align:left;" markdown>

![Icon size inside the touch target: 24 x 24 px](../../frontend/assets/ui_images/icon20x20.png){ style="width:55%; border: 1px solid black; margin: 0;" }

<figcaption style="text-align: left;"><b>Fig. 10: Icon size inside the touch target: 24 x 24 px</b></figcaption>
</figure>

### Buttons

Every button consists of an icon and a label text. The label text describes the action using a verb, optionally followed by a noun for specificity. Buttons without icons are not permitted.
Button size is determined by a padding of 4 px (top/bottom) and 13 px (left/right), plus the length of the label text. If multiple buttons in a group occupy too much horizontal space, all buttons in that group collapse to icon-only. For icon sizing rules, see ([icon-size](#icon-size))

#### Single Button

A single button is aligned to match the text alignment of its containing section. For example, a button in a left-aligned text block is placed left-aligned. Exceptions apply in visually bounded areas such as modals, where a single button is placed to the right by default. See ([modals](#modals)) for modal-specific placement..

#### Button Groups

Button groups may consist of buttons and text elements. Text elements within a button group must be treated as buttons for alignment purposes.
When multiple buttons are present, they are distributed evenly across the full width of the section. Buttons with related functions may be combined into a logical group (a single `<div>`). That grouped element is then distributed evenly together with any standalone buttons. [[Fig.11]](#fig11)

<figure id="fig11" style="width:100%;" markdown>

![Buttongroups](../../frontend/assets/ui_images/buttongroup_desktop.svg){ style="width:100%; border: 1px solid black;" }

<figcaption><b>Fig. 11: Buttongroups</b></figcaption>
</figure>

#### Primary Button

CSS classes: `"button` and ` is-primary"`. The primary button always marks the next step or
call-to-action in the UI flow. In a Click-through flow, the primary button is placed at the far right. [[Fig. 23]](#fig23)

<figure id="fig12" style="margin:0;" markdown>

![Primary button](../../frontend/assets/ui_images/dbp_ui_primary.svg)

<figcaption style="text-align: left;"><b>Fig. 12: Primary button</b></figcaption>
</figure>

#### Secondary Button

CSS classes: `button` and `is-secondary`.
The secondary button is used for all actions that are not required for the main process flow. [[Fig. 11]](#fig11)

<figure id="fig13" style="margin:0;" markdown>

![Secondary button](../../frontend/assets/ui_images/dbp_ui_secondary.svg)

<figcaption style="text-align: left;"><b>Fig. 13: Secondary button</b></figcaption>
</figure>

#### Buttons in Responsive Web Design

In mobile view, buttons remain in their icon + text form unless there is insufficient space. If space is insufficient, buttons collapse to icon-only. In all other cases, buttons with icon + text expand to full width.

## Tables

DBP distinguishes between two table types: tables with fixed content [[Fig. 14]](#fig14) and data tables [[Fig. 16]](#fig16). The choice depends on whether the column structure is known in advance.
Depending on the use case, either endless scroll or pagination may be used. Endless scroll is used in the Nextcloud File Picker web component. Pagination is used in Formalize.
All tables are built using the [tabulator](http://tabulator.info/){:target="\_blank"} library.

The entire table uses a three-column structure: left, center, and right [[Fig. 14]](#fig14).

In case of a data table [[Fig. 16]](#fig16), the left and right columns are frozen (sticky) and remain visible at all times. The center section contains the variable data columns and scrolls horizontally, sliding beneath the sticky columns.

- Left column: checkbox and row ID.
- Right column: optional column settings icon in the table header row; at most a main-action icon and a kebab-menu icon for single actions in each data row.

### Tables with Fixed Content

Tables with fixed content [[Fig. 14]](#fig14) are used when the number and relative weight of columns is known in advance. Because column weights are defined, specific columns can be collapsed on smaller devices [[Fig. 15]](#fig15). Collapsed columns can be expanded again by the user. The collapse/expand control is a chevron icon placed in the first column of the affected row [[Fig. 14]](#fig14).

<figure id="fig14" style="width:100%;" markdown>

![Table with fix and selectable content (desktop)](../../frontend/assets/ui_images/fixed-tables-desktop.svg){ style="width:100%; border: 1px solid black;" }

<figcaption><b>Fig. 14: Table with fix and selectable content (desktop)</b></figcaption>
</figure>

<figure id="fig15" style="width:50%; margin:0; text-align:left;" markdown>

![Table with fix and selectable content (mobile)](../../frontend/assets/ui_images/fixed-tables-mobile.svg){ style="width:55%; border: 1px solid black; margin: 0;" }

<figcaption><b>Fig. 15: Table with fix and selectable content (mobile)</b></figcaption>
</figure>

### Data Tables

Data tables [[Fig. 16]](#fig16), [[Fig. 17]](#fig17) are used when the number or weight of columns is unknown, or when a large volume of data is expected. Because column widths cannot be predetermined, no columns can be collapsed. Instead, the table body scrolls horizontally.
The table has a three-column structure: a frozen left column, a scrollable center section, and a frozen right column. The left column always contains a checkbox and a row ID. The right column is always visible and contains an optional column settings icon in the table header. Each data row displays at most two icons there: an optional main-action icon and a kebab-menu icon for the remaining single actions.

<figure id="fig16" style="width:100%;" markdown>

![Datatable](../../frontend/assets/ui_images/data-tables-desktop.svg){ style="width:100%; border: 1px solid black;" }

<figcaption><b>Fig. 16: Datatable</b></figcaption>
</figure>

<figure id="fig17" style="width:50%; margin:0; text-align:left;" markdown>

![Datatable on mobile devices](../../frontend/assets/ui_images/data-tables-mobile.png){ style="width:55%; border: 1px solid black; margin: 0;" }

<figcaption><b>Fig. 17: Datatable on mobile devices</b></figcaption>
</figure>

#### Table Title

The table title uses an `<h3>` tag. An `<h2>` heading must appear before it in the document hierarchy for accessibility compliance. If no `<h2>` is present in context, the table title tag must be changed accordingly.
Table title styling: `font-size: 1.17em; border-bottom: 3px solid var(--dbp-primary)`.

<figure style="width:50%; margin:0; text-align:left;" markdown>

![Table title as rendered: styled with a primary-colored bottom border.](../../frontend/assets/ui_images/table-title.svg){ style="width:25%; margin: 0;" }

<figcaption><b>Table title as rendered — styled with a primary-colored bottom border.</b></figcaption>
</figure>

#### Table Actions

A multi-action button above the table opens a menu listing actions that apply to the entire table [[Fig. 18]](#fig18).

<figure id="fig18" style="width:50%; margin:0; text-align:left;" markdown>

![Table title and action dropdown example for tables](../../frontend/assets/ui_images/dbi-ui-tableTitle_actions-dropdown.png){ style="width:40%; border: 1px solid black; margin:0;" }

<figcaption><b>Fig. 18: Table title and multi action dropdown example for tables</b></figcaption>
</figure>

#### Table Searchbar

The search bar in the table is a magnifying glass icon that can be expanded to reveal text search and advanced search parameters. The advanced search options allow you to narrow down your search by column name and operators.

<figure id="fig19" style="width:70%; margin:0;" markdown>

![Searchbar](../../frontend/assets/ui_images/dbp-ui-searchbar.svg){ style="width:100%; border: 1px solid black;" }

<figcaption><b>Fig. 19: Searchbar</b></figcaption>
</figure>

#### Export Dropdown

An export button is placed at the far right of the table toolbar. It opens a dropdown with available export format options [See Fig.20](#fig20).

<figure id="fig20" style="width:50%; margin:0; text-align:left;" markdown>

![Export dropdown example for tables](../../frontend/assets/ui_images/dbp-ui-export-dropdown.png){ style="width:25%; border: 1px solid black; margin:0;" }

<figcaption><b>Fig. 20: Export dropdown example for tables</b></figcaption>
</figure>

#### Row Counter and Search Reset

By default, "n shown" (See [[Fig. 14]](#fig14), [[Fig. 16]](#fig16)) is displayed next to the entry count selector. When rows are selected, "n selected" is appended to the string.
"Reset search" is disabled by default and becomes active only after the user has interacted with the search controls.

#### Single Actions

Single actions apply only to the individual row. If there is only one single action, its icon appears directly in the right column; no kebab menu is needed. If there are multiple single actions, at most two icons may appear there: one for the main action and one for the kebab menu containing all other single actions. The developer decides which single action, if any, is the main action. If no main action is designated, all single actions are listed in the kebab menu, leaving only the kebab icon visible in the right column.

#### Table Footer

If a table contains more than 10 entries, pagination controls are displayed centered in the footer (pagination must be activated). The footer includes: current page indicator, navigation buttons for Next, Previous, First, and Last. On mobile devices, the footer is fixed to the bottom of the table.

## Modals

Modals are built using the `<dbp-modal>` component. Four types are distinguished: Detail Modals [[Fig. 23]](#fig23),
Modals with Tabs [[Fig. 24]](#fig24), Modals with Subtabs [[Fig. 25]](#fig25), and Modals with an Info Panel [[Fig. 26]](#fig26).

### Modal Header Slot

The <dbp-modal> component provides two header variants, the default header and the advanced header. The default header is used for smaller and simple modals, while the advanced header is used for modals that require additional context or navigation. The choice of header variant depends on the complexity of the modal's content and the user's needs.

**1. Default header** [[Fig. 21]](#fig21).

- `<h2>` small (`font-size: 1em`), light-weight title
- Close icon (X) in the top-right corner

<figure id="fig21" style="width:100%;" markdown>

![Modal Header light](../../frontend/assets/ui_images/modal-header-light.svg){ style="width:100%; border: 1px solid black;" }

<figcaption><b>Fig. 21: Modal Header light</b></figcaption>
</figure>

**2. Advanced header** [[Fig. 22]](#fig22).

- Icon + `<h2>` large
- Close icon (X) in the top-right corner

<figure id="fig22" style="width:100%;" markdown>

![Modal Header bold](../../frontend/assets/ui_images/modal-header-bold.svg){ style="width:100%; border: 1px solid black;" }

<figcaption><b>Fig. 22: Advanced header </b></figcaption>
</figure>

### Detail Modal

A detail modal is used to display a complete data record or to provide additional detail.
The modal title is in the upper-left corner and the close icon is in the upper-right corner
[[Fig. 21]](#fig21)[[Fig.22]](#fig22). Action buttons are positioned sticky at the bottom of the modal.

Example usage: [Formalize](https://github.com/digital-blueprint/formalize-app){:target="\_blank"} uses the detail modal to display a complete form submission entry.

<figure id="fig23" style="width:100%;" markdown>

![Detail modal: default header (small light title), scrollable content area, sticky Secondary and Primary buttons at the bottom](../../frontend/assets/ui_images/detail-modal-desktop.svg){ style="width:100%; border: 1px solid black;" }

<figcaption><b>Fig. 23: Detail Modal</b></figcaption>
</figure>

### Modal with Tabs

When a modal requires sub-navigation (e.g., switching between different storage locations for files),
tabs are added to the modal. Tabs are placed on the left side of the modal on desktop [[Fig.24]](#fig24).
On mobile devices, tabs move to the top of the modal beneath the modal header.
The modal title indicates the context of the dialog. A close icon is placed in the upper-right corner.
Example usage: [file handling webcomponents](https://github.com/digital-blueprint/toolkit/tree/main/packages/file-handling/src/file-source.js){:target="\_blank"}.

<figure id="fig24" style="width:100%;" markdown>

![Modal with tabs: advanced header (icon + large bold title), vertical tab list on the left (Active tab 1, Tab 2, Tab 3) with scrollable content area to the right](../../frontend/assets/ui_images/tab-modal-desktop.svg){ style="width:100%; border: 1px solid black;" }

<figcaption><b>Fig. 24: Modal with Tabs</b></figcaption>
</figure>

### Modal with Subtabs

Subtabs provide a second level of navigation within a tab. Subtabs are placed in the header area of the tab content.
On mobile, the primary tabs appear above the subtabs to maintain a clear navigation hierarchy.

<figure id="fig25" style="width:100%;" markdown>

![Modal with Subtabs: advanced header, vertical tab list on the left, horizontal subtabs (Active subtab, Subtab) in the tab content header, scrollable content section below](../../frontend/assets/ui_images/subtab-modal-desktop.svg){ style="width:100%; border: 1px solid black;" }

<figcaption><b>Fig. 25: Modal with Subtabs</b></figcaption>
</figure>

### Modal with Info Panel

An expandable info panel provides additional information, such as legends or hints. The trigger can be placed anywhere in the modal; in this example, it is in the footer. When expanded, the panel matches the height of the modal content. The panel content is scrollable, while its header remains sticky. The panel is closed by clicking its header with the left-pointing chevron icon. On mobile devices, the panel expands downward and can be collapsed again [[Fig. 27]](#fig27).

<figure id="fig26" style="width:100%;" markdown>

![Modal with expanded info panel next to the modal content](../../frontend/assets/ui_images/Modal_info_panel.svg){ style="width:100%; border: 1px solid black;" }

<figcaption><b>Fig. 26: Modal with Info Panel on desktop</b></figcaption>
</figure>

<figure id="fig27" style="width:33%; margin:0;" markdown>

![Responsive modal with expanded info panel below the modal content](../../frontend/assets/ui_images/Modal_info_panel_mobile.svg){ style="width:100%; border: 1px solid black;" }

<figcaption><b>Fig. 27: Modal with Info Panel on mobile</b></figcaption>
</figure>

### X and Cancel Buttons

Every modal includes a close button labeled "X" in the upper-right corner. This button closes the modal without making any changes.
If the modal requires user input (e.g., overwriting a file, saving a filter), it must include both a "Cancel" button and a "Save" / "Apply" / "OK" button. The "Cancel" button behaves identically to the "X" button: it stops the active process and closes the modal without applying any changes. The "Save" / "Apply" / "OK" button commits the changes and closes the modal.
If the modal is informational only (e.g., a preview or directory selection), a "Cancel" button is not required. An optional "OK" button may be added to confirm that the user has acknowledged the information.

## States and Interaction Design

### Hover State

The CSS variable `--dbp-override-hover-background-color` is available on all interactive elements that support a hover color, but has no value by default. To provide visual feedback on hover, assign a color to this variable.
No specific hover appearance is prescribed for any individual interactive element. Elements are designed to communicate their interactivity through their default appearance: buttons look like buttons, links are underlined.

### Active State

The active state is always indicated by the `var(--dbp-accent)` color and `font-weight: bold`.
The inactive counterpart uses `font-size: 0.85rem`.

- Active activities in the side menu and active subtabs are highlighted with bold text and a vertical
  accent-colored line on the left edge. [[Fig.28]](#fig28)
- Active tabs display colored icons and bold text [[Fig.29]](#fig29). Same applies for active subtabs [[Fig.30]](#fig30).

<figure id="fig28" style="margin:0;" markdown>

![Active activity in the side menu: bold text with a red vertical accent line on the left](../../frontend/assets/ui_images/active-activity.svg){ style="margin:0;" }

<figcaption style="text-align: left;"><b>Fig. 28: Active activity in the side menu: bold text with a red vertical accent line on the left</b></figcaption>
</figure>

<figure id="fig29" style="margin:0;" markdown>

![Active tab vs. two inactive tabs](../../frontend/assets/ui_images/active-tab.svg){ style="margin:0; border: 1px solid black;" }

<figcaption style="text-align: left; margin:20px 0;"><b>Fig. 29: Active tab vs. two inactive tabs</b></figcaption>
</figure>

<figure id="fig30" style="margin:0;" markdown>

![Active subtab (left) vs. inactive subtab (right)](../../frontend/assets/ui_images/active-subtab.svg){ style="margin:0;" }

<figcaption style="text-align: left; margin:20px 0;"><b>Fig. 30: Active subtab (left) vs. inactive subtab (right)</b></figcaption>
</figure>

Toggle switches are off by default, using the `var(--dbp-muted)` color. When activated, the color changes to `var(--dbp-info)`.

<figure id="fig31" style="margin:0;" markdown>

![Example: Toggle Switch](../../frontend/assets/ui_images/toggleswitch.png){ style="margin:0; width:35%;" }

<figcaption style="text-align: left; margin:20px 0;"><b>Fig.31: Toggle Switch</b></figcaption>
</figure>

### Focus

No custom focus style is currently defined. The browser default focus indicator is applied. A more prominent focus style is recommended for future implementation to improve accessibility, particularly in high-contrast contexts.

### Disabled State

Disabled elements are rendered at `opacity: 0.5`. They remain visually recognizable but are not interactive. This applies to buttons and links that are temporarily unavailable.
Example: In [Formalize](https://github.com/digital-blueprint/formalize-app){:target="\_blank"}, the submission button remains disabled until all required fields have been completed.

<figure id="fig32" style="margin:0;" markdown>

![disabled state button 50% opacity](../../frontend/assets/ui_images/disabled_state.svg){ style="margin:0;" }

<figcaption style="text-align: left; margin:20px 0;"><b>Fig. 32: Disabled State button at 50% opacity</b></figcaption>
</figure>

### Loading State

A spinning icon indicates that a loading process is in progress. It does not communicate the expected duration. The spinner provides visual confirmation that the system is processing the user's request.

See also: [Toolkit-Showcase > Mini Spinner](https://dbp-dev.tugraz.at/apps/toolkit-showcase/de/common)

### Feedback

Visual feedback on hover is disabled by default and can be enabled by setting `--dbp-override-hover-background-color`. Without it, the completion of the triggered action provides feedback: a new window opens, a modal closes, or a result is displayed.

### Error Handling

Notification are built using the `<dbp-notification>` component. They are displayed at the top of the screen by default to communicate information, success, status updates, or errors. The placement can be also changed (Eg. Within a modal).
The notification width can be customized per app by setting the --dbp-notification-max-width CSS variable on the dbp-notification host element, e.g. ".my-app dbp-notification { --dbp-notification-max-width: 20rem; }".
Notifications can be dismissed manually via an "X" button and may include a countdown timer that can be configured as needed.
Errors may also be displayed within a notification banner. In this case [[Fig.33]](#fig33), the banner includes a clear error message and the relevant contextual data.

<figure id="fig33" style="width:45%;" markdown>

![Notification banner (error type): bold title "Item deleted", message body with item ID and event ID, countdown progress bar at the bottom, dismiss button (X) top-right](../../frontend/assets/ui_images/error-notification.png){ style="width:100%; border: 1px solid black;" }

<figcaption><b>Fig. 33: Notification banner (error type)</b></figcaption>
</figure>

Every error outside of a notification banner must include a meaningful error message and the warning-high.svg icon
in the color `var(--dbp-danger-surface-border-color)`.

<figure id="fig34" style="width:100%;" markdown>

![An highlighted error occurs in the App esign](../../frontend/assets/ui_images/error_handling_esign.png){ style="width:100%; border: 1px solid black;" }

<figcaption><b>Fig. 34: Highlighted Error in the App "Esign"</b></figcaption>
</figure>

## Animations

The DBP app uses a small set of functional animations. All animations serve a specific purpose, communicating state changes or system processes, rather than being purely decorative.

### Toggle Switch Animation

When the toggle switch changes between On and Off states, the toggle knob slides smoothly to indicate the transition.
See [[Fig.31]](#fig31) for the two states.

### Modal Animation

Modals open as popup overlays without a transition animation. They appear instantaneously.
Specifically the info panel of an info modal on desktop slides out to the right of the modal when opened and slides back in when closed. On mobile devices, the info panel slides down below the modal content when opened and slides back up when closed. See [[Fig.26]](#fig26).

### Responsive Side-Menu Animation

In responsive layouts, the side menu (e.g., the Cabinet filter panel) slides in from the left edge of the viewport as an additional panel. After the user has applied filters, the panel slides back out of the viewport when closed via the X button.

### Loading Animation

The spinning icon used to indicate loading processes is classified as an animation element. It provides continuous visual feedback during wait times.

## Colors

DBP apps define colors exclusively via CSS custom properties (CSS variables).
Hard-coded color values and hard-coded border colors must not be used.
A complete description of the color system and available variables is provided on the [theming page](../user/styling.md#color-system).
CSS variables are accessed using the `var()` function.

All CSS variables can be used in component code without the "override" prefix. Example:

```css
.any-selector {
  color: var(--dbp-accent);
}
```

Variables with the prefix `override` are intended for integrators and must only be set in the `index.html`.
Values set in `index.html` with the `override` prefix propagate to the corresponding internal variables
(without the prefix). This mechanism allows multiple themes to be mapped to a single variable set, and
enables components to use variables internally without the `override` prefix.

For reference on CSS custom properties, see [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties){:target="\_blank"}.

## Heading Hierarchy

The DBP app uses a defined typographic hierarchy. Each heading level has a specific purpose and must be used accordingly. The following rules apply:
Use semantic HTML elements (`<h1>` through `<h6>` and `<p>`) for correct document structure and [Accessibility](./accessibility.md#fontsize).

- Do not skip heading levels.
- Use rem/em values instead of px values.
- Apply line-height: 1.5 for body text and line-height: 1.2–1.3 for headings.

### `<h1>`

The `<h1>` tag is used exactly once per page and represents the active activity name.
The only exception is the welcome page, where the application name is displayed as `<h1>` instead of an activity name.

### `<h2>`, `<h3>`, `<h4>`

The `<h2>` tag is used in the content area of an activity whenever a new section or segment requires a title.
Every subdivision of `<h2>` content must use `<h3>`, every subdivision of `<h3>` must use `<h4>`, and so on.
Heading levels must not be skipped.

### Typography Size Table

| Element | px    | rem/em | Usage                                                                            |
| ------- | ----- | ------ | -------------------------------------------------------------------------------- |
| H1      | 32    | 2      | Site title only                                                                  |
| H2      | 24    | 1.5    | Activity names, major section titles, modal titles, hitbox titles                |
| H3      | 18.72 | 1.17   | Content section titles, filter section names, modal section titles, table titles |
| H4      | 17.6  | 1.1    | Subsections, important content groupings like in modals (cabinet)                |
| H5      | 16    | 1      | Minor section titles, emphasized text                                            |
| H6      | 16    | 1      | Minor section titles, emphasized text                                            |
| `<p>`   | 16    | 1      | Body text, general content                                                       |

### Typography Styling

All headings in the content area (`<h1>` through `<h6>`) use `font-weight: 300` (Light).
In modals, all headings, including table headings, must use `font-weight: 600` (Semi-bold).
See [[Fig.16]](#fig16) (Data Tables). Semi-bold must also be applied whenever contrast with adjacent body text
is needed, for example for labeled data in lists in Cabinet App[[Fig.35]](#fig35).

<figure id="fig35" style="width:100%;" markdown>

![Example of highlighting text header in bold font compared to data](../../frontend/assets/ui_images/cabinet_person-modal-list.svg){ style="width:100%; border: 1px solid black;" }

<figcaption><b>Fig. 35: Example of highlighting text header in bold font compared to data</b></figcaption>
</figure>

## Accessibility Guidelines

Regarding design and structure, you must ensure WCAG 2.1 AA compliance for all DBP applications. The following accessibility requirements are mandatory for all UI implementations. For detailed guidelines, refer to the [Accessibility guide](./accessibility.md):

Table of Content:

- [Keyboard-friendly ](./accessibility.md#keyboard-friendly)
- [Colors & Minimal Contrast Level ](./accessibility.md#colors-minimal-contrast-level)
  - [Minimal Contrast Level ](./accessibility.md#minimal-contrast-level)
  - [Include a Text or Icon cue for colored information ](./accessibility.md#include-a-text-or-icon-cue-for-colored-information)
- [Fontsize ](./accessibility.md#fontsize)
- [Touchtarget Size](./accessibility.md#touchtarget-size)
- [Hierarchy of Headlines ](./accessibility.md#hierarchy-of-headlines)
- [Text alternatives](./accessibility.md#text-alternatives)
  - [Non Text content: ALT attribute ](./accessibility.md#non-text-content-alt-attribute)
  - [Link titles ](./accessibility.md#link-titles)
  - [Labels for User input](./accessibility.md#labels-for-user-input)
