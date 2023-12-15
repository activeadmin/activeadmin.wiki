**These are work-in-progress notes for the next major version of ActiveAdmin that is currently in development**. 

Part of the upgrade project is to update our docs to use a simple, off-the-shelf tool like VitePress, so we are using the wiki temporarily to contain these notes as we work on the next major version.

## ActiveAdmin v4

ActiveAdmin v4 is built for a host app that uses `cssbundling-rails` (TailwindCSS) and `jsbundling-rails` (Flowbite and Rails UJS). Partials can be modified to support a different asset management library, e.g. Shakapacker.

Important: the add/remove functionality for has-many forms remains supported, but there is **no has-many-sortable functionality** in this release. If that is a critical need, **do not upgrade**. We are open to proposals from the community as we have no plans on adding that functionality. We don't use the belongs_to/navigation_menu customization feature so you may encounter issues. 

### Breaking Changes
- Webpacker support through config has been removed. You can now add or replace the HTML head defaults to use Webpacker, Shakapacker, etc.
- jQuery and jQuery UI have been removed.
- The Columns component has been removed. Replace each with div tags and use TailwindCSS classes (grid, flex, etc.) on the parent div for desired breakpoints.
- Sidebar base class has changed from Panel to Component for custom content and styling. If you still want a panel, just add a panel around the contents of your sidebar section with the original title.
- Show page `attributes_table` is no longer wrapped in a Panel by default. If you still want a panel, just wrap the `attributes_table` with one and the desired title.
- Removed `Panel#header_action` method.
- StatusTag no longer adds the given label as a CSS class. The only classes applied by the component are: status_tag, yes, no, unset. Use the `class: ...` option to add your own classes dynamically.
- The IndexAsBlog, IndexAsBlock and IndexAsGrid components have been removed. If you need a custom index page, please create your own custom index-as class which remains supported.
- Batch Actions Form DSL has been removed but replaced with custom form and modal support. More below.
- An ActiveAdmin::Component will no longer generate and add a CSS class using the component class name by default unless given. 
- Custom `action_item` links are no longer styled by default. Add your own CSS class(es) or use the action_item_button class.
- Typographic elements (e.g. headings, lists) are not styled by default. Use Tailwind’s official Typography plugin or add your own alternative, using a scoped class. 
- The `<body>` element now uses data attributes instead of classes for dynamic values e.g. controller or action name.
- If calling `active_admin_comments` directly, replace with `active_admin_comments_for(resource)`

### Enhancements:
- Dark mode theme
- Mobile web support
- StatusTag by default now uses separate labels for `false` ("No") and `nil` ("Unknown") with locale overrides available.
- jQuery UI Datepicker has been replaced with a native HTML date input. If you prefer a custom date picker, you can now apply your own.
- Batch Actions Form DSL has been removed. You can now specify a partial and modal-id trigger to supply your own custom modal form. Clicking the batch action with that config will open the modal and a JS event will automatically apply so when that form is submitted, your batch action will receive the given inputs as before. Flowbite JS is used but since a batch action allows setting HTML data attributes, you can use your own modal library too.
