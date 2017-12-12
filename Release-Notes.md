Welcome to the release notes for this App. Below you will find an overview of all the changes we did for each release. We try to be as detailed as possible and include all bugs we have fixed, features we have added and things that may have changed. If you have questions about a particular release, don't hesitate to contact our support team!

# v0.3.6
**2017-Dec-12**

Updated app icon.

# v0.3.5
**2017-Feb-15**

Small fix to correctly support Nuke 10.5v1

# v0.3.4
**2016-Oct-07**

Accounts for changes in the Write node's .mov encoding settings in 10.0v2+

*Details:*

With the 10.0v2 release, Nuke's dependency on the Quicktime desktop application was removed. As a result, if Quicktime is not installed, the settings for the Write node when outputting the .mov file type have changed.

# v0.3.3
**2016-Aug-15**

Adds full support for on-the-fly context changes by re-caching templates when needed.

# v0.3.2
**2016-Jun-20**

Quicktime movie will be uploaded to Shotgun by default

# v0.3.1
**2016-May-12**

Fix an issue where bad quality QuickTimes gets generated in Nuke 9

# v0.3.0
Adds support for context changes.

# v0.2.1
**2016-Jan-07**

Uses get_current_user to determine the current Shotgun user to associate the daily with.

# v0.2.0
**2015-Sep-28**

Moves the Quicktime generation settings into a hook

*Details:*

- Allows studios to easily override the default output settings. Also adds handling for the knob name change in Nuke 9.0 from `codec` to `meta_codec`.
- Added setting to upload the movie to Shotgun. This allows reviewing the quickdaily in the Shotgun web player. *Note, this is false by default to maintain backwards compatibility*.
- Updated default settings for Nuke 9+ on linux. Nuke 9 removed ffmpeg as a `file_type` and replaced it with mov64. This handles that case and sets the codec to jpeg in that case to match the behavior on Mac and Windows.


# v0.1.8
Name is no longer a required key in templates

# v0.1.7
Renames and support for the new name Sgtk.

# v0.1.6
Added app icon.

# v0.1.5
Updated to use new folder creation API methods.

# v0.1.4
Updated manifest to require core v0.12.5

# v0.1.3
App now supports code reload.

# v0.1.2
Extended the template format. Customizable names in Shotgun.

* The way versions are named in shotgun can now be customized via a template. 
* Previously, version numbers were not used with this app, only the concept of iterations. Now version numbers can be used in the templates, but are optional.
* The UI has been tweaked so that it displays the full shotgun version name, as it will be appear, and it is no longer editable.

# v0.1.1
Fixed a minor bug in the post-hook execution.

# v0.1.0
Initial Release to the Tank App Store.



















