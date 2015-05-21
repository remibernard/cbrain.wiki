#### **Custom Viewers**

In order to display a file's contents to a CBRAIN user, an object called a viewer must
be provided for the userfile's type. A single userfile type can have multiple viewers
(the user will be allowed to choose between them) and a viewer can be used for
multiple userfile types. These viewers are mainly named wrappers around the view partial
used to display the contents of an userfile. The `Userfile` class' `has_viewer` method
is used to add viewers to userfiles:

```ruby
class MyDataFile < SingleFile
  # ...

  has_viewer :name => "Extracted data view", :partial => :extracted_data

  # ...
```

The following parameters are available for `has_viewer`:
 - `name`: **(mandatory)** Pretty name to display in the viewer selection list.
 - `partial`: **(mandatory)** View partial to display the userfile's contents.
 - `if`: Condition to check on the userfile for this viewer to be available. A
 block expecting a single argument (the userfile to check against) is required.
 For example; `:if => Proc.new { |userfile| userfile.file_extension == '.dat' }`.
 - `full_page?`: Whether or not the viewer partial requires a full CBRAIN page
 layout. Pass `true` if the viewer expects jQuery or CBRAIN's CSS rules to be
 available, for example.

Within the view partial (`partial` parameter of `has_viewer`), the following
instance variables are available:
 - `@userfile`: Userfile to display the contents of. Note that, in some special cases,
   this userfile might be missing some cache and/or data provider related attributes.
   Check for their presence (`@userfile.respond_to?(:some_cache_method)` first.
 - `@page_type`: Type of CBRAIN page the viewer is to be rendered in. The possible
   values are:
   * `:full`: An empty CBRAIN page with headers. This page type will only occur
      if `full_page?` is set (`@page_type` will be `:bare` otherwise).
   * `:show`: The userfile show page's content box.
   * `:bare`: A completely empty HTML page.

If you need to provide links to `@userfile`, two helpers are specifically designed
to be used in helpers; `viewer_userfile_url` and `viewer_userfile_link`.
