**These are work-in-progress notes for the next major version of ActiveAdmin that is currently in development**. 

Part of the upgrade project is to update our docs to use a simple, off-the-shelf tool like VitePress, so we are using the wiki temporarily to contain these notes as we work on the next major version.

## ActiveAdmin v4

ActiveAdmin v4 relies on `cssbundling-rails` using TailwindCSS and Flowbite. Our custom JS is served using Sprockets and has been rewritten using current standards so jQuery and jQuery UI have been removed.

Important: the add/remove functionality for has-many forms remains supported, but there is **no has-many-sortable functionality** in this release. If that is a critical need for your integration, **please, do not upgrade**. We are open to proposals from the community as we have no plans on adding that functionality.

### Breaking Changes
- Webpacker support has been removed.
- jQuery and jQuery UI have been removed.
- UnsupportedBrowser component has been removed.
- Sidebar base class has changed to Component from Panel and the default title has been removed to allow for more content and styling. If you still want a panel, just add a panel around the contents of your sidebar section with the original title.
- Show page `attributes_table` is no longer wrapped in a Panel by default. If you still want a panel, just wrap the `attributes_table` with one and the desired title.
- Panel no longer has a `header_action` method.
- StatusTag no longer adds the given label as a CSS class. The only classes applied by the component are: status_tag, yes, no, unset. Use the `class: ...` option to add your own classes dynamically.
- The prebuilt IndexAs components, other than `IndexAsTable`, have been removed. If you need a custom index page, please create your own custom index-as class which remains supported.
- Columns component no longer has any custom properties. It uses a CSS Grid to create an even set of columns that can be modified with TailwindCSS classes e.g. modify for smaller viewports. This component is now deprecated as it can be replicated with matching HTML elements and a CSS class.
- Batch Actions Form DSL has been removed but replaced with custom form and modal support. More below.
- Clearing filters now just reloads the collection page.
- The `dropdown: true` support has been removed from IndexAsTable `actions` method.
- The `<body>` element now uses data attributes instead of classes for dynamic values e.g. controller or action name.

### Enhancements:
- DropdownMenu `item` method now accepts a block so you can add something other than a link e.g. horizontal divider.
- StatusTag by default now uses separate labels for `false` ("No") and `nil` ("Unknown") with locale overrides available.
- jQuery UI Datepicker has been replaced with a native HTML date input. If you prefer a custom date picker, you can now apply your own.
- Batch Actions Form DSL has been removed. You can now specify a partial and modal-id to supply your own custom modal form. Clicking the batch action with that config will open the modal and a JS event will automatically apply so when that form is submitted, your batch action will receive the given inputs as before.
