After the extension is enabled, it is necessary to enable permissions by Activity Type for all appropriate user Roles using your content management system's permission system. This system is a bit different for Drupal, WordPress, Joomla and Backdrop. 

NB: **No roles have any permissions for any activities by default.** So until you configure access, users won't be able to do anything with Activities.

In order to enable / restrict permissions for roles to the available Activity Types, navigate to your CMS's permissions page, for example via Administer > Users and Permissions > Permissions (Access Control), then clicking on the link for Drupal/WordPress/Joomla/Backdrop Access Control. 

Scroll down to the section with permissions for CiviCRM. You will see a list of permissions to view/add/edit/delete for each Activity Type. Use the check boxes on the right to enable/disable permissions for the respective roles.

![image](https://raw.githubusercontent.com/JMAConsulting/biz.jmaconsulting.activitytypeacl/master/images/actperms.png)

To prevent users from making use of a specific permission, such as updating "Custom Activity Type 1" activities, none of their roles should have that permission. 

To prevent a role from interacting at all with a single Activity Type, enable all the permissions for all of the other types.

In more detail:

1. To allow a user with a particular role to view activities of any specific [Activity Type] in results in searches, reports, activities on the contact summary tab and the dashboard, that role must have the **view activities of type [Activity Type]** permission enabled.

2. To allow a user with a particular role to create activities of any specific [Activity Type], that role must have the **add activities of type [Activity Type]** permission enabled.

3. To allow a user with a particular role to edit activities of any specific [Activity Type], that role must have the **edit activities of type [Activity Type]** permission enabled.

4. To allow a user with a particular role to delete activities of any specific [Activity Type], that role must have the **delete activities of type [Activity Type]** permission enabled.